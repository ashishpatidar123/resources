# Write-Ahead Logging: Crash Recovery, Checkpoints, and Durability

- **Date:** 2026-12-06
- **Domain:** DBMS
- **Level:** Intermediate to advanced
- **Prerequisites:** Transactions, buffer pools, pages, commit/rollback, durable storage

## 1. Why recovery needs a log

A database usually modifies pages in memory and writes them to data files later. This is efficient: random page writes can be batched, reordered, and coalesced. But it creates a crash window.

Suppose a transaction transfers ₹500 from account A to B. The database updates two buffer-pool pages, writes a commit response to the client, and the machine loses power before either data page reaches durable storage. If the commit was acknowledged but the changes disappear, durability is violated. If only one page reached storage, the database may expose an impossible half-transfer.

**Write-ahead logging (WAL)** separates the durable record of a change from the eventual placement of that change in its data page. The log is append-oriented and records enough information to recover database state after interruption.

The key rule is not merely “write a log.” It is an ordering constraint:

> Before a dirty data page is allowed to reach durable storage, the log must already be durable through the log sequence number (LSN) describing that page update.

A commit acknowledgment similarly requires the commit record—and all earlier log records on which it depends—to be durable according to the database's configured durability contract.

## 2. Core concepts

- **WAL record:** Encodes a logical or physical change, transaction metadata, or recovery control information.
- **LSN:** A monotonically advancing position in the log. It identifies ordering, not wall-clock time.
- **Page LSN:** The latest WAL LSN reflected in a particular data page.
- **Dirty page:** A buffer-pool page changed in memory but not yet flushed to its data file.
- **Flush position:** The greatest contiguous LSN known durable on storage.
- **Checkpoint:** A recovery coordination point that records enough state to bound recovery work. It does not mean every transaction has just committed.

The WAL rule for flushing page P is:

`durable_wal_lsn \ge page_lsn(P)`

A database must enforce this even when background writers flush pages asynchronously.

## 3. Commit protocol and a worked example

Consider transaction T42 updating page P7. The update creates WAL record LSN 1200 and sets P7's page LSN to 1200. T42 then appends a commit record at LSN 1240.

A simplified sequence:

1. Modify P7 in memory and append the update record at LSN 1200.
2. Append the commit record at LSN 1240.
3. Flush WAL through at least LSN 1240.
4. Acknowledge COMMIT to the client.
5. Flush P7 to the data file later; before doing so, WAL through 1200 must already be durable.

The data page can lag behind the commit because recovery can redo the update. The log is the durable source of truth for changes not yet reflected in data files.

| Crash point | Expected recovery interpretation |
|---|---|
| Before update WAL is durable | The update is not guaranteed; transaction cannot have been safely acknowledged |
| After update record, before commit record | T42 is incomplete; its effects must not become committed state |
| After commit record is durable, before page flush | T42 committed; redo restores its update |
| After page flush | Page already contains the update; recovery must avoid applying it twice incorrectly |

This is the essence of write-ahead logging: commit need not synchronously flush every modified table and index page.

## 4. Redo, undo, and recovery analysis

Recovery must distinguish committed work from incomplete work and account for pages that may or may not contain logged updates.

A classic teaching model is ARIES (Algorithms for Recovery and Isolation Exploiting Semantics), which structures recovery into three phases:

### Analysis

Starting from a checkpoint, scan forward through the log to reconstruct:
- the **transaction table**: transactions active at the crash and their last LSNs;
- the **dirty page table (DPT)**: pages that may contain changes not yet flushed, with each page's earliest relevant recovery LSN.

The analysis phase determines what work might need redo and which transactions were incomplete.

### Redo

Repeat history from the smallest relevant recovery LSN. Redo is commonly described as repeating logged actions, including actions of transactions that were incomplete at crash time; undo will later remove loser effects.

A page-level test avoids unnecessary work. If the page is already at or beyond the record's LSN, that record is already reflected. If not, the recovery manager may apply it. Real engines use page identifiers, page LSNs, record types, and DPT information to decide.

### Undo

Roll back transactions that had not committed. Undo proceeds backward through each loser's log chain, applying compensating changes. An **undo log record** (CLR) records the compensation and points to the next action to undo. CLRs are redo-only: if another crash occurs during recovery, the compensation itself can be repeated safely.

This design makes recovery restartable. Recovery is not a magical one-shot procedure; a second crash during recovery must not corrupt the database further.

> PostgreSQL's implementation and terminology differ from a textbook ARIES description. PostgreSQL WAL is used for redo-based crash recovery; do not assume its internal recovery is a literal implementation of the ARIES three-phase algorithm.

## 5. Checkpoints: bounding recovery without stopping the database

Without checkpoints, recovery may need to scan a very long log from the beginning. A checkpoint records a known recovery position and relevant state so the engine can start closer to the crash.

A checkpoint is not necessarily a moment when all transactions are finished. Databases can checkpoint while transactions remain active. Nor should a checkpoint be confused with a backup: it helps crash recovery on the same database storage but does not protect against losing the entire volume.

Checkpoint policy balances two costs:

- **Frequent checkpoints:** less WAL to scan after a crash, but more write I/O and potentially more full-page images.
- **Infrequent checkpoints:** smoother write behavior in some workloads, but more WAL retained and potentially longer recovery.

PostgreSQL spreads checkpoint writes over time using `checkpoint_completion_target`. Its documentation explains that checkpoint timing, WAL volume, and full-page writes interact; tuning one parameter in isolation is unsafe.

## 6. Full-page images and torn-page protection

A storage device or operating system may fail while a database page is being written. The disk can contain a mixture of old and new sectors: a **torn page**.

One defense is to log a full-page image on the first modification of a page after a checkpoint. If a crash leaves the data page partially written, recovery can restore a known-good page image and then replay subsequent changes.

This costs WAL bandwidth and storage. Compression, page size, checkpoint frequency, and workload locality affect the overhead. It also depends on storage honoring flush/barrier semantics; WAL cannot compensate for hardware that falsely reports durable writes.

## 7. Realistic engineering scenario

A payment service commits thousands of small transfers per second. Each transfer updates account rows and secondary indexes. Forcing every modified table and index page to disk before responding would create high-latency random I/O.

With WAL:
- updates append sequential log records;
- group commit lets several transactions share a durable flush;
- clients receive success only after the required commit records are durable;
- background writing later persists dirty pages;
- after a crash, recovery replays durable updates and removes incomplete transactions.

Operationally, monitor WAL generation rate, flush latency, checkpoint duration, checkpoint write volume, archive lag, and recovery time. A growing WAL directory can indicate a stalled archiver or replication slot retaining old segments—not simply “too many commits.”

## 8. WAL, backups, and point-in-time recovery

Crash recovery uses WAL already available to the running database cluster. **Point-in-time recovery (PITR)** adds a base backup plus a continuous archive of WAL segments. Restore the base backup, replay archived WAL, and stop at a chosen recovery target such as a timestamp or named restore point.

This can recover from accidental deletion or a bad deployment, provided the base backup and uninterrupted WAL range exist. A backup without the required WAL chain cannot reach the desired point. WAL archiving is not a substitute for testing restores.

## 9. Trade-offs and failure modes

| Design choice | Benefit | Cost / risk |
|---|---|---|
| Group commit | Amortizes flush latency across transactions | Adds a short batching delay |
| Larger checkpoint interval | Fewer checkpoint write bursts | More recovery work and WAL retention |
| Full-page images | Repairs torn pages after crash | More WAL bytes |
| Synchronous commit durability | Acknowledged commits survive the promised failure class | Commit latency depends on durable flush |
| Asynchronous commit | Lower latency | Recent acknowledged transactions may be lost on crash |
| WAL archiving | PITR and recovery after storage loss | Archive capacity, monitoring, and restore complexity |

Common mistakes:
1. Flushing a dirty page before flushing WAL through its page LSN.
2. Acknowledging a commit before its commit record is durable while claiming strict durability.
3. Treating a checkpoint as a backup or as “all transactions committed.”
4. Deleting archived WAL before every dependent backup/standby has passed it.
5. Assuming a successful `write()` means data reached nonvolatile media; durable flush semantics matter.
6. Tuning checkpoints without measuring write amplification, WAL generation, and recovery objectives.
7. Never rehearsing recovery from a real base backup and archived WAL chain.

## 10. Interview questions

1. Why can a database acknowledge COMMIT before flushing modified data pages?
2. State the WAL rule for flushing a dirty page.
3. What is the difference between a log sequence number and a transaction ID?
4. Why does redo need page LSN checks?
5. In ARIES, why is analysis separate from redo and undo?
6. Why are compensation log records useful if recovery itself crashes?
7. How do checkpoints trade runtime I/O against restart time?
8. How does PITR differ from ordinary crash recovery?
9. What can cause WAL disk usage to grow even when transaction throughput is low?
10. What durability guarantee changes when asynchronous commit is enabled?

## 11. Practical exercise

Build a small recovery simulator (Python or C++) with:
- append-only records: `BEGIN`, `UPDATE(tx,page,old,new)`, `COMMIT`, `ABORT`;
- an in-memory page map with a page LSN;
- a durable-log boundary;
- a simulated data-page flush that is rejected if its page LSN exceeds durable WAL;
- crash injection after every operation.

On restart, redo durable updates for committed transactions and undo updates belonging to incomplete transactions. Extend it so recovery can itself crash and resume. Test at least:
- crash after update but before commit;
- crash after durable commit but before page flush;
- crash during a page flush;
- crash during undo;
- two transactions updating different pages and one shared page.

Write down which records are durable at each crash point and explain why each final page value is correct.

## 12. References

1. [PostgreSQL 17 — Write-Ahead Logging](https://www.postgresql.org/docs/17/wal-intro.html) — WAL ordering, commit durability, and redo.
2. [PostgreSQL — WAL Configuration](https://www.postgresql.org/docs/current/wal-configuration.html) — checkpoints, full-page writes, and tuning trade-offs.
3. [PostgreSQL — Continuous Archiving and Point-in-Time Recovery](https://www.postgresql.org/docs/current/continuous-archiving.html) — base backups, WAL archives, and PITR.
4. [PostgreSQL — WAL Runtime Configuration](https://www.postgresql.org/docs/current/runtime-config-wal.html) — recovery targets, archiving, and operational settings.
5. [PostgreSQL — WAL Internals](https://www.postgresql.org/docs/16/wal-internals.html) — checkpoint and recovery internals.

