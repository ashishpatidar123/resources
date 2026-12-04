# Property-Based Testing: Generators, Invariants, and Shrinking

**Date:** 2026-12-04  
**Domain:** Software Engineering  
**Level:** Intermediate to Advanced  
**Prerequisites:** Unit testing, functions and data structures, basic Python or another mainstream language

## 1. Why property-based testing?

Example-based tests assert that a particular input produces a particular output. They are indispensable, but the test author must anticipate every important boundary, combination, and malformed input.

Property-based testing (PBT) changes the unit of specification: describe a rule that should hold for a broad class of inputs, then let a generator explore that class. When the rule fails, the framework attempts to shrink the failing input into a smaller counterexample.

PBT is not a proof that a property holds for all possible inputs. It is systematic randomized testing guided by a specification. Its value comes from combining:
- **A meaningful property:** a precise invariant or relation between operations.
- **A useful generator:** inputs distributed across normal, boundary, and unusual cases.
- **A shrinker:** reduction toward a comprehensible failing example.
- **Reproducibility:** recorded seeds/examples and a way to promote failures into permanent regression tests.

It complements, rather than replaces, example-based tests, integration tests, fuzzing, and formal verification.

## 2. Foundations: what counts as a property?

A property is a statement expected to hold for every input in a specified domain. The domain matters: a parser property may apply only to valid UTF-8 strings; a transfer operation may require non-negative amounts and sufficient balance.

Common property patterns:

| Pattern | Example |
|---|---|
| Invariant | Sorting preserves the multiset and length of a collection |
| Round trip | decode(encode(x)) = x for supported values |
| Idempotence | normalize(normalize(x)) = normalize(x) |
| Metamorphic relation | Scaling all coordinates by k scales a distance by |k| |
| Differential | Optimized implementation agrees with a simple reference model |
| State-machine invariant | A queue's size equals successful pushes minus successful pops |

A weak property can pass while the implementation is wrong. For sorting, checking only that output is ordered is insufficient: an implementation returning an empty list would pass. Also assert preservation of elements.

A useful review question is: **If I replaced the implementation with a trivial or obviously wrong function, could this property still pass?** If yes, strengthen the property.

## 3. Generators: explore the input domain deliberately

A generator is not just a source of random values. It encodes the legal input space and influences which bugs are likely to be observed.

For a collection-processing function, consider:
- Empty and singleton collections.
- Duplicate-heavy and already sorted data.
- Reverse-sorted data.
- Values at numeric boundaries.
- Skewed distributions and very large sizes.
- Structured values with relationships between fields.

Uniform random data is often a poor model of production data. For example, uniformly random account balances may rarely generate the exact boundary where a fee equals the balance. Use weighted generation or explicit boundary examples.

Avoid excessive filtering (generating arbitrary values and rejecting most of them). It wastes test cases and can make coverage unpredictable. Prefer constructing valid values directly. For dependent fields, use a composite generator that chooses a valid base value and derives the dependent values from it.

### Example with Hypothesis (Python)

```python
from hypothesis import given, strategies as st

def normalize_path(parts: list[str]) -> list[str]:
    out = []
    for part in parts:
        if part == "" or part == ".":
            continue
        if part == "..":
            if out:
                out.pop()
        else:
            out.append(part)
    return out

@given(st.lists(st.text().filter(lambda s: "/" not in s)))
def test_normalization_is_idempotent(parts):
    once = normalize_path(parts)
    assert normalize_path(once) == once
```

This is a useful start, but the generator and specification must agree on semantics. If `..` is meaningful, it should be generated deliberately; the filter above only excludes slash-containing components. A separate property can check that output contains neither empty nor dot components. For path handling, platform-specific separators and absolute-path semantics require additional domain modeling.

## 4. Shrinking: turn a failure into an explanation

A generated failure may contain hundreds of fields or a long operation sequence. Shrinking repeatedly tries simpler candidates while preserving the failure.

Typical reductions include:
1. Remove chunks or elements from a collection.
2. Replace numbers with simpler values such as zero or values closer to a boundary.
3. Simplify strings.
4. Reduce nested structures.
5. Shorten a sequence of stateful operations.

The result is usually a **locally minimal** counterexample under the framework's shrink strategy, not necessarily the globally smallest mathematical input.

A shrinker must preserve the input's validity. If a test case represents a bank transfer with source and destination accounts, deleting the source account may produce an invalid case that never reaches the behavior under test. Construct shrinkable domain objects so reductions retain important invariants.

Shrinking is also diagnostic: if a failure shrinks to a two-element list, the bug may be in a pairwise interaction; if it shrinks to a boundary value, suspect overflow or off-by-one logic.

## 5. Worked example: finding a broken interval merge

Suppose an interval-merging implementation sorts intervals by start, then merges overlaps. A subtle bug uses `next.start <= current.end` when the domain defines closed intervals but forgets to update the end with the maximum endpoint.

A strong property compares the implementation to a deliberately simple reference model and checks structural invariants.

For closed intervals, two intervals overlap when `a.start <= b.end && b.start <= a.end`. A reference implementation can repeatedly merge any overlapping pair until no pair remains, then sort the result. It is slower (potentially quadratic or worse), but simple enough to serve as an oracle for small generated inputs.

Useful properties:
- Output intervals are sorted by start.
- No two output intervals overlap.
- Every input point is covered by the output union.
- The output union equals the input union (differential check against the reference model).

A generator should create valid intervals with `start <= end`, while biasing toward equal endpoints, nested intervals, duplicates, negative coordinates, and disjoint ranges.

Example counterexample after shrinking:

```text
Input:  [1, 5], [2, 3]
Expected: [1, 5]
Actual:   [1, 3]
```

The minimal case makes the defect obvious: the merge step replaced the current end with the smaller end instead of `max(current.end, next.end)`.

## 6. Stateful and model-based testing

Many important bugs appear only after a sequence of operations. A cache, queue, order service, or account ledger has behavior that depends on history.

Model-based testing maintains:
- A **system under test** (the real implementation).
- A **reference model** (a small, obviously correct representation).
- A generated sequence of commands.
- Invariants checked after every command.

For an LRU cache, generate operations such as `put(key, value)`, `get(key)`, and `erase(key)`. The model can use a simple list to track recency. After each operation, compare returned values and observable contents. The production cache may use a hash map plus doubly linked list; the model prioritizes clarity over speed.

Stateful shrinkers should remove operations and simplify arguments while retaining a valid command sequence. A useful failing sequence might shrink from 80 operations to: `put(A,1), put(B,2), get(A), put(C,3), get(B)`—enough to reveal incorrect eviction order at capacity two.

## 7. Real engineering scenario: validating a payment ledger

Imagine a ledger service that supports credits, debits, and transfers. A few hand-written tests may miss combinations such as repeated transfers, zero-value operations, concurrent updates, or retries after timeouts.

Define a reference model with integer minor units (paise/cents), and generate valid sequences:
- Credit an account.
- Debit only when sufficient funds exist.
- Transfer between distinct accounts.
- Retry an operation using the same idempotency key.

After every command, assert:
1. Total funds are conserved for transfers.
2. No account balance becomes negative if overdrafts are forbidden.
3. Repeating the same idempotency key does not apply the mutation twice.
4. The ledger's recorded entries reconcile with account balances.

Keep concurrency and database durability as separate test dimensions: a single-threaded model does not prove transaction isolation. Combine PBT with integration tests that inject retries, transaction aborts, and concurrent requests against the real database.

## 8. Operational practices and reproducibility

- Record the seed, framework version, failing example, and relevant configuration.
- Preserve every discovered bug as a deterministic regression test.
- Run a bounded fast profile on each pull request and a larger profile nightly.
- Track which input classes were actually exercised; a high example count is not evidence of good coverage.
- Keep generated tests deterministic where possible, especially in CI.
- Use timeouts and resource limits for recursive or adversarial inputs.
- Separate invalid-input behavior from valid-domain properties. Both matter, but they are different contracts.

When a failure occurs, first reproduce it exactly. Then inspect the shrunk example, identify the violated invariant, fix the defect, and add a focused regression test. Do not merely increase the number of generated examples until the failure disappears.

## 9. Trade-offs and limitations

**Strengths**
- Finds combinations humans do not think to enumerate.
- Exercises boundary cases and algebraic laws at scale.
- Shrinking often produces unusually actionable bug reports.
- Model-based testing is powerful for stateful APIs and data structures.

**Costs**
- Writing a good property can be harder than writing examples.
- Poor generators produce many irrelevant or invalid cases.
- Stateful models require maintenance and can accidentally duplicate implementation logic.
- Randomized tests can increase CI time and expose nondeterminism.
- A passing run samples the domain; it does not prove correctness.

PBT is especially effective for parsers, serializers, numeric algorithms, collections, protocol encoders, validators, and stateful components with a clear model. It is less directly useful for testing subjective UI behavior or external side effects unless those are abstracted behind deterministic models.

## 10. Common pitfalls

1. **Tautological properties:** asserting the implementation's own output against itself.
2. **Incomplete invariants:** sortedness without element preservation.
3. **Biased generators:** only generating easy, uniform, or small values.
4. **Over-filtering:** discarding most generated values rather than constructing valid ones.
5. **Invalid shrinking:** reducing a structured case into a meaningless input.
6. **Unreproducible failures:** not preserving seeds or minimized examples.
7. **Ignoring state:** testing each command independently when bugs depend on operation history.
8. **Confusing PBT with fuzzing:** coverage-guided fuzzing often searches for crashes and memory errors; PBT checks semantic properties. They complement each other.

## 11. Interview questions

1. How does property-based testing differ from example-based testing and fuzz testing?
2. What makes a property strong enough to catch a real defect?
3. Why are generators part of the test specification?
4. What is shrinking, and why might a shrunk result not be globally minimal?
5. How would you test a serializer without hard-coding expected output for every input?
6. How would you test an LRU cache using a reference model?
7. How do you make randomized failures reproducible in CI?
8. What are the risks of using the same algorithm in both the implementation and reference model?
9. How would you test idempotency in a payment API?
10. When would you prefer fuzzing, model checking, or formal verification?

## 12. Exercises

**Exercise A — Serializer:** Define properties for a JSON-like serializer/parser pair. Include round-trip preservation, deterministic encoding, and malformed-input behavior. Ensure the generator covers nested values, escaping, Unicode, and numeric boundaries.

**Exercise B — LRU cache:** Implement a simple list-based model and generate command sequences against a hash-map/list implementation. Check capacity, recency, returned values, and eviction behavior after every command.

**Exercise C — Ledger:** Generate valid credit/debit/transfer operations and verify conservation, non-negative balances, and idempotency. Then extend the integration test to inject retries and transaction failures.

**Exercise D — Shrinker design:** Define a shrink strategy for a sequence of queue operations. Explain how it preserves command validity while removing irrelevant history.

## 13. References

1. [Hypothesis documentation — Writing tests](https://hypothesis.readthedocs.io/en/latest/quickstart.html) — practical Python API and strategies.
2. [Hypothesis — Stateful testing](https://hypothesis.readthedocs.io/en/latest/stateful.html) — rule-based state machines and invariants.
3. [Integrated shrinking (Hypothesis engineering article)](https://hypothesis.works/articles/integrated-shrinking/) — why generator-aware shrinking matters.
4. [QuickCheck: Type-directed Property Testing (UCSD lecture)](https://cseweb.ucsd.edu/classes/wi15/cse230-a/lectures/lec-quickcheck.html) — properties, generators, and shrinking fundamentals.
5. [Introduction to Property-Based Testing — PyCon US (Zac Hatfield-Dodds and Ryan Soklaski)](https://www.youtube.com/watch?v=YwYIDpze52s) — practical Hypothesis walkthrough.
6. [Property Testing using QuickCheck](https://www.dcc.fc.up.pt/~pbv/aulas/tapf/handouts/quickcheck.html) — examples of generators and shrinking.

---

**Key takeaway:** The quality of property-based testing depends less on how many random inputs are generated and more on whether the properties capture the contract, the generators explore meaningful cases, and failures shrink into reproducible explanations.
