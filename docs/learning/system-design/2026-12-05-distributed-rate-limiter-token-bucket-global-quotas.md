# Designing a Distributed Rate Limiter: Token Buckets, Global Quotas, and Failure Semantics

- **Date:** 2026-12-05
- **Domain:** LLD/HLD (System Design)
- **Level:** Intermediate to advanced
- **Prerequisites:** HTTP APIs, Redis basics, concurrency, latency/availability trade-offs

## 1. Problem and motivation

A rate limiter decides whether an operation may proceed based on a policy such as:

- a user may make 100 requests per minute;
- a tenant may consume 50,000 tokens per hour;
- a payment endpoint may accept 5 attempts per second per account;
- a downstream provider may receive at most 2,000 calls per minute globally.

It protects capacity, controls cost, limits abuse, and makes resource allocation fair. It is not the same as a queue: a *policing* limiter immediately allows or rejects, while a *shaper* delays work for later execution.

The hard part is not incrementing a counter. It is making a correct decision when many application instances receive concurrent requests, policy changes while traffic is flowing, a shared state store becomes unavailable, and traffic is spread across regions.

### Requirements to clarify

Before drawing boxes, define:

1. **Identity:** API key, authenticated user, tenant, IP, route, model, or a combination?
2. **Cost unit:** request count, bytes, tokens, CPU estimate, or weighted operation cost?
3. **Window semantics:** fixed calendar window, rolling window, or sustained rate with bounded burst?
4. **Scope:** per process, per region, or globally across regions?
5. **Consistency:** may a small overshoot be tolerated, or must quota be hard?
6. **Failure policy:** fail open, fail closed, or use a bounded local fallback?
7. **Response contract:** remaining quota, reset/retry time, and standard HTTP status/headers?

A policy should be explicit, versioned configuration, for example:

`(tenant=acme, route=/exports, capacity=60, refill=1 token/s, cost=5)`

This means up to 60 tokens can be accumulated, one token is replenished per second, and an export costs five tokens.

## 2. Algorithm foundations

### Fixed window

Divide time into buckets of width (W). Increment a counter for the current bucket and allow while count ≤ limit.

It is simple and cheap, but has a boundary burst: with a limit of 100/minute, a client can send 100 requests just before a boundary and another 100 just after it. The short interval can therefore see nearly 200 requests.

### Sliding-window log

Store timestamps for accepted requests and remove entries older than (W). Allow if fewer than (L) timestamps remain.

This is exact for a rolling window, but stores (O(L)) timestamps per active identity and requires pruning. It can be expensive for high-volume keys.

### Sliding-window counter

Keep counts for the current and previous fixed windows. Estimate the rolling count by weighting the previous window by the fraction that overlaps the current rolling interval:

`estimate = current + previous × (1 - elapsed_in_current_window / W)`

It uses constant state per identity and smooths boundary bursts, but is an approximation: it assumes requests were uniformly distributed in the previous bucket.

### Token bucket

A bucket has capacity (B), current tokens (T), refill rate (r) tokens/second, and last update time (t_0). At time (t):

[
T' = min(B,; T + max(0,t-t_0)r)
]

A request with cost (c) is allowed iff (T' ge c). If allowed, persist (T=T'-c); otherwise persist the refilled balance and return a retry estimate:

[
retryAfter = (c-T')/r
]

The bucket bounds instantaneous burst by (B) and long-term average consumption by (r). Fractional tokens avoid quantization errors for rates that do not divide evenly into seconds.

Example: capacity 10, refill 2 tokens/second. At 12:00:00 the bucket is full. A burst of 8 requests leaves 2 tokens. A request 1.5 seconds later sees (2+3=5) tokens. A cost-6 request is denied; it needs another 0.5 seconds. The limiter must not subtract tokens on a denied request.

A token bucket is often a good API default because it allows controlled bursts while constraining sustained usage. A leaky-bucket shaper is preferable when output must leave at a smooth rate rather than merely be admitted.

## 3. Distributed architecture

A practical design separates the policy/control plane from the request data plane.

```text
                 Policy Admin / Config API
                           |
                     Versioned Rules
                           |
Client -> Edge/Gateway -> Local Policy Cache
              |                  |
              |                  v
              +----------> Rate Limit Service
                               |
                         Redis Cluster
                         (atomic state)
                               |
                         Allow / Deny
                               |
                        Backend Service
```

**Control plane**
- validates policy bounds and identity dimensions;
- publishes immutable, versioned rules;
- distributes updates to gateways with a bounded cache TTL;
- audits who changed a quota and when.

**Data plane**
- derives a canonical identity and policy key;
- obtains the active policy version;
- evaluates the algorithm atomically;
- returns a decision and useful metadata;
- emits sampled metrics without logging secrets.

The gateway can call a dedicated rate-limit service over gRPC/HTTP, or execute a local library against Redis. A separate service centralizes policy and protects implementation consistency; direct Redis access removes a network hop but couples every gateway to the state schema and Redis availability.

### Key design

Use an unambiguous, bounded key format, such as:

`rl:v3:{tenant_42}:route_exports`

Hash the raw API key or user identifier before putting it into a storage key; never place credentials in Redis key names or logs. Include policy version or algorithm namespace when a migration must not interpret old state using new semantics. In Redis Cluster, multi-key scripts must use compatible hash tags so the keys share a slot.

Avoid arbitrary client-provided identity dimensions. Normalize case and encoding, define proxy trust rules before using IP addresses, and cap key cardinality to prevent attackers from creating millions of one-off keys.

## 4. Atomic token-bucket evaluation

The read-refill-check-write sequence must be one atomic operation. If two gateways independently read 1 token, both can allow a request and both write 0: the system has overspent the quota.

A Redis Lua script can atomically:
1. obtain authoritative time from Redis (or use a carefully controlled server timestamp);
2. read tokens and last-refill timestamp;
3. refill and cap at capacity;
4. compare against request cost;
5. subtract only on allow;
6. persist state and set a TTL;
7. return allowed, remaining tokens, and retry-after.

Illustrative pseudocode:

```lua
-- KEYS[1] = bucket key
-- ARGV = capacity, refill_per_second, cost
local now_parts = redis.call('TIME')
local now = tonumber(now_parts[1]) + tonumber(now_parts[2]) / 1000000

local capacity = tonumber(ARGV[1])
local rate = tonumber(ARGV[2])
local cost = tonumber(ARGV[3])

local state = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(state[1]) or capacity
local last = tonumber(state[2]) or now

local elapsed = math.max(0, now - last)
tokens = math.min(capacity, tokens + elapsed * rate)

local allowed = 0
local retry = 0
if tokens >= cost then
  tokens = tokens - cost
  allowed = 1
else
  retry = (cost - tokens) / rate
end

redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', now)
redis.call('EXPIRE', KEYS[1], math.ceil(capacity / rate) + 60)
return {allowed, tokens, retry}
```

This is a teaching sketch, not drop-in production code. Validate that capacity, rate, and cost are positive and bounded before invoking it; handle rate=0 separately; constrain numeric precision; return a clear error for malformed state; and test script behavior across Redis failover and version changes. Expiration should exceed the time needed to refill an empty bucket, otherwise a key expiring early may recreate a full bucket and grant an unintended burst.

Redis executes a script atomically relative to other commands on that server, but this does not mean the quota is durable across every failure mode. Replication, persistence, failover, and multi-region semantics still matter.

## 5. Worked request path

Assume tenant `acme` has:
- capacity (B=20);
- refill (r=4) tokens/second;
- current state: 3 tokens at timestamp 100.0;
- request arrives at 101.25 and costs 7 tokens.

Refill adds (1.25 × 4 = 5) tokens. The bucket becomes 8, so the request is allowed and 7 are consumed. Persist 1 token at 101.25.

A second request costing 3 tokens at 101.5 sees 2 seconds? No: only 0.25 seconds elapsed, so it adds 1 token. Balance becomes 2; the request is denied. It needs (1/4 = 0.25) seconds to become eligible.

The atomic operation is the linearization point: concurrent callers are ordered by the Redis script execution, and each sees the state left by the previous script.

## 6. Global quotas and multi-region choices

A single Redis primary per region gives low latency and strong serialization within that region, but a tenant can multiply its effective quota by sending traffic to multiple regions.

There are several approaches:

| Design | Benefit | Cost / limitation |
|---|---|---|
| Central global limiter | One authoritative decision | Cross-region latency and dependency |
| Independent regional buckets | Fast and resilient | Aggregate quota is multiplied by region count |
| Static quota partitioning | Local decisions with bounded aggregate budget | Capacity can be stranded in quiet regions |
| Token leasing | Regions obtain bounded token batches from a coordinator | Lease sizing, expiry, and unused-token accounting |
| Approximate replicated counters | High availability and locality | Concurrent regions may overshoot |

For partitioning, if the global rate is 1,000 requests/s across four regions, allocating 250/s to each gives a hard aggregate ceiling but wastes unused capacity. A coordinator can lease batches of 500 tokens to regions; each region spends locally until the lease is exhausted. The global overshoot is bounded by the sum of outstanding leases, assuming leases are not duplicated and expired leases cannot continue to spend.

For strict financial or safety quotas, do not pretend eventually consistent counters provide a hard global bound. Centralize the decision or use a carefully designed reservation/lease protocol with explicit failure semantics.

## 7. Failure behavior and overload protection

The limiter itself is on the request critical path. Decide behavior per route and risk class:

- **Fail open:** if Redis is unavailable, pass requests. Protects availability but removes the quota exactly during a possible overload.
- **Fail closed:** reject when a decision cannot be made. Protects the dependency and cost budget but turns limiter outages into API outages.
- **Bounded local fallback:** each instance receives a conservative local budget. This preserves some service while limiting worst-case bypass, but total allowance depends on instance count and autoscaling churn.
- **Queue/shaping:** suitable for asynchronous work with bounded queue length and deadlines; not a substitute for immediate admission control.

Use timeouts shorter than the request's remaining latency budget, circuit breakers, bounded concurrency to the limiter, and jittered retries only where retrying is safe. Do not let every application thread wait indefinitely for Redis.

Return HTTP 429 for a quota denial, with a meaningful `Retry-After` where possible. Distinguish quota denials from limiter infrastructure errors (often 503 if fail-closed). Include policy limit and remaining metadata only when it does not reveal sensitive tenant information.

## 8. Realistic engineering scenario: protecting an LLM gateway

An LLM gateway may enforce three dimensions simultaneously:
1. requests per minute per API key;
2. input/output tokens per minute per tenant;
3. provider-wide requests per second per model deployment.

A request has an estimated cost before dispatch and a measured cost after completion. Reserve estimated tokens before calling the provider, then reconcile the reservation with actual usage. If the provider call fails, refund only when it is certain no billable work occurred; ambiguous timeouts must not automatically refund because the provider may have processed the request.

Use separate buckets for request count and token budget. A request that passes one but fails the other must not consume one quota accidentally unless that reservation policy is intentional. Implement a reservation identifier and idempotent settlement operation for multi-step accounting. For a strict budget, reservations need durable state and expiry/reconciliation, not just an in-memory counter.

## 9. Observability and operations

Track:
- allowed and denied requests by policy/route (not raw user identity);
- limiter latency p50/p95/p99 and Redis error/timeout rates;
- active bucket cardinality and memory;
- fail-open/fail-closed decisions;
- local fallback usage and estimated overshoot;
- policy propagation lag and version distribution;
- hot keys and per-shard load.

Avoid a metric label per user or API key: unbounded cardinality can make the monitoring system fail. Use sampled, privacy-safe diagnostics for individual investigations. Alert on limiter dependency saturation before it becomes a gateway-wide outage.

## 10. Trade-offs and common pitfalls

- **Fixed-window boundary bursts:** choose sliding or token-bucket semantics if boundaries matter.
- **Non-atomic check then increment:** concurrent requests overspend.
- **Client clocks:** skew and clock jumps corrupt refill calculations; prefer one authoritative time source per atomic evaluation.
- **Early key expiry:** can recreate a full bucket too soon.
- **Hot global key:** a single popular tenant or global policy can bottleneck one Redis shard.
- **Identity spoofing:** trusting arbitrary forwarded IP headers lets clients evade limits.
- **Unbounded dimensions:** attackers can create unlimited buckets.
- **Policy rollout races:** gateways evaluating different policy versions create inconsistent outcomes; expose version and define propagation guarantees.
- **Retries:** clients retrying immediately after 429 or timeout can amplify overload; return retry guidance and use exponential backoff with jitter.
- **Algorithm migration:** changing from fixed window to token bucket needs an explicit state transition or a documented temporary enforcement gap.
- **False precision:** a Redis script is atomic on its execution primary, not a magical globally linearizable multi-region quota service.

## 11. Interview questions

1. Why can a fixed-window limiter allow nearly twice the configured rate near a boundary?
2. Derive the token refill equation and the retry-after calculation.
3. Why must read/refill/decide/write be atomic?
4. How would you prevent one tenant from bypassing a quota by switching gateway instances?
5. Compare a centralized global limiter with regional token leases.
6. What is the failure policy for login, search, and paid LLM inference endpoints, and why might they differ?
7. How do you avoid hot keys and unbounded Redis key cardinality?
8. How would you change a live policy without producing inconsistent behavior across gateways?
9. How would you account for a request whose downstream provider timed out but may have completed work?

## 12. Exercise

Design a limiter for a multi-tenant export API with:
- 60 requests/minute per user;
- 10 concurrent exports per tenant;
- a global cap of 200 exports/minute;
- traffic across three regions;
- a Redis outage requirement of no more than 30 seconds of degraded enforcement.

Deliver:
1. algorithm choice and key schema for each policy;
2. sequence diagram for admission and completion;
3. global quota strategy and a numerical bound on overshoot;
4. fail-open/closed and local fallback rules;
5. handling for retries, duplicate requests, and policy changes;
6. dashboards and alerts;
7. load tests for boundary bursts, concurrent requests, clock jumps, failover, and hot tenants.

A strong answer distinguishes *rate* (starts per unit time) from *concurrency* (work in flight), and explains why these require separate controls.

## 13. References

1. [Redis: Rate limiter use case](https://redis.io/docs/latest/develop/use-cases/rate-limiter/) — algorithms, atomic Lua evaluation, and distributed deployments.
2. [Redis: Token bucket rate limiter with Node.js](https://redis.io/docs/latest/develop/use-cases/rate-limiter/nodejs/) — practical implementation and script flow.
3. [Redis: Build 5 Rate Limiters with Redis](https://redis.io/learn/howtos/ratelimiting/) — comparison of fixed, sliding, token, and leaky bucket approaches.
4. [Redis: Using Redis with Envoy for global rate limiting](https://redis.io/docs/latest/integrate/envoy/) — gateway integration and failure-mode behavior.
5. [Envoy: Global rate limiting](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/other_features/global_rate_limiting) — architecture of an external global rate-limit service.
