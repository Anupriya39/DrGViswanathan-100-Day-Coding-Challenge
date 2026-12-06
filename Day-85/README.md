# Day 85 – LeetCode DSA Challenge

**Challenge:** #DrGViswanathan Challenge  
**Language:** Java  
**Day:** 85/100

Today, I solved two LeetCode problems focusing on array optimization and stack-based problem solving.

## Problem 1: Majority Element

- **LeetCode:** [169. Majority Element](https://leetcode.com/problems/majority-element/)
- **Difficulty:** Easy
- **Topic:** Array, Boyer-Moore Voting Algorithm

### Approach
1. Initialize a candidate and count.
2. Traverse the array.
3. If the count becomes zero, select the current element as the candidate.
4. Increase the count if the current element matches the candidate; otherwise, decrease it.
5. Return the candidate.

### Complexity
- Time: O(n)
- Space: O(1)

### Submission
Accepted – 59/59 test cases passed.

---

## Problem 2: Longest Valid Parentheses

- **LeetCode:** [32. Longest Valid Parentheses](https://leetcode.com/problems/longest-valid-parentheses/)
- **Difficulty:** Hard
- **Topic:** String, Stack

### Approach
1. Use a stack to store indices.
2. Initialize the stack with -1 as the base index.
3. Push the index of every opening parenthesis.
4. For a closing parenthesis, pop the stack.
5. If the stack becomes empty, push the current index as the new base.
6. Otherwise, calculate and update the maximum valid substring length.

### Complexity
- Time: O(n)
- Space: O(n)

### Submission
Accepted – 237/237 test cases passed.

---

## Key Learnings

- Boyer-Moore Voting Algorithm.
- Efficient array traversal.
- Stack operations and index tracking.
- Finding valid substrings.
- Optimizing time and space complexity.

## Challenge Progress

**Day 85/100 – Completed** ✅

Consistency over perfection. Keep learning and keep coding! 🚀
