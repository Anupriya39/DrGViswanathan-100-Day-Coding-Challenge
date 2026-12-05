# Day 84 – Minimum Remove to Make Valid Parentheses

**LeetCode Problem:** [1249. Minimum Remove to Make Valid Parentheses](https://leetcode.com/problems/minimum-remove-to-make-valid-parentheses/)

**Difficulty:** Medium  
**Language:** Java  
**Topic:** String, StringBuilder, Two-Pass Approach

## Problem Description

Given a string containing opening parentheses `(`, closing parentheses `)`, and lowercase English letters, remove the minimum number of parentheses to make the resulting string valid.

## Approach – Two-Pass Traversal

1. Initialize a `StringBuilder` and an opening-parentheses counter.
2. Traverse the string from left to right.
3. Skip any closing parenthesis when there is no matching opening parenthesis.
4. Append valid characters and update the counter.
5. Traverse the resulting string from right to left.
6. Remove unmatched opening parentheses.
7. Return the final valid string.

## Complexity Analysis

- **Time Complexity:** O(n) – Two traversals of the string.
- **Space Complexity:** O(n) – StringBuilder stores the resulting characters.

## What I Learned

- Handling unmatched parentheses.
- Using counters for bracket validation.
- Applying two-pass string traversal.
- Efficient string manipulation using StringBuilder.

## Submission Status

**Accepted – 62/62 Test Cases Passed** ✅

## Challenge Progress

**#DrGViswanathan Challenge – Day 84/100**

Consistency over perfection! 🚀
