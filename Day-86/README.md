# Day 86 – Search Insert Position

**Challenge:** #DrGViswanathan Challenge  
**Day:** 86/100  
**Language:** Java

## Problem Details

- **LeetCode:** [35. Search Insert Position](https://leetcode.com/problems/search-insert-position/)
- **Difficulty:** Easy
- **Topics:** Array, Binary Search

## Approach – Binary Search

1. Initialize `left = 0` and `right = nums.length - 1`.
2. Calculate the middle index.
3. If the middle element equals the target, return its index.
4. If the middle element is smaller, search the right half.
5. Otherwise, search the left half.
6. If the target is not found, return `left` as its insertion position.

## Complexity Analysis

- **Time Complexity:** O(log n)
- **Space Complexity:** O(1)

## Key Learnings

- Understanding Binary Search.
- Efficient searching in sorted arrays.
- Maintaining left and right pointers.
- Finding insertion positions without additional space.

## Submission Status

**Accepted – 68/68 test cases passed** ✅

## Challenge Progress

**Day 86/100 – Completed!**  
