# 803. Cheapest Flights Within K Stops

**Difficulty:** Medium  
**Source folder:** [View on GitHub](https://github.com/ashishpatidar123/Coding-Questions-Solutions/tree/main/my-solutions/Medium/0803-cheapest-flights-within-k-stops)

## Problem

# Cheapest Flights Within K Stops

### Difficulty: Medium
### Topics: Dynamic Programming, Depth-First Search, Breadth-First Search, Graph Theory, Heap (Priority Queue), Shortest Path

<p>There are <code>n</code> cities connected by some number of flights. You are given an array <code>flights</code> where <code>flights[i] = [from<sub>i</sub>, to<sub>i</sub>, price<sub>i</sub>]</code> indicates that there is a flight from city <code>from<sub>i</sub></code> to city <code>to<sub>i</sub></code> with cost <code>price<sub>i</sub></code>.</p>

<p>You are also given three integers <code>src</code>, <code>dst</code>, and <code>k</code>, return <em><strong>the cheapest price</strong> from </em><code>src</code><em> to </em><code>dst</code><em> with at most </em><code>k</code><em> stops. </em>If there is no such route, return<em> </em><code>-1</code>.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>
<img alt="" src="https://assets.leetcode.com/uploads/2022/03/18/cheapest-flights-within-k-stops-3drawio.png" style="width: 332px; height: 392px;" />
<pre>
<strong>Input:</strong> n = 4, flights = [[0,1,100],[1,2,100],[2,0,100],[1,3,600],[2,3,200]], src = 0, dst = 3, k = 1
<strong>Output:</strong> 700
<strong>Explanation:</strong>
The graph is shown above.
The optimal path with at most 1 stop from city 0 to 3 is marked in red and has cost 100 + 600 = 700.
Note that the path through cities [0,1,2,3] is cheaper but is invalid because it uses 2 stops.
</pre>

<p><strong class="example">Example 2:</strong></p>
<img alt="" src="https://assets.leetcode.com/uploads/2022/03/18/cheapest-flights-within-k-stops-1drawio.png" style="width: 332px; height: 242px;" />
<pre>
<strong>Input:</strong> n = 3, flights = [[0,1,100],[1,2,100],[0,2,500]], src = 0, dst = 2, k = 1
<strong>Output:</strong> 200
<strong>Explanation:</strong>
The graph is shown above.
The optimal path with at most 1 stop from city 0 to 2 is marked in red and has cost 100 + 100 = 200.
</pre>

<p><strong class="example">Example 3:</strong></p>
<img alt="" src="https://assets.leetcode.com/uploads/2022/03/18/cheapest-flights-within-k-stops-2drawio.png" style="width: 332px; height: 242px;" />
<pre>
<strong>Input:</strong> n = 3, flights = [[0,1,100],[1,2,100],[0,2,500]], src = 0, dst = 2, k = 0
<strong>Output:</strong> 500
<strong>Explanation:</strong>
The graph is shown above.
The optimal path with no stops from city 0 to 2 is marked in red and has cost 500.
</pre>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>2 &lt;= n &lt;= 100</code></li>
	<li><code>0 &lt;= flights.length &lt;= (n * (n - 1) / 2)</code></li>
	<li><code>flights[i].length == 3</code></li>
	<li><code>0 &lt;= from<sub>i</sub>, to<sub>i</sub> &lt; n</code></li>
	<li><code>from<sub>i</sub> != to<sub>i</sub></code></li>
	<li><code>1 &lt;= price<sub>i</sub> &lt;= 10<sup>4</sup></code></li>
	<li>There will not be any multiple flights between two cities.</li>
	<li><code>0 &lt;= src, dst, k &lt; n</code></li>
	<li><code>src != dst</code></li>
</ul>

## My C++ Submissions

### `solution_2220589657.cpp`

[View source on GitHub](https://github.com/ashishpatidar123/Coding-Questions-Solutions/tree/main/my-solutions/Medium/0803-cheapest-flights-within-k-stops/solution_2220589657.cpp)

```cpp
class Solution {
public:
    struct State{
        long long int cost;
        int city;
        int count;

        State(long long int c, int u, int f):
            cost(c), city(u), count(f) {}
    };
    struct Compare{
        bool operator()(const State& a, const State& b) const {
            return a.cost > b.cost;
        }
    };

    int findCheapestPrice(int n, vector<vector<int>>& flights, int src, int dst, int k) {

        vector<vector<pair<int,int>>>graph(n);

        for(int i=0; i<flights.size(); i++){
            int u = flights[i][0];
            int v = flights[i][1];
            int p = flights[i][2];

            graph[u].push_back({v,p});
        }

        int limit = k+1;
        vector<vector<long long int>>costs(n, vector<long long int>(limit+1, INT_MAX));

        priority_queue<State, vector<State>, Compare>pq;

        pq.emplace(0, src, 0);

        costs[src][0] = 0;

        while(!pq.empty()){
            auto [cost, city, count] = pq.top();
            pq.pop();

            if(cost != costs[city][count]){
                continue;
            }

            if(city == dst){
                return cost;
            }

            if(count == limit){
                continue;
            }

            for(const auto& [v,p] : graph[city]){
                int used = count+1;
                long long int price = cost + p;

                if(price < costs[v][used]){
                    costs[v][used] = price;
                    pq.emplace(price, v, used);
                }
            }
        }

        return -1;

        
    }
};
```

### `solution_2220597899.cpp`

[View source on GitHub](https://github.com/ashishpatidar123/Coding-Questions-Solutions/tree/main/my-solutions/Medium/0803-cheapest-flights-within-k-stops/solution_2220597899.cpp)

```cpp
class Solution {
public:
    // to store the complete state, like for each city we can reach it at with any number of flights and with any cost
    struct State{
        long long int cost;
        int city;
        int count;

        State(long long int c, int u, int f):
            cost(c), city(u), count(f) {}
    };
    // comparator for queue, we need min heap
    struct Compare{
        bool operator()(const State& a, const State& b) const {
            return a.cost > b.cost;
        }
    };

    int findCheapestPrice(int n, vector<vector<int>>& flights, int src, int dst, int k) {

        vector<vector<pair<int,int>>>graph(n);

        for(int i=0; i<flights.size(); i++){
            int u = flights[i][0];
            int v = flights[i][1];
            int p = flights[i][2];

            graph[u].push_back({v,p});
        }

        int limit = k+1; // the number of flights that can be used
        vector<vector<long long int>>costs(n, vector<long long int>(limit+1, INT_MAX));

        priority_queue<State, vector<State>, Compare>pq;
        // start from src with 0 cost and 0 flights used
        pq.emplace(0, src, 0);
        // cost to reach src is 0
        costs[src][0] = 0;

        while(!pq.empty()){
            auto [cost, city, count] = pq.top();
            pq.pop();

            // not considering the old cost, because we already have the best cost state
            if(cost != costs[city][count]){
                continue;
            }
            // return the cost if we have reached the dst
            if(city == dst){
                return cost;
            }
            // if we've used the required number of flights then this state will not be valid
            if(count == limit){
                continue;
            }

            for(const auto& [v,p] : graph[city]){
                // check nbrs, update their price
                int used = count+1;
                long long int price = cost + p;
                // if the price is better than use it and push to queue
                if(price < costs[v][used]){
                    costs[v][used] = price;
                    pq.emplace(price, v, used);
                }
            }
        }

        return -1;

        
    }
};
```

---

[← Back to Medium Problems](../medium.md) · [All LeetCode Problems](../index.md)
