# 1352. Maximum Profit In Job Scheduling

**Difficulty:** Hard  
**Source folder:** [View on GitHub](https://github.com/ashishpatidar123/Coding-Questions-Solutions/tree/main/my-solutions/Hard/1352-maximum-profit-in-job-scheduling)

## Problem

# Maximum Profit in Job Scheduling

### Difficulty: Hard
### Topics: Array, Binary Search, Dynamic Programming, Sorting

<p>We have <code>n</code> jobs, where every job is scheduled to be done from <code>startTime[i]</code> to <code>endTime[i]</code>, obtaining a profit of <code>profit[i]</code>.</p>

<p>You&#39;re given the <code>startTime</code>, <code>endTime</code> and <code>profit</code> arrays, return the maximum profit you can take such that there are no two jobs in the subset with overlapping time range.</p>

<p>If you choose a job that ends at time <code>X</code> you will be able to start another job that starts at time <code>X</code>.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>

<p><strong><img alt="" src="https://assets.leetcode.com/uploads/2019/10/10/sample1_1584.png" style="width: 380px; height: 154px;" /></strong></p>

<pre>
<strong>Input:</strong> startTime = [1,2,3,3], endTime = [3,4,5,6], profit = [50,10,40,70]
<strong>Output:</strong> 120
<strong>Explanation:</strong> The subset chosen is the first and fourth job. 
Time range [1-3]+[3-6] , we get profit of 120 = 50 + 70.
</pre>

<p><strong class="example">Example 2:</strong></p>

<p><strong><img alt="" src="https://assets.leetcode.com/uploads/2019/10/10/sample22_1584.png" style="width: 600px; height: 112px;" /> </strong></p>

<pre>
<strong>Input:</strong> startTime = [1,2,3,4,6], endTime = [3,5,10,6,9], profit = [20,20,100,70,60]
<strong>Output:</strong> 150
<strong>Explanation:</strong> The subset chosen is the first, fourth and fifth job. 
Profit obtained 150 = 20 + 70 + 60.
</pre>

<p><strong class="example">Example 3:</strong></p>

<p><strong><img alt="" src="https://assets.leetcode.com/uploads/2019/10/10/sample3_1584.png" style="width: 400px; height: 112px;" /></strong></p>

<pre>
<strong>Input:</strong> startTime = [1,1,1], endTime = [2,3,4], profit = [5,6,4]
<strong>Output:</strong> 6
</pre>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= startTime.length == endTime.length == profit.length &lt;= 5 * 10<sup>4</sup></code></li>
	<li><code>1 &lt;= startTime[i] &lt; endTime[i] &lt;= 10<sup>9</sup></code></li>
	<li><code>1 &lt;= profit[i] &lt;= 10<sup>4</sup></code></li>
</ul>

## My C++ Submissions

### `solution_2216720862.cpp`

[View source on GitHub](https://github.com/ashishpatidar123/Coding-Questions-Solutions/tree/main/my-solutions/Hard/1352-maximum-profit-in-job-scheduling/solution_2216720862.cpp)

```cpp
class Solution {
    struct job{
        int s;int e; int p;
    };
public:
    int jobScheduling(vector<int>& startTime, vector<int>& endTime, vector<int>& profit) {

      int n = startTime.size();
      vector<job>jobs;
      jobs.reserve(n);
      // storing so that we can sort using end time 
      for(int i=0; i<n; i++){
        jobs.push_back({startTime[i], endTime[i], profit[i]});
      }  
      sort(jobs.begin(), jobs.end(), [](const job& a, const job& b){
        return a.e < b.e;
      });

      vector<int>temp;
      temp.reserve(n);

      for(const job& j : jobs){
        temp.push_back(j.e);
      }

      vector<long long int>dp(n+1,0);
      for(int i=0; i<n; i++){
        int k = upper_bound(temp.begin(), temp.begin()+i, jobs[i].s) - temp.begin();

        long long int skip = dp[i];
        long long int take = dp[k] + jobs[i].p;

        dp[i+1] = max(take, skip);
      }

      return dp[n];
    }
};
```

### `solution_2216721769.cpp`

[View source on GitHub](https://github.com/ashishpatidar123/Coding-Questions-Solutions/tree/main/my-solutions/Hard/1352-maximum-profit-in-job-scheduling/solution_2216721769.cpp)

```cpp
class Solution {
    struct job{
        int s;int e; int p;
    };
public:
    int jobScheduling(vector<int>& startTime, vector<int>& endTime, vector<int>& profit) {

      int n = startTime.size();
      vector<job>jobs;
      jobs.reserve(n);
      // storing so that we can sort using end time 
      for(int i=0; i<n; i++){
        jobs.push_back({startTime[i], endTime[i], profit[i]});
      }  
      sort(jobs.begin(), jobs.end(), [](const job& a, const job& b){
        return a.e < b.e;
      });

      vector<int>temp;
      temp.reserve(n);
        // storing end time to do binary search to find the job's index which ends before the current start time
      for(const job& j : jobs){
        temp.push_back(j.e);
      }

      vector<long long int>dp(n+1,0);
      for(int i=0; i<n; i++){
        int k = upper_bound(temp.begin(), temp.begin()+i, jobs[i].s) - temp.begin();

        long long int skip = dp[i];
        long long int take = dp[k] + jobs[i].p;

        dp[i+1] = max(take, skip);
      }

      return dp[n];
    }
};
```

---

[← Back to Hard Problems](../hard.md) · [All LeetCode Problems](../index.md)
