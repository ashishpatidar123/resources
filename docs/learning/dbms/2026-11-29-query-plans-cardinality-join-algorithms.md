---
title: "Query Plans Under Pressure: Cardinality Estimation, Join Algorithms, and EXPLAIN ANALYZE"
date: 2026-11-29
domain: DBMS
level: Intermediate–Advanced
prerequisites:
  - SQL joins, filtering, indexes
  - Basic database pages and cost concepts
---

# Query Plans Under Pressure: Cardinality Estimation, Join Algorithms, and EXPLAIN ANALYZE

**Domain:** DBMS · **Level:** Intermediate–Advanced · **Date:** 2026-11-29

## 1. Why query plans matter

SQL describes *what* result you want, not the order or algorithm the database must use to produce it. For a query involving filters, joins, sorting, and aggregation, many execution strategies are semantically equivalent but have radically different costs.

A database optimizer estimates the cost of candidate plans using table/index statistics, available access paths, CPU and I/O cost parameters, and assumptions about the data. It selects a plan it expects to be cheap. The optimizer is not omniscient: bad estimates can make it choose a disastrous plan.

The practical skill is not “force an index.” It is:

1. Read the execution plan as a tree.
2. Find where estimated cardinality diverges from actual cardinality.
3. Understand which algorithm and data access pattern that node uses.
4. Identify the upstream reason for the error.
5. Make a targeted change, then measure again.

## 2. From SQL to a physical plan

A simplified query-processing pipeline is:

~~~text
SQL
  -> Parse / validate
  -> Rewrite (views, rules, simplifications)
  -> Logical query representation
  -> Optimizer: access paths + join order + algorithms
  -> Physical plan (operator tree)
  -> Executor
~~~

The optimizer may consider:

- **Access paths:** sequential scan, index scan, bitmap scan, partition pruning.
- **Predicate placement:** push filters as close to the data source as semantics permit.
- **Join order:** join A to B first, or B to C first, etc.
- **Join algorithms:** nested loop, hash join, merge join.
- **Other operators:** sort, aggregate, materialize, limit, and so on.

A plan is a tree of operators. Leaves generally read data; parent operators consume their children and produce rows.

## 3. Cardinality: the optimizer's most consequential estimate

**Cardinality** is the number of rows produced by a relation or operator. **Selectivity** is the fraction of rows expected to satisfy a predicate.

For a table with N rows and a predicate with selectivity s:

\[
\hat{R}=N \times s
\]

If a table has 10 million rows and a predicate is believed to match 0.2%:

\[
10{,}000{,}000 \times 0.002 = 20{,}000
\]

The optimizer estimates cardinality at each stage—not only at the final result. That influences whether it chooses an index, how it orders joins, which side of a hash join to build, and whether sorting or materializing is worthwhile.

### Where estimates come from

Engines collect approximate statistics such as:

- row and page counts;
- distinct-value counts;
- null fraction;
- most-common values and frequencies;
- histograms for ranges;
- correlation and, in some engines, multi-column statistics.

Statistics are sampled and can be stale. Real data may be skewed, correlated, or change quickly.

### The independence trap

A simple estimator may assume two predicates are independent:

\[
P(A \land B) \approx P(A)P(B)
\]

Suppose 10% of all orders are refunded, and 20% are mobile. Under independence, 2% match both. But if refunds are disproportionately mobile orders, the real fraction might be 8%.

That four-fold error flows into later joins and aggregates. When the optimizer repeatedly underestimates intermediate rows, it may select a plan whose memory or repeated-work assumptions are badly wrong.

PostgreSQL supports extended statistics (e.g. multivariate most-common values, dependencies, and distinct counts) for some same-table correlations. These statistics help, but they do not solve every cross-table join estimation problem.

## 4. The three major join algorithms

Consider an equi-join:

<code>SELECT ... FROM A JOIN B ON A.key = B.key</code>

### 4.1 Nested-loop join

For each row in the outer input, search the inner input for matching rows.

~~~text
for each row a in outer:
    for each row b in inner (or index lookup by a.key):
        if a.key == b.key:
            emit (a, b)
~~~

**Cost intuition:**

- Without an index or reusable inner structure: roughly O(|A| × |B|).
- With an index on the inner join key: approximately |A| index probes plus matching-row retrievals; often attractive when the outer input is small.

**Best fit:** a small outer relation, highly selective filter, or efficient index lookup on the inner side. It can also be effective when a LIMIT allows early termination.

**Danger:** a planner expects 50 outer rows, but there are really 500,000. A repeated inner lookup can explode.

### 4.2 Hash join

For an equi-join, build a hash table from one input, then probe it with the other.

~~~text
build:
    for each row b in build_input:
        hash_table[hash(b.key)].append(b)

probe:
    for each row a in probe_input:
        candidates = hash_table[hash(a.key)]
        compare keys to handle collisions
        emit matching pairs
~~~

Expected work is often near O(|A|+|B|), plus the cost of outputting matches. It requires memory for the hash table. If it does not fit, the engine may partition/spill data to disk, increasing I/O and latency.

**Best fit:** large inputs with equi-join conditions, especially when one side can be filtered down enough to build an efficient hash table.

**Danger:** choosing a large build side, poor memory estimates, skewed keys, or spilling. A hash join is not “always faster”; its build cost and memory budget matter.

### 4.3 Merge join

Both inputs must be ordered by the join key. The executor advances through the sorted inputs, matching equal-key groups.

~~~text
while both inputs have rows:
    if A.key < B.key: advance A
    else if A.key > B.key: advance B
    else:
        emit matching key group
        advance through the equal-key groups
~~~

If inputs are already ordered (e.g., via compatible indexes), the join can be close to linear. If they need sorting, the sort cost is often approximately O(n log n), plus memory and possible disk spill.

**Best fit:** large inputs already ordered, useful indexes, or workloads where the ordering is also needed for downstream operations.

**Danger:** paying for two expensive sorts when a hash join would be cheaper. Duplicate join keys can produce large groups and large output.

### Quick comparison

| Algorithm | Core work | Usually attractive when | Main risk |
|---|---|---|---|
| Nested loop | Outer rows × inner lookups | Outer side is small; inner index is selective | Repeated probes become enormous |
| Hash join | Build hash + scan/probe | Large equi-join inputs | Memory pressure, spill, skew |
| Merge join | Sort + linear merge | Inputs ordered or sorting reused | Sort cost and spill |

These are tendencies, not rigid rules. Optimizers also consider filters, output size, available indexes, memory, parallelism, and downstream operators.

## 5. Join order: why the intermediate result matters

For three tables, these plans can all be logically valid:

<code>(A JOIN B) JOIN C</code>, <code>(A JOIN C) JOIN B</code>, <code>(B JOIN C) JOIN A</code>

But the first join's output may be tiny or enormous. If joining two tables produces 50 rows, joining those to a large table is different from producing 100 million rows first.

The number of possible join orders grows rapidly with table count. Optimizers use search strategies and pruning; some systems switch to heuristics when exhaustive search becomes too expensive.

**Rule of thumb:** filter early *when semantics permit*, and avoid producing a huge intermediate result. However, a predicate cannot always be pushed below an outer join without changing results. The optimizer must preserve SQL semantics, including null extension, grouping, and subquery behavior.

## 6. Reading an EXPLAIN plan

In PostgreSQL:

~~~sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE)
SELECT ...;
~~~

- **EXPLAIN** shows the estimated plan without running the query.
- **ANALYZE** executes it and reports actual row counts and timing. Use care: it really runs the statement, so for mutating statements, test safely.
- **BUFFERS** reports buffer activity (hits/reads/writes) and helps distinguish CPU-heavy work from data access.
- **VERBOSE** adds detail.
- JSON output is useful for tooling.

Example plan shape:

~~~text
Hash Join  (cost=... rows=500 width=...)
  Hash Cond: (o.customer_id = c.id)
  -> Seq Scan on orders o  (cost=... rows=120000 width=...)
       Filter: (status = 'paid')
  -> Hash
       -> Seq Scan on customers c  (cost=... rows=5000 width=...)
            Filter: (tier = 'enterprise')
~~~

Read from the leaves upward:

1. Which scans read the base tables?
2. Which filters reduce rows, and how many rows remain?
3. Which input is used to build the hash table?
4. What does the join produce?
5. What happens next (aggregate, sort, limit, etc.)?

<code>cost=startup..total</code> is an optimizer estimate in arbitrary cost units, not milliseconds. <code>rows</code> is estimated output cardinality; <code>width</code> is estimated average row width. Startup cost can matter when a parent stops early, e.g. with LIMIT.

With <code>EXPLAIN ANALYZE</code>, compare estimates with actuals at each node. In PostgreSQL, actual row counts shown with <code>loops &gt; 1</code> are per-loop averages; multiply rows by loops to understand total tuple production approximately. Avoid adding node times together because parent timings include work from children.

## 7. Worked example: find the estimate that breaks the plan

Assume a commerce database:

- <code>orders</code>: 20 million rows; columns include <code>customer_id</code>, <code>status</code>, <code>channel</code>, <code>created_at</code>, <code>amount</code>.
- <code>customers</code>: 400,000 rows; columns include <code>id</code>, <code>tier</code>, <code>region</code>.
- Query: revenue from paid mobile orders for enterprise customers in the last 30 days, grouped by region.

~~~sql
SELECT c.region, SUM(o.amount)
FROM orders o
JOIN customers c ON c.id = o.customer_id
WHERE o.status = 'paid'
  AND o.channel = 'mobile'
  AND o.created_at >= CURRENT_DATE - INTERVAL '30 days'
  AND c.tier = 'enterprise'
GROUP BY c.region;
~~~

Imagine the plan estimates:

| Node | Estimated rows | Actual rows |
|---|---:|---:|
| orders filter | 18,000 | 220,000 |
| enterprise customers | 12,000 | 15,000 |
| join | 7,000 | 190,000 |

The join's estimate is off by roughly 27×. The optimizer may have assumed <code>status</code> and <code>channel</code> are independent, or it may have stale statistics about recent data. The final aggregate is then fed far more rows than the plan expected.

**How to diagnose:**

1. Find the first node where actual rows diverge significantly from estimated rows. Errors at the bottom propagate upward.
2. Check whether table statistics are current: in PostgreSQL, inspect <code>pg_stat_all_tables</code> and consider <code>ANALYZE orders</code>.
3. Check the relevant <code>pg_stats</code> values (MCVs, histogram, distinct counts).
4. If same-table predicates are correlated, consider extended statistics:

   ~~~sql
   CREATE STATISTICS orders_status_channel_stats
       (mcv, dependencies)
   ON status, channel
   FROM orders;

   ANALYZE orders;
   ~~~

5. Re-run the query and compare the plan and measurements. Don't assume the estimate improves—verify.
6. If the first mismatch is a join estimate rather than a base filter, investigate key uniqueness, value skew, nulls, and whether filters are being applied in the expected place.

This is an illustrative example; exact plan shape and estimates depend on the engine, data distribution, indexes, version, and statistics.

## 8. A practical performance-debugging workflow

### Step 1 — Reproduce and measure

Capture the query, bind values, database version, schema, indexes, data volume, and runtime conditions. Compare p50/p95/p99 if the issue is production latency, not only a single execution.

### Step 2 — Obtain the plan

Use <code>EXPLAIN</code> first. Then use <code>EXPLAIN ANALYZE</code> in a safe environment or carefully on a read-only query. The latter adds measurement overhead and may warm caches.

### Step 3 — Locate the first major estimate error

A large estimate/actual mismatch is often more actionable than the slowest-looking node. A parent may simply inherit a bad estimate from a child.

A useful rough ratio:

\[
q = \frac{\max(\text{estimated rows},\text{actual rows})}
         {\max(1,\min(\text{estimated rows},\text{actual rows}))}
\]

Large q signals an estimation problem. It is a diagnostic heuristic, not a universal threshold.

### Step 4 — Identify the physical cost

- Repeated inner scans or index lookups? Inspect outer cardinality and loop count.
- Hash node with large memory/spill? Check build side, row width, memory budget, skew.
- Sort? Check whether an index or earlier ordering can avoid/reuse it.
- Large sequential scan? Is most of the table needed? Is the filter selective? Are partitions pruned?
- Huge join output? Verify the join predicate and key distribution. The database may be correctly producing a large result.

### Step 5 — Change one thing at a time

Possible fixes include refreshing statistics, adding targeted multi-column statistics, a better index, reducing row width, rewriting a predicate to be sargable, partition pruning, or correcting query logic. Indexing every column or forcing a join type can worsen writes and other queries.

### Step 6 — Verify under representative conditions

Measure the new plan, actual rows, buffers, execution time, and resource use. Check warm and cold cache where relevant, concurrency, and parameter variation. Keep the change only if it improves the real workload without regressions.

## 9. Indexes and join algorithms are connected

Indexes influence the optimizer's alternatives, but index presence does not mean index use is always best.

- An index can make a nested-loop join economical when the outer side is small.
- A sequential scan plus hash join can be cheaper when most rows are needed.
- An index ordered by a join key can make merge join attractive or avoid a sort.
- A composite index's leading columns, selectivity, covering behavior, and correlation with physical order matter.
- An index adds write, storage, and maintenance cost; it should be justified by actual workload.

Avoid treating <code>Seq Scan</code> as inherently bad. Scanning a large fraction of a table sequentially may be cheaper than random index lookups plus heap fetches.

## 10. Trade-offs and limitations of cost-based optimization

- **Estimated vs. actual:** plans are selected using estimates; execution may differ because of skew, parameter values, cache state, concurrency, or resource contention.
- **Statistics freshness:** frequent changes and data skew can make sampled statistics less representative.
- **Search space:** more joins create more alternatives; optimizing planning time itself becomes a trade-off.
- **Memory assumptions:** hash and sort nodes can spill when estimates/budgets are wrong.
- **Parameter sensitivity:** one generic plan may be good for common values and poor for rare values.
- **Cost model portability:** a cost unit is not a wall-clock unit and defaults may not reflect your hardware.

## 11. Common mistakes

1. **“An index scan is always faster.”** For high selectivity, random heap reads can be more expensive than a sequential scan.
2. **Only inspect the root node.** The root often hides where the first bad estimate appears.
3. **Compare cost directly to milliseconds.** Cost is an internal relative estimate.
4. **Treat every row estimate mismatch as a missing index.** It may be stale statistics, correlation, skew, or wrong query semantics.
5. **Force join order/type too early.** Hints or planner settings can become brittle as data changes.
6. **Ignore loops.** A small inner operation executed 100,000 times can dominate.
7. **Ignore output cardinality.** Sometimes the query is slow because it must produce millions of rows.
8. **Run ANALYZE blindly.** It can help when statistics are stale, but it is not a universal cure for complex correlations or cross-table estimates.
9. **Use EXPLAIN ANALYZE casually on writes.** It executes the statement; side effects are real unless handled safely.

## 12. Interview questions

1. Explain nested-loop, hash, and merge join. What data sizes or access paths favor each?
2. Why can a nested-loop join be excellent with a small outer table and an index?
3. What happens when a hash join's build table exceeds memory?
4. Why can stale or inaccurate cardinality estimates produce a bad join order?
5. Explain selectivity and cardinality. How do histograms and most-common-value statistics help?
6. What is the independence assumption? Give a counterexample.
7. Why might a sequential scan beat an index scan?
8. What does <code>EXPLAIN ANALYZE</code> reveal that <code>EXPLAIN</code> doesn't?
9. How would you investigate a query that suddenly became 20× slower after a data-growth event?
10. What risks come from forcing a join algorithm or join order?

## 13. Exercise

Create two tables: <code>orders</code> with at least 1 million rows and <code>customers</code> with 100,000 rows. Generate skewed data so that a small number of customers account for a large fraction of orders, and <code>status</code> and <code>channel</code> are correlated.

Write a query joining recent orders to customers and filtering by customer tier and order status.

1. Capture <code>EXPLAIN</code> and <code>EXPLAIN ANALYZE</code>.
2. Identify the first node with a large estimated-vs-actual row discrepancy.
3. Compare a plan with a selective index on the inner join key against a plan using a hash join.
4. Update statistics; if appropriate, create multi-column statistics on correlated columns and re-analyze.
5. Compare actual runtime, rows, loops, buffer hits/reads, and any sort/hash spill information.
6. Explain why your preferred plan changes (or doesn't) as the filter selectivity changes.

## References

- [PostgreSQL — Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html): reading plan trees, costs, actual rows, buffers, and caveats.
- [PostgreSQL — Statistics Used by the Planner](https://www.postgresql.org/docs/current/planner-stats.html): table/column statistics and extended statistics.
- [PostgreSQL — Planner/Optimizer](https://www.postgresql.org/docs/18/planner-optimizer.html): plan alternatives, nested-loop/hash/merge join, and join-order search.
- [MySQL 8.4 — EXPLAIN Statement](https://dev.mysql.com/doc/refman/8.4/en/explain.html): estimated vs. actual iterator rows, timing, loops, and TREE output.
- [MySQL 8.0 — Hash Join Optimization](https://dev.mysql.com/doc/refman/8.0/en/hash-joins.html): when MySQL uses hash joins and how to inspect them.
