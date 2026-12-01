# Sack (DSU on Tree): Subtree Frequency Queries in O(n log n)

**Date:** 2026-12-01  
**Domain:** Data Structures & Algorithms  
**Level:** Intermediate → Advanced  
**Prerequisites:** Tree DFS, subtree sizes, Euler-tour order, frequency arrays, amortized analysis  
**Estimated study time:** 60–90 minutes

## Learning objectives

By the end, you should be able to:

- Recognize when many subtree queries repeatedly rebuild the same information.
- Explain the **heavy-child keep / light-child clear** strategy (often called sack or DSU on tree).
- Prove why each vertex is re-added only `O(log n)` times.
- Implement the technique with one global frequency structure.
- Decide when sack is preferable to small-to-large map merging, Euler-tour + Fenwick, or ordinary tree DP.

---

## 1. The problem pattern

A rooted tree has a value or color at every vertex. For **every** vertex `u`, we need a statistic of its subtree, for example:

- number of distinct colors;
- most frequent color(s), and the sum of those colors;
- number of vertices whose color equals `c`;
- a frequency threshold or another statistic maintained by adding one vertex at a time.

The brute-force approach is to traverse each subtree independently. In a chain of `n` vertices, the total number of visited vertices is:

`n + (n - 1) + ... + 1 = Θ(n²)`.

A normal tree DP is not enough if the answer depends on a large frequency distribution rather than a small fixed state. Sack reuses the largest child’s already-built state and only rebuilds the smaller parts.

### Recognition signals

Consider sack when:

1. There is a static rooted tree.
2. You need an answer for each subtree (or a batch of queries attached to subtree nodes).
3. The answer can be maintained by adding vertices to a global state.
4. Rebuilding a subtree from scratch is too expensive.

It is **not** the same as ordinary Disjoint Set Union. No parent-pointer union-find structure is involved. The name comes from a similar “keep the large part, rebuild the small part” amortization idea.

---

## 2. Two related techniques—do not confuse them

“DSU on tree” is used for two closely related implementations:

### A. Small-to-large container merging

Each subtree owns a set/map. Merge the smaller container into the larger one, often by swapping references first. An element moves only when its container at least doubles, so it moves `O(log n)` times. If each insertion costs `O(log n)` (for `std::map`), the total is commonly `O(n log² n)`.

### B. Sack / heavy-child keep

Use **one global data structure** with `add(vertex)` and `remove(vertex)` operations. Keep the largest child’s state, clear the smaller child states, then re-add those smaller subtrees into the retained state.

This lesson focuses on variant B. It avoids maintaining one map per vertex and can achieve `O(n log n)` when each add/remove is `O(1)`.

---

## 3. The invariant

Root the tree once. Let `size[u]` be the number of vertices in `u`'s subtree. For every vertex `u`, choose a child `heavy[u]` with maximum subtree size. All other children are **light**.

When processing `u`, the algorithm must reach this state before recording `answer[u]`:

> The global frequency structure contains exactly the vertices in `subtree(u)`.

The processing order is what establishes this invariant:

1. **Solve every light child with `keep = false`.** Its answer is computed, then its entire state is cleared.
2. **Solve the heavy child with `keep = true`.** Its state remains in the global structure.
3. **Re-add each light child's vertices.** A DFS Euler order makes each subtree a contiguous interval, so this is a simple range loop.
4. **Add `u` itself** and record its answer.
5. If this call has `keep = false`, clear the entire subtree of `u`; otherwise leave it in the global structure for the parent.

After step 4, the invariant holds. The cleanup in step 5 is what makes a light child safe to process independently.

### Why keep the largest child?

Suppose a node has child subtrees of sizes `s₁, s₂, ...`. The heavy child contributes the largest amount of already-computed state. Keeping that state avoids iterating through it again. Only light subtrees are replayed.

For a light child `v` of `u`, because `heavy[u]` is at least as large as `v`:

`size[u] ≥ 1 + size[v] + size[heavy[u]] ≥ 1 + 2 × size[v]`.

Therefore `size[v] < size[u] / 2`. Each time a vertex is re-added because it belongs to a light subtree, the enclosing subtree size at least doubles. A vertex can cross at most `⌊log₂ n⌋` light edges on its root-to-node path.

That is the amortized bound.

---

## 4. Worked example: sum of the most frequent colors

Use this tree (numbers above nodes are colors):

```text
                 1(1)
                /    \
             2(2)    3(1)
             / \       |
           4(2) 5(3)  6(3)
```

For every subtree, return the sum of all colors tied for maximum frequency.

| Subtree root | Color frequencies | Maximum frequency | Answer |
|---|---|---:|---:|
| 4 | `2:1` | 1 | 2 |
| 5 | `3:1` | 1 | 3 |
| 2 | `2:2, 3:1` | 2 | 2 |
| 6 | `3:1` | 1 | 3 |
| 3 | `1:1, 3:1` | 1 | 4 |
| 1 | `1:2, 2:2, 3:2` | 2 | 6 |

Subtree sizes: `size[2] = 3`, `size[3] = 2`; node 2 is the root’s heavy child.

Trace the root:

1. Process light child 3 with `keep=false`. Its heavy child 6 is kept temporarily; add color 1 for node 3. The answer is `1 + 3 = 4`. Then remove nodes 3 and 6 and reset the aggregate.
2. Process heavy child 2 with `keep=true`. The retained state has color 2 twice and color 3 once, so its answer is 2 and the state remains.
3. Re-add the Euler interval of light child 3: one color 1 and one color 3.
4. Add root color 1. Frequencies are now 2, 2, and 2, so all three colors dominate and the answer is `1 + 2 + 3 = 6`.

This is the key reuse: the root does not rebuild subtree 2.

---

## 5. Maintaining the statistic

For the “dominant colors” example, maintain:

- `cnt[c]`: current frequency of compressed color `c`;
- `maxFreq`: maximum frequency in the current sack;
- `sumMax`: sum of original color values whose frequency equals `maxFreq`.

When adding vertex `u` with color `c`:

```text
cnt[c]++
if cnt[c] > maxFreq:
    maxFreq = cnt[c]
    sumMax = originalColor[c]
else if cnt[c] == maxFreq:
    sumMax += originalColor[c]
```

The operation is `O(1)` with an array after coordinate compression.

Removing a **single arbitrary vertex** is harder: `maxFreq` and `sumMax` may need to decrease, and the algorithm above is not reversible. In sack, we only remove a whole subtree when the state is guaranteed to become empty. After decrementing every vertex in that subtree, we reset `maxFreq = 0` and `sumMax = 0`. No query is made during the clear.

For a statistic that supports arbitrary deletions, use a data structure that maintains the necessary information on both insertion and removal.

---

## 6. C++ implementation (stack-safe traversal)

This implementation uses iterative preprocessing and an explicit event stack for sack itself, avoiding recursion depth problems on a chain of `2 × 10⁵` nodes. It solves the dominant-colors problem (Codeforces 600E).

```cpp
#include <bits/stdc++.h>
using namespace std;

struct Event {
    int u;
    bool keep;
    bool exit;
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int n;
    cin >> n;

    vector<int> color(n);
    for (int &x : color) cin >> x;

    // Compress colors for an O(1) frequency-array update.
    vector<int> values = color;
    sort(values.begin(), values.end());
    values.erase(unique(values.begin(), values.end()), values.end());

    vector<int> id(n);
    for (int u = 0; u < n; ++u) {
        id[u] = lower_bound(values.begin(), values.end(), color[u])
                - values.begin();
    }

    vector<vector<int>> adj(n);
    for (int i = 0; i < n - 1; ++i) {
        int u, v;
        cin >> u >> v;
        --u; --v;
        adj[u].push_back(v);
        adj[v].push_back(u);
    }

    // Iterative DFS preorder. In a tree, preorder makes each subtree
    // a contiguous interval. parent[] also identifies the children.
    vector<int> parent(n, -1), order;
    order.reserve(n);
    stack<int> st;
    st.push(0);

    while (!st.empty()) {
        int u = st.top();
        st.pop();
        order.push_back(u);

        for (int v : adj[u]) {
            if (v == parent[u]) continue;
            parent[v] = u;
            st.push(v);
        }
    }

    // Subtree sizes, computed in reverse preorder.
    vector<int> sz(n, 1);
    for (int i = n - 1; i > 0; --i) {
        int u = order[i];
        sz[parent[u]] += sz[u];
    }

    // Euler interval [tin[u], tout[u]) and largest child.
    vector<int> tin(n), tout(n), heavy(n, -1);
    for (int i = 0; i < n; ++i) {
        int u = order[i];
        tin[u] = i;
        tout[u] = i + sz[u];

        int bestSize = 0;
        for (int v : adj[u]) {
            if (parent[v] == u && sz[v] > bestSize) {
                bestSize = sz[v];
                heavy[u] = v;
            }
        }
    }
    const vector<int> &euler = order;

    vector<int> cnt(values.size(), 0);
    int maxFreq = 0;
    long long sumMax = 0;
    vector<long long> ans(n);

    auto addNode = [&](int u) {
        int c = id[u];
        ++cnt[c];

        if (cnt[c] > maxFreq) {
            maxFreq = cnt[c];
            sumMax = color[u];
        } else if (cnt[c] == maxFreq) {
            sumMax += color[u];
        }
    };

    auto removeNode = [&](int u) {
        --cnt[id[u]];
        // maxFreq / sumMax are reset after a complete subtree clear.
    };

    // Entry events schedule light children first, then the heavy child.
    // Exit events combine the retained heavy state with light ranges.
    vector<Event> events;
    events.reserve(2 * n);
    events.push_back({0, true, false});

    while (!events.empty()) {
        Event e = events.back();
        events.pop_back();
        int u = e.u;

        if (!e.exit) {
            events.push_back({u, e.keep, true});

            if (heavy[u] != -1)
                events.push_back({heavy[u], true, false});

            // Push light children in reverse adjacency order so they
            // execute before the heavy-child event.
            for (int i = (int)adj[u].size() - 1; i >= 0; --i) {
                int v = adj[u][i];
                if (parent[v] == u && v != heavy[u])
                    events.push_back({v, false, false});
            }
        } else {
            // Heavy child's state is retained; light-child states were
            // cleared. Re-add each light subtree using its Euler range.
            for (int v : adj[u]) {
                if (parent[v] == u && v != heavy[u]) {
                    for (int t = tin[v]; t < tout[v]; ++t)
                        addNode(euler[t]);
                }
            }

            addNode(u);
            ans[u] = sumMax;

            if (!e.keep) {
                // This call's whole subtree must leave the global sack.
                for (int t = tin[u]; t < tout[u]; ++t)
                    removeNode(euler[t]);

                // The frequency array is now all zero. The aggregate
                // cannot be reversed cheaply, so reset it as a whole.
                maxFreq = 0;
                sumMax = 0;
            }
        }
    }

    for (int u = 0; u < n; ++u)
        cout << ans[u] << (u + 1 == n ? '\n' : ' ');

    return 0;
}
```

### Implementation details worth noticing

- The root is arbitrary for most subtree statistics; here the problem defines node 1 as root.
- Preorder must be a true DFS order. A subtree then occupies `[tin[u], tout[u])`.
- `heavy[u]` is chosen by **subtree vertex count**, not by number of distinct colors or the statistic’s value.
- Compression maps potentially large color labels to a compact frequency array, while `values[id[u]]` (or `color[u]` as above) retains the original label for the sum.
- Light child calls must clear their data. The heavy child must keep it.
- The root is called with `keep=true`, so its final state is left in the global structure; that is harmless.

---

## 7. Complexity proof

Preprocessing—parent/order, subtree sizes, Euler intervals, and heavy children—costs `O(n)` after the tree is read. Coordinate compression costs `O(n log n)`.

For sack, each vertex is:

- added once as its own node during a sack call;
- re-added when it lies inside a light subtree of an ancestor;
- removed when a `keep=false` call clears a subtree.

Every light edge cuts the child subtree to at most half of its parent's subtree. Along a root-to-vertex path, there are at most `O(log n)` light edges. Therefore, each vertex is re-added and cleared at most `O(log n)` times in the amortized accounting.

With `O(1)` frequency updates:

- **Time:** `O(n log n)` (plus `O(n log n)` color compression).
- **Space:** `O(n)` for adjacency, traversal arrays, events, and frequencies.

If the update structure is a balanced tree/map and each add/remove costs `O(log n)`, the update count still is `O(n log n)`, so total time becomes `O(n log² n)`.

---

## 8. When to choose sack—and when not to

| Approach | Good fit | Why it may be better |
|---|---|---|
| Ordinary tree DP | A fixed-size state combines from children | Simpler; often `O(n)` |
| Sack / heavy-child keep | Subtree statistic maintained by adding vertices; every subtree needs an answer | One global state; `O(n log n)` update count |
| Small-to-large maps | Each subtree needs a map/set that is merged and may be retained | Flexible merge; often `O(n log² n)` with ordered maps |
| Euler tour + Fenwick / segment tree | Subtree is a range and the query has a direct range formulation | Can avoid sack's rebuild pattern |
| Mo's algorithm on tree/subtree | Offline queries with a statistic that supports add/remove and ordering can reduce movement | Useful when queries are not just one answer per node |

Sack is powerful but specialized. If the query is “distinct colors in each subtree,” a classic Euler-tour + offline last-occurrence/Fenwick approach may be simpler. If each child contributes a small scalar, use tree DP instead of maintaining a global frequency structure.

---

## 9. Engineering scenario

Imagine a static organizational or product-category hierarchy. Each node has a label (incident type, product family, or risk category). For every manager/category, an offline report asks:

- Which label is most common in its descendants?
- How many descendants have a particular label?
- What is the sum of the labels tied for maximum frequency?

A naive report recomputes all descendants for every node and becomes quadratic for a chain-like hierarchy. Sack can compute the whole report in `O(n log n)` vertex updates when the statistic has a cheap update function.

Operational constraints still matter:

- If the hierarchy changes frequently, rebuilding all answers may be wasteful; consider dynamic-tree or incremental techniques.
- If the query is interactive and arrives online, sack's offline traversal order may not help.
- If the statistic needs expensive deletion, sack's clear-and-reset invariant may not apply.
- Large trees should use iterative traversal to avoid call-stack overflow.

---

## 10. Common pitfalls

1. **Calling every merge trick “DSU on tree.”** Sack and small-to-large container merging share an amortization idea, but their state and code differ.
2. **Choosing the heavy child incorrectly.** It must be the child with largest `subtree size`.
3. **Forgetting to clear a light child.** Its data contaminates the next sibling and breaks the exact-subtree invariant.
4. **Clearing the heavy child.** It destroys the main optimization; heavy must be processed with `keep=true`.
5. **Using a non-contiguous subtree order.** Re-adding or clearing via an Euler interval is only correct when DFS preorder keeps subtrees contiguous.
6. **Resetting aggregate values too early.** Clear frequency counts first; then reset aggregate fields. Do not query while a partial clear is happening.
7. **Assuming all statistics support deletion.** This example only clears an entire sack; arbitrary remove operations need a reversible data structure.
8. **Ignoring stack depth.** Recursive DFS can overflow on a chain. Use explicit stacks when constraints are large.
9. **Forgetting ties.** The “dominant color sum” includes every color at the maximum frequency, not only one.
10. **Using the wrong complexity.** `O(n log n)` assumes constant-time updates. A `map` can add another logarithmic factor.

---

## 11. Interview questions

1. **Why does keeping the largest child give `O(n log n)`?**  
   A light child's size is at most half of its parent's. Each rebuild moves a vertex into a subtree at least twice as large, so it can be rebuilt only logarithmically many times.

2. **What must be true of the maintained statistic?**  
   The answer must be obtainable from the state after adding all subtree vertices; the update should be efficient. The cleanup must either be reversible or be a whole-state reset after clearing.

3. **Why not keep every child's state?**  
   It would require multiple structures or copying large states. Sack reuses one global state and deliberately discards light states after answering them.

4. **How does sack differ from rerooting DP?**  
   Rerooting transfers a DP state across an edge to compute answers for different roots. Sack computes statistics of rooted subtrees by retaining and rebuilding frequency state.

5. **Can we use sack for arbitrary path queries?**  
   Not directly. It is tailored to subtree membership; path queries usually need HLD, LCA, centroid decomposition, or another structure.

6. **What changes if add is `O(log n)`?**  
   The `O(n log n)` update count becomes `O(n log² n)` total.

---

## 12. Exercise

Implement **CSES Distinct Colors** using sack:

- For each node, return the number of distinct colors in its subtree.
- Replace `maxFreq/sumMax` with `distinct`.
- On adding color `c`, increment `cnt[c]`; if it changes from 0 to 1, increment `distinct`.
- On clearing, decrement counts and decrement `distinct` when a count reaches 0.
- Compare against a brute-force DFS on randomly generated trees with `n ≤ 50` to validate correctness.

Then extend the implementation to answer offline queries of the form `(u, c)`: how many nodes of color `c` occur in `subtree(u)`? Attach each query to `u`, and answer it when the sack invariant holds.

---

## References

- [Arpa — “Tutorial: Sack (dsu on tree)” (Codeforces)](https://codeforces.com/blog/entry/44351) — the classic heavy-child keep/clear implementation and problem list.
- [Swiss Olympiad in Informatics — “Smaller to Larger”](https://soi.ch/wiki/smaller-to-larger/) — formal amortized analysis and merging containers.
- [Neel Mishra — “Small to Large Merging (DSU on Tree)”](https://neelmishra.github.io/blog/dsa/trees/dsu-on-tree/index.html) — worked examples and comparison of both variants.
- [CSES — Distinct Colors](https://cses.fi/problemset/task/1139) — practice problem for subtree distinct counts.
- [Codeforces 600E — Lomsat gelral](https://codeforces.com/problemset/problem/600/E) — classic dominant-colors application.
