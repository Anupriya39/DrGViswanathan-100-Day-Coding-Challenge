
# LeetCode 215 - Kth Largest Element in an Array

**Day 94/100 – Dr. G. Viswanathan Challenge**

## Problem
Given an integer array `nums` and an integer `k`, return the kth largest element in the array.

## Approach: Priority Queue (Min Heap)

1. Create a Priority Queue (Min Heap).
2. Iterate through the array and insert each element.
3. If the heap size exceeds `k`, remove the smallest element.
4. Return the heap's top element using `peek()`.

## Java Solution

- **Time Complexity:** O(n log k)
- **Space Complexity:** O(k)

## Concepts Learned
- Priority Queue
- Min Heap
- Heap insertion and deletion
- Efficient kth element selection

## Platform
[LeetCode – Problem 215](https://leetcode.com/problems/kth-largest-element-in-an-array/)

**Status:** Accepted ✅

Consistency over perfection. One problem at a time!
