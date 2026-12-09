# LeetCode 225 – Implement Stack using Queues

**Challenge:** #DrGViswanathan Challenge – Day 88/100

**Platform:** LeetCode

**Problem Number:** 225

**Difficulty:** Easy

**Language:** Java

## Problem Description
Implement a Last-In-First-Out (LIFO) stack using only two queues.

Support the following operations:
- `push(x)` – Insert an element.
- `pop()` – Remove and return the top element.
- `top()` – Return the top element.
- `empty()` – Check whether the stack is empty.

## Approach: Two Queues

1. Use two queues, `q1` and `q2`.
2. Insert the new element into `q2`.
3. Move all elements from `q1` into `q2`.
4. Swap `q1` and `q2`.
5. The front of `q1` always represents the stack's top element.

## Complexity Analysis

| Operation | Time Complexity |
|---|---|
| Push | O(n) |
| Pop | O(1) |
| Top | O(1) |
| Empty | O(1) |

**Space Complexity:** O(n)

## Key Learnings
- Difference between FIFO and LIFO.
- Implementing stack operations using queues.
- Queue swapping and element ordering.
- Understanding data structure operations and their complexities.

## Submission Status
Accepted – All 22 test cases passed.

**Day 88/100 – Keep Learning, Keep Coding!** 🚀
