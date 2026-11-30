# Point-in-Time Features: Preventing Temporal Leakage and Training-Serving Skew

**Date:** 2026-11-30  
**Domain:** ML/AI  
**Level:** Intermediate → Advanced  
**Prerequisites:** Feature engineering, supervised learning, SQL joins, basic batch/stream processing

## Learning objectives

- Distinguish event time, availability time, prediction time, and label time.
- Build training examples that contain only information production could have known at prediction time.
- Implement an as-of join with a freshness limit.
- Explain how offline/online feature stores reduce—but do not automatically eliminate—training-serving skew.
- Design feature parity tests and production monitors.

## 1. The model is only as honest as its inputs

A model is trained on a feature vector \(x\) and a label \(y\). We evaluate it by simulating the prediction we intend to make in production. If the training pipeline accidentally gives the model information that would arrive later, we are evaluating a different task.

This is **temporal leakage**: the feature table may be syntactically correct, the join may be valid SQL, and the metric may look excellent, but historical examples contain future knowledge.

A common failure:

- At 10:00, the fraud service scores a payment.
- A chargeback arrives at 14:00, but its business event timestamp is 09:20.
- A historical training query run weeks later joins the chargeback by customer ID and event timestamp only.
- The 10:00 training row receives a feature that was not available to the production service until 14:00.

The model can learn a signal unavailable at inference. This inflates offline metrics and makes decisions, thresholds, or rankings unreliable.

Temporal correctness is a **data contract**, not a modeling trick.

## 2. The timestamps that must not be confused

| Timestamp | Meaning | Example |
|---|---|---|
| event_time | When the business event happened | Chargeback was filed at 09:20 |
| available_at | When the system could actually use the record | Ingested and published at 14:00 |
| prediction_time | When the model would have made the prediction | Payment scored at 10:00 |
| label_time / label_matured_at | When the outcome became observable or sufficiently complete | 60-day fraud outcome finalized |

Systems may also have computed_at, materialized_at, or a feature-version timestamp. Keep these when they help establish when a value became usable.

**The critical invariant:**

> A training feature may contain only facts whose business-time boundary and availability boundary satisfy the prediction-time contract.

For a feature computed from events over a trailing window \(W\), a simplified definition is:

\[
F(e,t)=g(\{r:\ entity(r)=e,\ t-W<event\_time(r)\le t,\ available\_at(r)\le t\})
\]

The event-time filter answers *which events belong in the feature?* The availability-time filter answers *which of those events could the system have known?* They are different questions.

### Feature snapshots need timestamps too

A precomputed feature snapshot is not automatically safe just because its event_timestamp is in the past. If a corrected/backfilled snapshot was created after the prediction time, it may encode information unavailable then. Record when the feature was published/created, and use that timestamp when reconstructing historical examples.

## 3. Point-in-time (PIT) joins

For every training example with an entity and prediction timestamp, retrieve the most recent feature value that was:

1. For the same entity and feature definition/version.
2. Effective no later than the prediction timestamp.
3. Available to the system no later than the prediction timestamp.
4. Fresh enough for the feature's contract.

An **as-of join** is not simply “join by ID.” It is a temporal lookup per training row.

### Example history

Suppose a user has these chargebacks_30d feature snapshots:

| Entity | Feature value | Event timestamp | Available at |
|---|---:|---|---|
| U42 | 3 | 08:00 | 08:05 |
| U42 | 5 | 09:20 | 14:00 |

The model scores U42 at **10:00**.

The second row describes events through 09:20, but it was not published until 14:00. At 10:00 the system could only use value **3**. A join that filters only event_timestamp <= prediction_time selects 5 and leaks the future.

At **15:00**, value 5 is eligible.

The values in this example are cumulative snapshots. For event-based features, the exact event-time window and availability condition should be applied to the raw events or to snapshots whose semantics are well-defined.

### SQL implementation against a timestamped feature history

Assume training_examples contains one row per prediction opportunity, and feature_history contains versioned snapshots. In PostgreSQL, a LATERAL lookup makes the per-example as-of selection explicit:

    SELECT
        e.example_id,
        e.user_id,
        e.prediction_time,
        f.chargebacks_30d
    FROM training_examples AS e
    LEFT JOIN LATERAL (
        SELECT fh.chargebacks_30d
        FROM feature_history AS fh
        WHERE fh.user_id = e.user_id
          AND fh.feature_name = 'chargebacks_30d'
          AND fh.event_timestamp <= e.prediction_time
          AND fh.available_at <= e.prediction_time
          AND fh.event_timestamp > e.prediction_time - INTERVAL '30 days'
        ORDER BY fh.event_timestamp DESC, fh.available_at DESC
        LIMIT 1
    ) AS f ON TRUE;

Important details:

- The **availability condition** prevents delayed records from leaking into the example.
- The freshness boundary is relative to each example's prediction time, not the time the training job runs.
- If the feature is a windowed aggregate, its definition must specify the window's inclusivity, timezone, and aggregation semantics. A snapshot timestamp alone does not explain how the value was computed.
- If multiple records can represent the same effective time, use a deterministic tie-breaker and a version policy.
- If the feature is missing or too old, reproduce the serving-time missing/default behavior; don't silently invent a value.

For Feast, historical retrieval performs a point-in-time join using each entity row's timestamp and feature-view TTL. Its documentation also describes filtering by created timestamp when you need to exclude feature values that were backfilled after the entity timestamp.

## 4. Leakage-safe dataset construction

A production-quality dataset builder should make prediction time explicit.

### Step A — define the prediction contract

For every example, write down:

- Entity keys (customer, device, account, etc.).
- Prediction timestamp and timezone.
- Feature windows and freshness limits.
- Label definition and outcome horizon.
- When the label is considered mature.
- Which records were available to production at the prediction timestamp.

Example: “Predict whether a payment will be charged back within 60 days, using only signals published before authorization.”

### Step B — construct labels separately

Labels may naturally use information after prediction time. That is expected: the label is the future outcome we want to predict.

But only train on examples whose label horizon is complete (or whose censoring/partial-label policy is explicit). Don't let label-generation tables leak their post-outcome fields into feature joins.

### Step C — reconstruct features as of prediction time

Use timestamp-aware joins against immutable event history or versioned feature history. Do not use a current-state customer table to build all historical rows unless the table itself is a valid historical snapshot.

### Step D — split according to the deployment question

For a model predicting future outcomes, prefer chronological validation:

- Train on earlier prediction times.
- Validate on later times.
- Test on the latest untouched period.

For entity-heavy data, also consider group-aware splitting so the same customer/device doesn't appear in both train and test when deployment is expected to generalize to unseen entities.

A random row split can leak temporal patterns, duplicated entities, or future population statistics even when no column directly contains the target.

## 5. Training-serving skew: a second problem

**Training-serving skew** means that the model receives different inputs, or their distributions differ for reasons unrelated to the intended deployment shift.

| Skew | Example |
|---|---|
| Logic skew | Training uses SQL COUNT, serving uses Java aggregation with different boundary rules |
| Time skew | Offline features are fresh; online cache is updated hourly |
| Availability skew | Training includes late-arriving data that was not published at prediction time |
| Schema/default skew | Missing value is 0 in training but -1 or a different imputation in serving |
| Transform skew | One-hot vocabulary, scaler, normalization or timezone differs |
| Feedback skew | Model actions change which outcomes are observed, and the next training set reflects those actions |

This often causes silent degradation: requests still succeed, the model still returns a score, and no exception is thrown.

## 6. A practical architecture: offline history + online serving

A feature store is one pattern for centralizing feature definitions and delivering them to both training and inference.

    raw events / CDC
          |
    validation + transforms
          |
    versioned feature logic
         /             \
    timestamped       materialization
    history (offline)      |
         |            (online store)
         |                 |
    PIT training joins   low-latency key lookup
         |                 |
      train model       inference request
         \                 /
          feature contract

### Offline store

- Holds historical feature values and timestamps for bulk training.
- Supports time-travel/as-of retrieval.
- Retains enough history to reproduce prior datasets.
- Stores feature definitions/version metadata and lineage.

### Online store

- Optimized for serving-time lookup, often a key-value interface.
- Typically holds the latest materialized value for each entity/feature.
- Has explicit freshness and missing-value behavior.
- May be eventually consistent with upstream event streams.

### Feature registry / contract

Each feature should document:

- Name, entity keys, type, units, and schema.
- Source and transformation definition.
- Event-time and availability-time semantics.
- Window, freshness/TTL, null/default policy.
- Version, owner, and compatibility/change policy.

A feature store helps by providing shared definitions, historical retrieval, and materialization. It does **not** automatically make a feature causally valid, prevent every leakage source, or guarantee the online store has the same freshness as the training dataset. Those properties must be tested.

## 7. Worked scenario: payment fraud model

A payment is authorized at 10:00. The risk model uses customer_chargebacks_30d.

Feature history:

| Snapshot | Chargebacks | Event time | Published |
|---|---:|---|---|
| A | 3 | 08:00 | 08:05 |
| B | 5 | 09:20 | 14:00 |

At 10:00:

- **Naive event-time join:** chooses B (5). This snapshot contains a chargeback event that occurred before 10:00, but the pipeline didn't publish it until 14:00.
- **Correct availability-aware join:** chooses A (3). The 10:00 system had not yet received B.
- **At 15:00:** B is eligible for a new prediction.

If the model learns that 5 chargebacks strongly predict fraud, historical training may benefit from a feature that production could not use for that request. Offline validation may therefore overestimate real performance.

The engineering fix is not “train a smaller model.” Reconstruct the information set correctly, regenerate the dataset, and rerun evaluation. Affected experiment reports should be marked invalid because they evaluated the wrong input contract.

## 8. Make consistency observable

A useful production check compares **the exact feature vector served** with the offline pipeline's reconstruction for the same entity and timestamp.

Log, subject to privacy policy:

- Request/example ID and prediction timestamp.
- Model version and feature-definition versions.
- Feature values or a privacy-safe representation/hash.
- Feature freshness, missingness, source, and materialization time.

Then sample logged requests and reconstruct the features offline using PIT retrieval.

Metrics to monitor:

- Per-feature mismatch rate (exact match for categorical; tolerance for numerical).
- Feature age / freshness percentiles.
- Missing/default rates.
- Schema and type violations.
- Distribution drift between training and serving.
- Mismatch by model version, feature version, source, region, or traffic segment.
- Label maturity, delayed-label rate, and eventual quality metrics.

If parity fails, diagnose in layers: source availability, aggregation/window boundaries, transformation code, null/default behavior, versioning, and materialization delay.

## 9. Tests worth automating

1. **Future-record exclusion:** add a feature row with event time before prediction but availability time after prediction; assert it is excluded.
2. **Boundary semantics:** test exactly at the window start/end and timestamp precision (seconds, milliseconds).
3. **Late-arrival replay:** replay events with different arrival order; ensure historical features remain correct under the chosen availability policy.
4. **Backfill test:** a corrected historical value published today must not appear in yesterday's simulated prediction.
5. **Parity test:** same raw record through batch and online transforms must yield the same schema, value, default, and rounding.
6. **Freshness test:** an expired feature returns the same missing/fallback behavior used in production.
7. **Reproducibility:** given a dataset cutoff, source snapshots, feature definitions, and code version, rebuilding the dataset should produce the same rows.

Golden fixtures with a few deliberately tricky timestamps are usually more valuable than a large random test that never exercises late data.

## 10. Trade-offs

| Approach | Benefits | Costs / limitations |
|---|---|---|
| Shared transformation library | Low infrastructure cost; good parity for stateless transforms | Hard to share across languages; temporal data retrieval still needs a reliable contract |
| Logged serving features | Training can use exactly what production saw; direct parity evidence | History begins only after logging; storage/privacy costs; logs can be sampled |
| Offline + online feature store | Reuse definitions, historical joins, centralized freshness/versioning | Additional operational system; materialization lag; not every feature is online-ready |
| Precompute features in batch | Cheap, fast serving; simple operational path | Stale data; complex incremental updates and backfills |
| Compute features at request time | Fresh and flexible | Latency, dependency fan-out, load, and inconsistent failure handling |

For a small system, a versioned transformation package plus timestamped warehouse tables and serving logs may be enough. A feature store becomes attractive when many models/teams need shared feature definitions, historical retrieval, and low-latency access.

## 11. Common pitfalls

- **Filtering on event time only:** late-arriving data can leak into historical examples.
- **Using today's state table:** every old row may receive the latest values.
- **Backfilling without availability semantics:** a corrected value gets an old event timestamp and masquerades as historical knowledge.
- **Using label time as feature cutoff:** features are accidentally computed after the prediction.
- **Confusing window length with TTL:** a 30-day aggregate may have a different freshness contract from a 30-day raw-event window.
- **Mismatched defaults:** training and serving treat missing/stale data differently.
- **Assuming a feature store guarantees correctness:** incorrect timestamps or feature definitions can still leak.
- **Random validation for future prediction:** future trends, entities, or duplicates may cross the split.
- **Ignoring materialization lag:** online values are older than the values used for offline evaluation.
- **Changing a feature without versioning:** the same name now has different semantics, invalidating reproducibility.

## 12. Interview questions

**1. Why is an event timestamp insufficient to prevent leakage?**  
Because an event can happen before the prediction but arrive or be published afterward. The predictor can use only information available by the prediction time.

**2. What does a point-in-time join return?**  
For each entity/example timestamp, it retrieves the most recent eligible feature record whose effective time and availability time satisfy the prediction contract, with freshness limits and deterministic tie-breaking.

**3. Why can a feature store still produce skew?**  
The offline and online paths may have different materialization times, defaults, schemas, or transformations; the source timestamps may be wrong; or a feature can be inherently unavailable at inference. The store provides mechanisms, not correctness guarantees.

**4. Should a label use future information?**  
Yes—the label represents the outcome after prediction. But the features must be cut off at prediction time, and the label must have matured according to the outcome horizon before it is used for training.

**5. How would you debug a high offline metric and poor production metric?**  
Audit time cutoffs and feature availability; compare feature distributions and exact logged vectors; check preprocessing, freshness, defaults, model/version parity, label definitions, temporal split, and population drift. First prove the evaluated data matches the production contract.

**6. What is the difference between data leakage and training-serving skew?**  
Leakage is using information that should not be available for the prediction task, often future/target information. Skew is a broader mismatch between the training and serving inputs or handling; leakage can cause skew, but skew also includes stale values, schema differences, and transform bugs.

## 13. Exercise

Design a churn dataset for a subscription service. Predict cancellation within the next 30 days at each Monday 09:00 UTC.

1. Define prediction_time, label_window, and label_matured_at.
2. Create feature history for sessions_7d, support_tickets_30d, and payment_failures_90d, including both event and availability timestamps.
3. Insert a late-arriving ticket that occurred Sunday but became available Monday at 12:00 UTC.
4. Build the Monday 09:00 feature vector. Explain why the ticket is excluded.
5. Build the Monday 13:00 vector and show how it changes.
6. Write a PIT join with a TTL for each feature.
7. Write a parity test comparing offline reconstruction with a logged online vector.
8. Describe a temporal train/validation/test split and a monitoring dashboard for freshness, skew, missing values, and delayed labels.

**Stretch:** simulate a backfill that corrects the ticket's timestamp. Ensure the original Monday 09:00 dataset is still reproducible from the version/availability history.

## Takeaways

- Feature correctness is about **what was knowable**, not just when an event occurred.
- A historical training row must be reconstructed at its prediction timestamp.
- Point-in-time joins need event/effective time, availability time, freshness, and deterministic version rules.
- Feature stores can unify training and serving paths, but their contracts and materialization behavior still need tests.
- Log real serving inputs and compare them with offline reconstruction to catch skew before it appears as model-quality regression.

## References

1. [Feast — Point-in-time joins](https://docs.feast.dev/getting-started/concepts/point-in-time-joins) — historical feature retrieval, TTL semantics, and availability/created-time filtering.
2. [Google — Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml) — Rules 29, 31, 32, and 37 on serving-feature logging, changing tables, shared code, and skew measurement.
3. [Google ML Crash Course — Production ML systems: Monitoring pipelines](https://developers.google.com/machine-learning/crash-course/production-ml-systems/monitoring) — schema, engineered-feature tests, and training-serving skew checks.
4. [TensorFlow Transform — Data preprocessing best practices](https://www.tensorflow.org/tfx/guide/tft_bestpractices) — reuse transformations and learned preprocessing state for training and serving.
5. [scikit-learn — Common pitfalls and recommended practices](https://scikit-learn.org/stable/common_pitfalls) — leakage-safe preprocessing and pipelines.
