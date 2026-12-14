# 2527. Count Subarrays With Fixed Bounds

**Difficulty:** Hard  
**Source folder:** [View on GitHub](https://github.com/ashishpatidar123/Coding-Questions-Solutions/tree/main/my-solutions/Hard/2527-count-subarrays-with-fixed-bounds)

## Problem

# Count Subarrays With Fixed Bounds

### Difficulty: Hard
### Topics: Array, Queue, Sliding Window, Monotonic Queue

<p>You are given an integer array <code>nums</code> and two integers <code>minK</code> and <code>maxK</code>.</p>

<p>A <strong>fixed-bound subarray</strong> of <code>nums</code> is a subarray that satisfies the following conditions:</p>

<ul>
	<li>The <strong>minimum</strong> value in the subarray is equal to <code>minK</code>.</li>
	<li>The <strong>maximum</strong> value in the subarray is equal to <code>maxK</code>.</li>
</ul>

<p>Return <em>the <strong>number</strong> of fixed-bound subarrays</em>.</p>

<p>A <strong>subarray</strong> is a <strong>contiguous</strong> part of an array.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>

<pre>
<strong>Input:</strong> nums = [1,3,5,2,7,5], minK = 1, maxK = 5
<strong>Output:</strong> 2
<strong>Explanation:</strong> The fixed-bound subarrays are [1,3,5] and [1,3,5,2].
</pre>

<p><strong class="example">Example 2:</strong></p>

<pre>
<strong>Input:</strong> nums = [1,1,1,1], minK = 1, maxK = 1
<strong>Output:</strong> 10
<strong>Explanation:</strong> Every subarray of nums is a fixed-bound subarray. There are 10 possible subarrays.
</pre>

<p>&nbsp;</p>
<p><strong>Constraints:</strong></p>

<ul>
	<li><code>2 &lt;= nums.length &lt;= 10<sup>5</sup></code></li>
	<li><code>1 &lt;= nums[i], minK, maxK &lt;= 10<sup>6</sup></code></li>
</ul>

## My C++ Submissions

### `solution_2216903060.cpp`

[View source on GitHub](https://github.com/ashishpatidar123/Coding-Questions-Solutions/tree/main/my-solutions/Hard/2527-count-subarrays-with-fixed-bounds/solution_2216903060.cpp)

```cpp
class Solution {
public:
    long long countSubarrays(vector<int>& nums, int minK, int maxK) {

        int n = nums.size();
        int invalid = -1;
        int lastMin = -1;
        int lastMax = -1;
        long long int count = 0;
        for(int i=0; i<n; i++){
            if(nums[i] < minK || nums[i] > maxK){
                invalid = i;
            }
            if(nums[i] == minK) lastMin = i;
            if(nums[i] == maxK) lastMax = i;

            if(lastMin != -1 && lastMax != -1){
                count += max(0, min(lastMin, lastMax) - invalid);
            }
        }

        return count;
        
    }
};
```

### `solution_2216904437.cpp`

[View source on GitHub](https://github.com/ashishpatidar123/Coding-Questions-Solutions/tree/main/my-solutions/Hard/2527-count-subarrays-with-fixed-bounds/solution_2216904437.cpp)

```cpp
class Solution {
public:
    long long countSubarrays(vector<int>& nums, int minK, int maxK) {

        int n = nums.size();
        int invalid = -1;
        int lastMin = -1;
        int lastMax = -1;
        long long int count = 0;
        for(int i=0; i<n; i++){
            // anything which is not fitting out required critiera will contribute to invalid subarrays so we need to start fresh
            if(nums[i] < minK || nums[i] > maxK){
                invalid = i;
            }
            // update the indexes where we found our minK and maxK
            if(nums[i] == minK) lastMin = i;
            if(nums[i] == maxK) lastMax = i;
            // once we get both our numbers in the subarray calculate the number of subarrays
            if(lastMin != -1 && lastMax != -1){
                count += max(0, min(lastMin, lastMax) - invalid);
            }
        }

        return count;
        
    }
};
```

---

[← Back to Hard Problems](../hard.md) · [All LeetCode Problems](../index.md)
