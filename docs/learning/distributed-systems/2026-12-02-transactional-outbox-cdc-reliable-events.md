---
title: "Transactional Outbox and CDC: Reliable Event Publication Without Dual Writes"
date: 2026-12-02
domain: Distributed Systems
level: Intermediate–Advanced
prerequisites:
  - ACID transactions and relational databases
  - Message brokers, partitions, and consumer offsets
  - At-least-once delivery and idempotency
---

# Transactional Outbox and CDC: Reliable Event Publication Without Dual Writes

**Date:** 2026-12-02  
**Domain:** Distributed Systems  
**Level:** Intermediate–Advanced  
**Prerequisites:** ACID transactions, message brokers, consumer offsets, idempotency  
**Estimated study time:** 60–90 minutes

## Learning objectives

By the end, you should be able to:

- Explain why writing to a database and publishing to a broker is an unsafe dual write.
- Design an outbox record that commits atomically with business state.
- Compare polling relays with change data capture (CDC) from the database log.
- Reason about duplicate delivery, ordering, retries, and consumer idempotency.
- Identify what the outbox guarantees—and what it does not guarantee.

## 1. The dual-write problem

Imagine an order service that must do two things when a customer places an order:

1. Persist the order in its relational database.
2. Publish `OrderPlaced` to a broker so inventory, payments, email, and analytics can react.

The application might do this:

```text
BEGIN
  INSERT order
COMMIT

publish OrderPlaced to broker
```

There are two independent durable systems: the database and the broker. A local database transaction cannot atomically commit a broker publish unless both participate in a distributed transaction protocol.

That creates two dangerous failure windows:

| Failure point | Database | Broker | Result |
|---|---|---|---|
| DB commits, process crashes before publish | Order exists | No event | Downstream systems never learn about the order |
| Event publishes, DB transaction rolls back | No order | Event exists | Downstream systems act on nonexistent state |
| Broker accepts event, response is lost | Order exists | Event may exist | Retry may publish a duplicate |

Reversing the order does not fix the problem. Publishing before the database commit merely changes which inconsistency is possible.

### Why not use two-phase commit?

A distributed transaction (2PC) can coordinate participating transactional systems, but it requires compatible support and introduces coordinator coupling, blocking/recovery complexity, and operational cost. Many brokers and databases are not configured as one XA transaction domain. For ordinary service-to-broker integration, a local transaction plus durable intent is usually simpler.

The core requirement is narrower:

> If the business transaction commits, the intent to publish its event must also commit. If the business transaction rolls back, no event intent may remain.

The **transactional outbox** achieves this by writing the event into the same database transaction as the business change. A separate relay publishes committed outbox rows to the broker.

## 2. Architecture and correctness boundary

```text
                    Order Service
                         |
                         | one local DB transaction
                         v
                +--------------------+
                |   Orders Database  |
                |                    |
                |  orders            |
                |  outbox_events     |
                +--------------------+
                         |
              +----------+-----------+
              |                      |
        Polling relay             CDC connector
        (SQL polling)             (WAL/binlog)
              |                      |
              +----------+-----------+
                         |
                         v
                   Message Broker
                         |
                  at-least-once
                         |
             +-----------+-----------+
             |                       |
        Inventory consumer      Payment consumer
             |                       |
       local transaction        local transaction
       + inbox dedupe            + inbox dedupe
```

The database transaction is the first correctness boundary:

- Business state and the event record commit together.
- A rolled-back transaction exposes neither change to the relay.
- Once committed, the event intent survives an application process crash.

The relay is a delivery mechanism, not the atomicity boundary. It can retry and publish more than once. Consumers must therefore be designed for duplicates.

This separation is important:

| Concern | Mechanism |
|---|---|
| Business state and event intent are atomic | One database transaction |
| Event eventually reaches the broker | Durable relay with retries |
| Duplicate messages do not repeat local effects | Consumer idempotency / inbox |
| Per-aggregate event order | Aggregate sequence + relay/broker partition strategy |
| Cross-service business workflow | Saga or process manager, not the outbox alone |

## 3. Data model: make the event a durable fact

A practical relational schema might be:

```sql
CREATE TABLE outbox_events (
    id                UUID PRIMARY KEY,
    aggregate_type    TEXT NOT NULL,
    aggregate_id      TEXT NOT NULL,
    aggregate_version BIGINT NOT NULL,
    event_type        TEXT NOT NULL,
    schema_version    INTEGER NOT NULL,
    payload           JSONB NOT NULL,
    occurred_at       TIMESTAMPTZ NOT NULL,
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),

    published_at      TIMESTAMPTZ,
    attempts          INTEGER NOT NULL DEFAULT 0,
    next_attempt_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    claimed_by        TEXT,
    claimed_token     UUID,
    claimed_until     TIMESTAMPTZ,
    last_error        TEXT,

    UNIQUE (aggregate_type, aggregate_id, aggregate_version)
);

CREATE INDEX outbox_pending_idx
    ON outbox_events (next_attempt_at, created_at)
    WHERE published_at IS NULL;
```

The exact schema depends on whether you use polling or CDC. A CDC-oriented outbox can be append-only and omit polling-specific claim/status columns.

Important fields:

- **id:** globally unique event identity. Keep it stable across relay retries.
- **aggregate_type / aggregate_id:** identify the entity whose state changed. The aggregate ID is often the broker message key.
- **aggregate_version:** a monotonic sequence assigned by the aggregate update. It enables ordering checks and gap detection.
- **event_type:** a stable semantic name such as `OrderPlaced`, not a database table name.
- **schema_version:** version of the event payload contract.
- **payload:** the integration event data. Include only what consumers need; do not dump entire database rows by default.
- **occurred_at:** business-event time, distinct from relay publish time.

The uniqueness constraint above assumes one emitted event per aggregate version. If a single state transition emits multiple events, use a separate per-aggregate event sequence or a composite key such as `(aggregate_type, aggregate_id, aggregate_version, event_index)`.

Do not rely on wall-clock timestamps alone for strict ordering. Clocks can drift, and transaction timestamps do not necessarily express the logical order in which concurrent updates to one aggregate committed. Assign the version/sequence while updating the aggregate under the same concurrency control.

## 4. Write business state and outbox in one transaction

Suppose an order moves from `PENDING` to `PLACED`. Increment its version and create the corresponding event in one transaction.

A PostgreSQL-style example:

```sql
BEGIN;

WITH updated AS (
    UPDATE orders
       SET status = 'PLACED',
           version = version + 1,
           updated_at = now()
     WHERE id = :order_id
       AND status = 'PENDING'
     RETURNING id, version, customer_id, total_amount
)
INSERT INTO outbox_events (
    id,
    aggregate_type,
    aggregate_id,
    aggregate_version,
    event_type,
    schema_version,
    payload,
    occurred_at
)
SELECT
    :event_id,
    'Order',
    id::text,
    version,
    'OrderPlaced',
    1,
    jsonb_build_object(
        'orderId', id,
        'customerId', customer_id,
        'totalAmount', total_amount
    ),
    now()
FROM updated;

COMMIT;
```

If the order update affects zero rows, the CTE returns no row and no event is inserted. If the outbox insert fails, the order update rolls back too.

The application must not publish directly to the broker as a side effect inside this transaction. It records intent; the relay owns publication.

### Concurrency and aggregate versions

The aggregate version must be advanced atomically with the state transition. A row lock, optimistic compare-and-swap, or another database concurrency-control mechanism can serialize competing updates.

For optimistic concurrency, the update can include an expected version:

```sql
UPDATE orders
SET status = :new_status, version = version + 1
WHERE id = :id AND version = :expected_version;
```

If no row is updated, reload/retry the command rather than inserting an event with a guessed version. The event sequence must describe committed aggregate transitions, not request arrival order.

## 5. Relaying events: polling publisher

A polling relay periodically claims pending rows, publishes them, and records successful delivery.

A naive implementation that does `SELECT pending`, publishes, then marks rows as published has a race: multiple relay instances may select the same row. A claim protocol coordinates workers.

### Claim a batch

One PostgreSQL-style approach uses `FOR UPDATE SKIP LOCKED` to claim rows without making workers wait on one another:

```sql
BEGIN;

WITH candidates AS (
    SELECT id
    FROM outbox_events
    WHERE published_at IS NULL
      AND next_attempt_at <= now()
      AND (claimed_until IS NULL OR claimed_until < now())
    ORDER BY created_at, id
    FOR UPDATE SKIP LOCKED
    LIMIT 100
)
UPDATE outbox_events AS o
SET claimed_by = :worker_id,
    claimed_token = gen_random_uuid(),
    claimed_until = now() + interval '30 seconds',
    attempts = attempts + 1
FROM candidates AS c
WHERE o.id = c.id
RETURNING o.*;

COMMIT;
```

The worker publishes each claimed event outside the claim transaction. Holding database row locks while waiting on a network broker would keep transactions open and increase lock contention.

After the broker acknowledges an event:

```sql
UPDATE outbox_events
SET published_at = now(),
    claimed_by = NULL,
    claimed_token = NULL,
    claimed_until = NULL,
    last_error = NULL
WHERE id = :event_id
  AND claimed_by = :worker_id
  AND claimed_token = :claim_token
  AND published_at IS NULL;
```

The claim token prevents an old worker from changing the row after its claim expired and another worker reclaimed it.

On failure, record a bounded error summary and set `next_attempt_at` using exponential backoff plus jitter. If a worker crashes, its claim expires and another worker can retry.

### The unavoidable duplicate window

Consider this sequence:

1. Relay publishes event E.
2. Broker commits E and acknowledges it.
3. Relay crashes before setting `published_at`.
4. Claim expires; another relay publishes E again.

The database cannot know that the broker committed E if the acknowledgement/recording sequence was interrupted. This is why the outbox normally provides **at-least-once publication**, not exactly-once end-to-end effects.

Use the same `event_id` on every retry. Never generate a new event ID for a relay attempt.

### Polling trade-offs

Advantages:
- Works with many relational databases and brokers.
- Easy to understand and operate at modest scale.
- Allows explicit retry state, backoff, and manual replay.

Costs:
- Repeated queries and index maintenance.
- Poll interval adds latency.
- Status updates create write amplification.
- Large backlogs require careful batch sizing and cleanup.
- Multiple workers need a deliberate ordering strategy.

## 6. Relaying events: change data capture (CDC)

Instead of polling the outbox table, a CDC connector can read committed database changes from the write-ahead log (WAL), binlog, or equivalent transaction log.

For PostgreSQL, logical decoding exposes persistent table changes from WAL in a structured stream. Debezium can capture inserts into an outbox table and use its Outbox Event Router transformation to map columns into broker topic, key, headers, and payload.

A typical flow:

1. The service commits the business row and outbox row in one database transaction.
2. The database records the transaction in its log.
3. The CDC connector reads committed log changes.
4. An outbox transformation emits a message with the event ID and aggregate ID.
5. The broker routes messages with the same aggregate key to the same partition.

A common outbox shape uses columns such as `id`, `aggregatetype`, `aggregateid`, `type`, and `payload`. The aggregate ID becomes the broker key, helping preserve order for one aggregate within a partition.

### CDC is not free

CDC removes polling queries, but it introduces operational responsibilities:

- Monitor connector lag and restart/recovery behavior.
- Manage replication slots and retained WAL/binlog.
- Keep the connector's schema and table filters correct.
- Plan connector upgrades and failover.
- Ensure the connector has enough throughput to drain the log.
- Handle replay after a crash or checkpoint rollback.

PostgreSQL logical replication slots can retain WAL while a consumer is behind or disconnected. A neglected slot can cause substantial disk growth. Monitor retained WAL bytes and slot activity, and drop unused slots deliberately.

CDC also does not make consumers exactly-once. A connector can replay recent records after recovery; downstream handling must tolerate duplicates.

### Polling vs CDC

| Dimension | Polling relay | CDC relay |
|---|---|---|
| Source | Outbox table queries | Database transaction log |
| Latency | Poll interval + publish time | Often near-real-time, subject to connector lag |
| DB load | Queries, claims, status updates | Log decoding and connector work |
| Operational complexity | Application relay fleet | Connector, replication slots, log retention |
| Retry control | Explicit per-row state | Connector offset/replay semantics |
| Best fit | Simpler systems, modest volume | High-volume event streams, existing CDC platform |

Choose based on throughput, latency, database support, operational maturity, and recovery requirements—not because CDC sounds more advanced.

## 7. Consumer idempotency: make duplicates harmless

The consumer has its own dual-write problem: it receives a message, updates its database, and acknowledges the broker offset. If it commits the database update but crashes before acknowledging, the broker may redeliver the message.

A common solution is an **inbox** (processed-message) table in the consumer's database:

```sql
CREATE TABLE processed_events (
    consumer_name TEXT NOT NULL,
    event_id UUID NOT NULL,
    processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (consumer_name, event_id)
);
```

Consumer transaction:

```sql
BEGIN;

INSERT INTO processed_events (consumer_name, event_id)
VALUES ('inventory-projection', :event_id)
ON CONFLICT DO NOTHING
RETURNING event_id;

-- Only if INSERT returned a row:
-- apply the local business/projection update here.

COMMIT;

-- Acknowledge the broker message only after the DB commit.
```

The inbox insert and business effect must be in the **same local transaction**. If the event was already processed, the insert returns no row and the consumer skips the effect, then acknowledges the duplicate.

If the process crashes before commit, both inbox row and business update roll back. If it crashes after commit but before broker acknowledgement, the message is redelivered and the inbox detects it.

This protects local database effects. It does not automatically make an external HTTP call, email, or payment idempotent. For an external side effect, use the provider's idempotency key if available, or create another local outbox and let a dedicated relay perform that integration.

## 8. Ordering: what is actually guaranteed?

Ordering is often more subtle than delivery.

Suppose order `O-42` produces:

| Aggregate version | Event |
|---:|---|
| 7 | OrderPlaced |
| 8 | AddressChanged |
| 9 | OrderCancelled |

If version 9 is applied before version 8, a projection might end in an invalid state.

A robust design uses several layers:

1. **Assign a monotonic aggregate sequence** inside the business transaction.
2. **Use aggregate ID as the broker message key** so events for that aggregate map to one partition in systems such as Kafka.
3. **Publish in sequence order** for each aggregate. A polling relay must not let parallel workers publish version 9 while version 8 is still pending.
4. **Validate sequence at the consumer.** Store the last applied sequence; detect duplicates, stale events, and gaps.

Consumer logic:

- `incoming_sequence == last_sequence + 1`: apply and advance.
- `incoming_sequence <= last_sequence`: duplicate/stale event; ignore if the contract guarantees sequence identity.
- `incoming_sequence > last_sequence + 1`: gap; pause/retry, buffer, or rebuild from an authoritative snapshot. Do not silently apply out of order unless the event semantics explicitly permit it.

A partition preserves the order in which records arrive at that partition. It cannot repair an incorrect order introduced by a relay. Nor does it provide a total order across all aggregates or partitions.

For polling relays, strict ordering can be achieved by serializing publication per aggregate or by claiming only the earliest unpublished sequence for each aggregate. This reduces parallelism. Many systems choose per-aggregate ordering rather than global ordering.

## 9. Worked failure timeline

A customer places order `O-42`. The order row advances to version 7 and `OrderPlaced` is inserted into the outbox in the same transaction.

| Step | Component | Action | Durable result |
|---|---|---|---|
| 1 | Order service | Update order to PLACED, version 7 | Not committed yet |
| 2 | Order service | Insert event E-900, sequence 7 | Same open transaction |
| 3 | Database | Commit transaction | Order and E-900 both durable |
| 4 | Relay | Read/claim E-900 | Claim stored |
| 5 | Relay | Publish E-900; broker acknowledges | Event exists in broker |
| 6 | Relay | Crash before setting published_at | Outbox still appears pending |
| 7 | Relay restart | Claim and publish E-900 again | Broker may now contain duplicate |
| 8 | Inventory consumer | Insert E-900 into inbox and reserve stock | One local effect commits |
| 9 | Inventory consumer | Redelivery of E-900 | Inbox conflict; no second reservation |

The duplicate is expected. The invariant is not “the broker receives one physical copy”; it is “a committed business transition has a durable event intent, and duplicate delivery does not repeat the consumer's protected effect.”

## 10. Production concerns and operational signals

### Backpressure and retries

- Use bounded batches and bounded in-flight publishes.
- Apply exponential backoff with jitter to transient failures.
- Set a maximum retry policy only with a durable recovery path; do not silently discard an event after N attempts.
- Quarantine poison events with their original ID and payload, alert an owner, and support audited replay.
- Avoid allowing one failing aggregate to block unrelated aggregates unless strict global ordering is required.

### Retention and cleanup

Outbox rows and inbox dedupe records grow continuously. Define:
- How long published outbox rows remain available for audit/replay.
- How long consumer inbox IDs must be retained to cover the maximum replay horizon.
- Whether archival is needed before deletion.
- How manual replay interacts with already processed IDs.

Deleting inbox records too early can make an old replay apply the same effect again. Retention is part of the idempotency contract.

### Observability

Track at least:

- Oldest unpublished event age (often more useful than row count alone).
- Outbox backlog size and publish rate.
- Publish latency and retry count by error class.
- Expired claims and relay crash/restart count.
- CDC connector lag and retained WAL/binlog volume.
- Consumer duplicate rate, inbox conflicts, and sequence gaps.
- Dead-letter/quarantine count and age.

Alert on **age and progress**, not only queue depth. A small backlog containing one event that has been stuck for hours may be more serious than a large backlog draining quickly.

### Security and schema evolution

Events are durable copies of data. Minimize personal or sensitive fields, apply access controls and retention, and consider encryption requirements. Do not treat an internal event payload as an excuse to bypass authorization in consumers.

Version event contracts deliberately. Prefer additive changes, document defaults, and make consumers tolerate unknown fields where possible. An event schema is a long-lived integration contract, not a transient implementation detail.

## 11. What the outbox does not solve

- **Cross-service atomicity:** it does not atomically update inventory, payment, and order databases. Use a saga/process manager with compensating actions for multi-service workflows.
- **Exactly-once business effects:** it does not remove the need for idempotency at each consumer and external side-effect boundary.
- **Eventual delivery under permanent failure:** it provides durable intent; delivery still depends on a functioning relay, broker, credentials, and recovery process.
- **Correct domain semantics:** it cannot decide which event should be emitted or whether the payload represents a valid business fact.
- **Ordering by itself:** use aggregate sequences and a compatible relay/partition/consumer design.
- **Automatic schema compatibility:** event contracts still need evolution and consumer testing.

The outbox is also not the same as event sourcing. In an outbox design, ordinary business tables remain the source of truth and integration events are published alongside state changes. In event sourcing, the event log itself is the primary source of truth from which state is derived.

## 12. Common pitfalls

1. **Publishing after commit without an outbox.** A crash between commit and publish loses the event.
2. **Publishing before commit.** A rollback can leave a phantom event.
3. **Marking published before broker acknowledgement.** A crash can permanently lose delivery.
4. **Assuming broker acknowledgement plus DB status update is atomic.** It is not; expect duplicates in the gap.
5. **Generating a new event ID on retry.** Consumers cannot reliably deduplicate attempts of the same logical event.
6. **Doing inbox insert and business update in separate transactions.** A crash can record “processed” without applying the effect, or apply the effect without recording it.
7. **Using timestamps as the only ordering key.** Use aggregate-scoped monotonic versions/sequences.
8. **Using `SKIP LOCKED` without an ordering policy.** It improves worker concurrency but can allow later events to overtake earlier ones.
9. **Ignoring CDC slot retention.** A stalled logical slot can retain WAL and exhaust disk.
10. **Deleting dedupe records too early.** Replays can repeat effects after the inbox retention window expires.
11. **Putting full database entities into every event.** This leaks fields, couples consumers to storage shape, and makes schema evolution harder.
12. **Calling the pattern a saga.** The outbox reliably publishes local intent; a saga coordinates a multi-step business process across services.

## 13. Interview questions

1. Why is a database transaction followed by a broker publish not atomic?
2. What exact guarantee does the transactional outbox provide?
3. Why can an outbox relay publish duplicates even if it marks rows as published?
4. Compare polling publishers and transaction-log tailing/CDC.
5. How would you preserve event order for one aggregate while scaling relay workers?
6. Why should the consumer inbox insert and business update share a transaction?
7. What does Kafka's idempotent producer guarantee, and what does it not guarantee about a database consumer's side effects?
8. What operational risk do PostgreSQL logical replication slots introduce?
9. When would you use a saga in addition to an outbox?
10. How would you replay a quarantined event safely after a bug fix?

## 14. Hands-on exercise

Build a small order service with a relational database, a broker (Kafka, RabbitMQ, or a local queue abstraction), and two consumers.

### Requirements

1. `POST /orders` updates the order and inserts `OrderPlaced` in one transaction.
2. A polling relay claims batches and publishes them with a stable event ID.
3. A consumer uses an inbox table to reserve inventory exactly once at the local database-effect level.
4. Events carry `aggregate_id` and `aggregate_version`.
5. The consumer detects sequence gaps and does not silently apply version 9 before version 8.

### Failure-injection tests

- Kill the API process immediately after database commit.
- Kill the relay after broker acknowledgement but before marking the row published.
- Make the broker unavailable for five minutes, then restore it.
- Deliver the same event twice to the consumer.
- Crash the consumer after its DB commit but before broker acknowledgement.
- Publish two events for one aggregate from concurrent service instances.
- Pause the CDC connector long enough to create measurable replication lag.

### Success criteria

- A committed order always has a corresponding outbox event.
- A rolled-back order has no visible outbox event.
- Relay recovery eventually publishes pending events.
- Duplicate delivery does not duplicate the consumer's protected local effect.
- Per-aggregate sequence gaps are observable and handled explicitly.
- Retention and replay behavior are documented.

Stretch goal: implement both a polling relay and a CDC relay, then compare publish latency, database load, recovery behavior, and operational failure modes.

## 15. References

1. [AWS Prescriptive Guidance — Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) — dual-write failure modes, outbox implementation, duplicates, and ordering considerations.
2. [Chris Richardson — Pattern: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html) — concise pattern definition, polling publisher, transaction-log tailing, and relay failure cases.
3. [Debezium — Outbox Event Router](https://debezium.io/documentation/reference/transformations/outbox-event-router.html) — practical outbox table shape, event ID, aggregate key, payload routing, and connector configuration.
4. [PostgreSQL 18 — Logical Decoding Concepts](https://www.postgresql.org/docs/18/logicaldecoding-explanation.html) — WAL decoding, logical replication slots, replay after crash, and retained-WAL operational risks.
5. [Confluent — Kafka Message Delivery Guarantees](https://docs.confluent.io/kafka/design/delivery-semantics.html) — at-most-once, at-least-once, Kafka transactions, and consumer offset/effect coordination.

## Key takeaway

The transactional outbox does not make two systems participate in one magical transaction. It moves the atomicity boundary to a place the service controls: **commit business state and durable event intent together in one local database transaction**. A relay then delivers at least once, while stable event IDs, consumer inboxes, and aggregate sequences make retries and replays safe.
