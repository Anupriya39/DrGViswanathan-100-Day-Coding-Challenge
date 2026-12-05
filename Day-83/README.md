Day 83 -- Dr. G. Viswanathan 100 Days Coding Challenge
Two LeetCode problems solved in Java as part of the
#DrGViswanathanChallenge.
1. 678. Valid Parenthesis String
- Difficulty: Medium
- Approach: Greedy
- Idea: Track the minimum and maximum possible number of unmatched
  opening parentheses. For (, increment both bounds; for ),
  decrement both; for *, decrement the minimum and increment the
  maximum. If the maximum becomes negative, return false. Keep the
  minimum at least zero after each character. At the end, the minimum
  must be zero.
- Time Complexity: O(n)
- Space Complexity: O(1)
Java
class Solution {
    public boolean checkValidString(String s) {
        int minOpen = 0;
        int maxOpen = 0;

        for (char ch : s.toCharArray()) {
            if (ch == '(') {
                minOpen++;
                maxOpen++;
            } else if (ch == ')') {
                minOpen--;
                maxOpen--;
            } else {
                minOpen--;
                maxOpen++;
            }

            if (maxOpen < 0) return false;
            minOpen = Math.max(0, minOpen);
        }

        return minOpen == 0;
    }
}
2. 119. Pascal's Triangle II
- Difficulty: Easy
- Approach: ArrayList with in-place updates
- Idea: Start with [1]. For each new row, append 1 and update
  the middle elements from right to left using the sum of adjacent
  values. Updating backwards preserves the previous row's values until
  they are used.
- Time Complexity: O(rowIndex²)
- Space Complexity: O(rowIndex) for the returned row.
Java
import java.util.*;

class Solution {
    public List<Integer> getRow(int rowIndex) {
        List<Integer> row = new ArrayList<>();
        row.add(1);

        for (int i = 1; i <= rowIndex; i++) {
            row.add(1);
            for (int j = i - 1; j > 0; j--) {
                row.set(j, row.get(j) + row.get(j - 1));
            }
        }

        return row;
    }
}
Key Learnings
- Greedy range tracking can handle multiple possible interpretations
  of *.
- Updating an ArrayList from right to left avoids overwriting values
  needed for the next calculation.
- Choosing the right approach helps keep solutions efficient.
Challenge Progress
Day 83 / 100 -- Keep learning, solving, and improving.

#DrGViswanathanChallenge #100DaysOfCode #LeetCode #Java #DSA
