
# Day 92 - DrGViswanathan 100 Days Coding Challenge

Solved LeetCode Problem using Java.

## Minimum Depth of Binary Tree - LeetCode #111

**Difficulty:** Easy

### Problem
Given the root of a binary tree, find its minimum depth.

The minimum depth is the number of nodes along the shortest path from the root node to the nearest leaf node.

### Approach: Recursion

- Return 0 if the root is null.
- If the left child is null, recursively calculate the right subtree depth.
- If the right child is null, recursively calculate the left subtree depth.
- If both children exist, take the minimum depth of both subtrees.
- Add 1 for the current node.

### Complexity Analysis

**Time Complexity:** O(n)

Each node is visited at most once.

**Space Complexity:** O(h)

Recursion stack depends on the height of the tree.

### Concepts Learned
- Binary Tree Traversal
- Recursion
- Minimum Depth
- Base Cases and Edge Cases
- Java Math.min()

### Language
Java

### Challenge Progress
Day 92 / 100 Completed!

Consistency over perfection. Keep learning and keep coding!
