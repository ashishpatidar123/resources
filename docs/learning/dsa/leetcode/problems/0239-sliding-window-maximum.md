# 239. Sliding Window Maximum

**Difficulty:** Hard  
**Source folder:** [View on GitHub](https://github.com/ashishpatidar123/Coding-Questions-Solutions/tree/main/my-solutions/Hard/0239-sliding-window-maximum)

## Problem

# Sliding Window Maximum

### Difficulty: Hard
### Topics: Array, Queue, Sliding Window, Heap (Priority Queue), Monotonic Queue, Range Minimum/Maximum Query

<p>You are given an array of integers&nbsp;<code>nums</code>, there is a sliding window of size <code>k</code> which is moving from the very left of the array to the very right. You can only see the <code>k</code> numbers in the window. Each time the sliding window moves right by one position.</p>

<p>Return <em>the max sliding window</em>.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>

<pre>
<strong>Input:</strong> nums = [1,3,-1,-3,5,3,6,7], k = 3
<strong>Output:</strong> [3,3,5,5,6,7]
<strong>Explanation:</strong> 
Window position                Max
---------------               -----
[1  3  -1] -3  5  3  6  7       <strong>3</strong>
 1 [3  -1  -3] 5  3  6  7       <strong>3</strong>
 1  3 [-1  -3  5] 3  6  7      <strong> 5</strong>
 1  3  -1 [-3  5  3] 6  7       <strong>5</strong>
 1  3  -1  -3 [5  3  6] 7       <strong>6</strong>
 1  3  -1  -3  5 [3  6  7]      <strong>7</strong>
</pre>

<p><strong class="example">Example 2:</strong></p>

<pre>
<strong>Input:</strong> nums = [1], k = 1
<strong>Output:</strong> [1]
</pre>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>1 &lt;= nums.length &lt;= 10<sup>5</sup></code></li>
	<li><code>-10<sup>4</sup> &lt;= nums[i] &lt;= 10<sup>4</sup></code></li>
	<li><code>1 &lt;= k &lt;= nums.length</code></li>
</ul>

## My C++ Submissions

### `solution_2216745158.cpp`

[View source on GitHub](https://github.com/ashishpatidar123/Coding-Questions-Solutions/tree/main/my-solutions/Hard/0239-sliding-window-maximum/solution_2216745158.cpp)

```cpp
class Solution {
public:
    vector<int> maxSlidingWindow(vector<int>& nums, int k) {
        int n = nums.size();
        deque<int>q;
        vector<int>ans;

        for(int i=0; i<n; i++){
            while(!q.empty() && q.front() <= i - k){
                q.pop_front();
            }

            while(!q.empty() && nums[q.back()] <= nums[i]){
                q.pop_back();
            }
            q.push_back(i);

            if(i >= k-1){
                ans.push_back(nums[q.front()]);
            }
        }

        return ans;
        
    }
};
```

### `solution_2216866635.cpp`

[View source on GitHub](https://github.com/ashishpatidar123/Coding-Questions-Solutions/tree/main/my-solutions/Hard/0239-sliding-window-maximum/solution_2216866635.cpp)

```cpp
class Solution {
public:
    vector<int> maxSlidingWindow(vector<int>& nums, int k) {
        int n = nums.size();
        deque<int>q; // front will store the indices outside the window
        vector<int>ans;

        for(int i=0; i<n; i++){
            // removing all the indexes outside the window
            if(!q.empty() && q.front() <= i - k){
                q.pop_front();
            }
            // removing all the indexes which are smaller than the current number from the back because this cannot be a maximum after addition of the current number
            while(!q.empty() && nums[q.back()] <= nums[i]){
                q.pop_back();
            }
            q.push_back(i);
            // start pushing the results once we get the window of size k
            if(i >= k-1){
                ans.push_back(nums[q.front()]);
            }
        }

        return ans;
        
    }
};
```

### `solution_2216868494.cpp`

[View source on GitHub](https://github.com/ashishpatidar123/Coding-Questions-Solutions/tree/main/my-solutions/Hard/0239-sliding-window-maximum/solution_2216868494.cpp)

```cpp
class Solution {
public:
    vector<int> maxSlidingWindow(vector<int>& nums, int k) {
        int n = nums.size();
        deque<int>q; // stores indices, kept in decreasing order of their value
        vector<int>ans;

        for(int i=0; i<n; i++){
            // removing all the indexes outside the window from the front
            if(!q.empty() && q.front() <= i - k){
                q.pop_front();
            }
            // removing all the indexes which are smaller than the current number from the back because nums[i] appears larger and appear later, so those smaller elements can never be the maximum for this window or any future window
            while(!q.empty() && nums[q.back()] <= nums[i]){
                q.pop_back();
            }
            q.push_back(i);
            // start pushing the results once we get the window of size k and since we have maintained the deque in decreasing order, the front will always hold the maximum
            if(i >= k-1){
                ans.push_back(nums[q.front()]);
            }
        }

        return ans;
        
    }
};
```

---

[← Back to Hard Problems](../hard.md) · [All LeetCode Problems](../index.md)
