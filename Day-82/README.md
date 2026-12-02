# Day 82 – Find Greatest Common Divisor of Array

**LeetCode Problem:** [1979. Find Greatest Common Divisor of Array](https://leetcode.com/problems/find-greatest-common-divisor-of-array/)

**Difficulty:** Easy  
**Language:** Java  
**Topic:** Arrays, Mathematics, GCD, Euclidean Algorithm

## Problem Description
Given an integer array `nums`, find the greatest common divisor (GCD) of the smallest and largest numbers in the array.

## Approach
1. Traverse the array to find the minimum and maximum elements.
2. Apply the Euclidean Algorithm to calculate their GCD.
3. Use the modulo operation repeatedly until the remainder becomes zero.
4. Return the GCD.

## Example

**Input:**
```text
nums = [2,5,6,9,10]

**Output:**
```text
2
```

**Explanation:**
- Minimum element = 2
- Maximum element = 10
- GCD(2, 10) = 2

## Complexity Analysis

- **Time Complexity:** O(n + log(max)), where n is the array length.
- **Space Complexity:** O(1).

## Key Learnings
- Understanding the GCD concept.
- Applying the Euclidean Algorithm.
- Using modulo operations for efficient calculations.
- Strengthening mathematical problem-solving skills.

**Status:** Accepted ✅  
**Challenge:** #DrGViswanathan Challenge – Day 82/100
