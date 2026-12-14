# Day 93 – 100 Days of Code Challenge

**[#DrGviswanathan Challenge]**

This repository contains my Java solutions for Day 93 of my 100 Days of Code Challenge.

## Problems Solved

### 1. Number of Subarrays With LCM Equal to K

- **LeetCode:** [2470](https://leetcode.com/problems/number-of-subarrays-with-lcm-equal-to-k/)
- **Difficulty:** Medium
- **Topic:** Arrays, Mathematics, GCD, LCM

**Approach:**
- Generate contiguous subarrays using nested loops.
- Calculate LCM incrementally using GCD.
- Stop early when the LCM exceeds K or cannot divide K.

**Complexity:**
- Time: O(n² log M)
- Space: O(1)

### 2. Sum of Left Leaves

- **LeetCode:** [404](https://leetcode.com/problems/sum-of-left-leaves/)
- **Difficulty:** Easy
- **Topic:** Binary Trees, Recursion, DFS

**Approach:**
- Traverse the binary tree recursively.
- Identify whether the left child is a leaf.
- Add the value of left leaves to the total sum.
- Recursively process both subtrees.

**Complexity:**
- Time: O(n)
- Space: O(h), where h is the tree height.

## Key Learnings

- Applying GCD and LCM in array problems.
- Optimizing subarray traversal with early termination.
- Understanding recursive tree traversal.
- Identifying and processing leaf nodes.
- Strengthening Java problem-solving skills.

**Language:** Java

**Challenge Progress:** Day 93 / 100

Consistency over perfection! 🚀
