# Day 96 – Maximum Depth of Binary Tree

**LeetCode Problem:** [104. Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/)

**Difficulty:** Easy

**Language:** Java

### Approach: Recursion (DFS)

1. Check if the current node is null. If yes, return 0.
2. Recursively calculate the maximum depth of the left subtree.
3. Recursively calculate the maximum depth of the right subtree.
4. Return `1 + Math.max(leftDepth, rightDepth)`.

### Complexity Analysis

- **Time Complexity:** O(n) – Each node is visited once.
- **Space Complexity:** O(h) – Recursion stack, where h is the height of the tree.

### Key Learning

Learned how recursion and DFS can be used to calculate the height of a binary tree by comparing the depths of its left and right subtrees.

**Challenge Progress:** Day 96/100 🚀
