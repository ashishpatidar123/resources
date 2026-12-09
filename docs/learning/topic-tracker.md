# Daily Engineering Learning — Topic Tracker

Canonical deduplication log. Before preparing each lesson, check this tracker and repository files. Avoid repeating the same topic or substantially overlapping treatment; choose a fresh subtopic or deeper progression.

## Covered lessons

| Date | Domain | Topic | Lesson |
|---|---|---|---|
| 2026-11-13 | Software Engineering | Secure CI/CD Architecture and Progressive Delivery | Previously reported as covered; file not located during repository inspection |
| 2026-11-22 | DBMS | MVCC and Snapshot Isolation: How Databases Let Readers and Writers Coexist | [Lesson](dbms/mvcc-and-snapshot-isolation.md) |
| 2026-11-23 | ML/AI | Probability Calibration: Making ML Confidence Trustworthy | [Lesson](ml-ai/probability-calibration.md) |
| 2026-11-24 | DSA | Rerooting DP on Trees: Compute Answers for Every Root in Linear Time | [Lesson](dsa/rerooting-dp-on-trees.md) |
| 2026-11-25 | Distributed Systems | Leases, Failure Detection, and Fencing Tokens: Preventing Zombie Writers | [Lesson](distributed-systems/2026-11-25-leases-failure-detection-fencing-tokens.md) |
| 2026-11-26 | OS & Networking | TCP Listen Backlog: SYN Queue, Accept Queue, and Connection Overload | [Lesson](os-networking/2026-11-26-tcp-listen-backlog-syn-queue-accept-queue.md) |
| 2026-11-27 | Software Engineering | API Evolution: Contracts, Compatibility, and Safe Deprecation | [Lesson](software-engineering/2026-11-27-api-evolution-contracts-compatibility.md) |
| 2026-11-28 | LLD/HLD | Designing a Feature Flag Platform: Evaluation, Rollouts, and Safe Operations | [Lesson](system-design/2026-11-28-feature-flag-platform.md) |
| 2026-11-29 | DBMS | Query Plans Under Pressure: Cardinality Estimation, Join Algorithms, and EXPLAIN ANALYZE | [Lesson](dbms/2026-11-29-query-plans-cardinality-join-algorithms.md) |
| 2026-11-30 | ML/AI | Point-in-Time Features: Preventing Temporal Leakage and Training-Serving Skew | [Lesson](ml-ai/2026-11-30-point-in-time-features-training-serving-skew.md) |
| 2026-12-01 | DSA | Sack (DSU on Tree): Subtree Frequency Queries in O(n log n) | [Lesson](dsa/2026-12-01-sack-dsu-on-tree-subtree-frequency-queries.md) |
| 2026-12-02 | Distributed Systems | Transactional Outbox and CDC: Reliable Event Publication Without Dual Writes | [Lesson](distributed-systems/2026-12-02-transactional-outbox-cdc-reliable-events.md) |
| 2026-12-03 | OS & Networking | TCP Flow Control, Zero Windows, and Application Backpressure | [Lesson](os-networking/2026-12-03-tcp-flow-control-zero-window-backpressure.md) |
| 2026-12-04 | Software Engineering | Property-Based Testing: Generators, Invariants, and Shrinking | [Lesson](software-engineering/2026-12-04-property-based-testing-generators-invariants-shrinking.md) |
| 2026-12-05 | LLD/HLD | Designing a Distributed Rate Limiter: Token Buckets, Global Quotas, and Failure Semantics | [Lesson](system-design/2026-12-05-distributed-rate-limiter-token-bucket-global-quotas.md) |
| 2026-12-06 | DBMS | Write-Ahead Logging: Crash Recovery, Checkpoints, and Durability | [Lesson](dbms/2026-12-06-write-ahead-logging-crash-recovery-checkpoints.md) |
| 2026-12-07 | ML/AI | Production Model Monitoring: Drift, Delayed Labels, and Actionable Alerts | [Lesson](ml-ai/2026-12-07-production-model-monitoring-drift-delayed-labels.md) |
| 2026-12-09 | Distributed Systems | Anti-Entropy Replica Repair: Merkle Trees, Reconciliation, and Convergence | [Lesson](distributed-systems/2026-12-09-anti-entropy-replica-repair-merkle-trees.md) |

## Weekly rotation
- Monday — ML/AI
- Tuesday — DSA
- Wednesday — Distributed Systems
- Thursday — Operating Systems & Computer Networks
- Friday — Software Engineering
- Saturday — LLD/HLD
- Sunday — DBMS

## Publishing protocol
- Use `docs/learning/<domain-slug>/YYYY-MM-DD-<topic-slug>.md`; filenames are lowercase kebab-case and date-prefixed.
- Domain folders: `ml-ai`, `dsa`, `distributed-systems`, `os-networking`, `software-engineering`, `system-design`, `dbms`.
- Include date, domain, level, and prerequisites in lesson metadata/body.
- Check this tracker and repository for duplicate topics before drafting.
- Lessons should include explanations, worked examples, trade-offs, pitfalls, interview questions, exercises, and authoritative references.
- Update this tracker after publishing; preserve homepage and MkDocs navigation unless a separate, explicit change is necessary and safe.
- Preserve existing lesson content when reorganizing. No Obsidian or knowledge-graph content.
