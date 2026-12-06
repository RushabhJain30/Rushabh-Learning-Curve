<img width="320" height="331" alt="image" src="https://github.com/user-attachments/assets/c9d2efca-3c5d-4d2e-b016-471a32d99979" />


# LeetCode 3561 — Resulting String After Adjacent Removals

**Difficulty:** Medium  
**Topics:** Stack, String, Simulation  
**Language:** Java

## 1. Problem Understanding

We are given a string containing lowercase English letters.

We need to repeatedly remove two adjacent characters if they are consecutive in the alphabet.

For example:
- `a` and `b` are consecutive.
- `b` and `a` are also consecutive.
- `y` and `z` are consecutive.
- `a` and `z` are also consecutive because the alphabet is circular.

We continue removing valid adjacent pairs until no more removals are possible.

## 2. Approach — Stack

I used a stack to solve this problem efficiently.

The main idea is to process the string from left to right and compare every character with the top of the stack.

### Steps

1. Create a stack to store characters that are not removed.
2. Iterate through every character in the input string.
3. If the stack is empty, push the current character.
4. Otherwise, compare the current character with the top of the stack.
5. Calculate their absolute ASCII difference.
6. If the difference is `1` or `25`, remove the top character and skip the current character.
7. Otherwise, push the current character.
8. After processing the entire string, the remaining stack contains the answer.

**Why check for 25?**

The ASCII difference between `a` and `z` is 25. Since the alphabet is circular, these characters must also be removed.

## 3. Java Solution (Optimized)

```java
class Solution {
    public String resultingString(String s) {

        int n = s.length();
        char[] stack = new char[n];
        int top = -1;

        for (int i = 0; i < n; i++) {

            char c = s.charAt(i);

            if (top >= 0) {
                int diff = Math.abs(c - stack[top]);

                if (diff == 1 || diff == 25) {
                    top--;
                    continue;
                }
            }

            stack[++top] = c;
        }

        return new String(stack, 0, top + 1);
    }
}
```

## 4. Dry Run

**Input:** `s = "adcb"`

| Character | Stack | Operation |
|---|---|---|
| a | [a] | Push a |
| d | [a, d] | Difference is 3, push d |
| c | [a] | Difference is 1, remove d and c |
| b | [] | Difference is 1, remove a and b |

**Output:** `""` (empty string)

An important observation is that after removing a pair, we compare the next character with the new stack top. This allows cascading removals automatically.

## 5. Complexity Analysis

Let `n` be the length of the input string.

- **Time Complexity:** O(n) — We traverse the string once, and each character is pushed or removed at most once.
- **Auxiliary Space Complexity:** O(n) — We use a character array as a stack.

This is optimal in time complexity because every input character must be examined.

## 6. What I Learned

- How to use a stack to remove adjacent elements.
- How stack operations can handle cascading removals.
- How to handle circular alphabet conditions.
- How an array with a `top` pointer can implement a stack efficiently.
- How to optimize Java's `Stack<Character>` using a primitive `char[]`.

## Key Takeaway

Whenever a problem involves removing adjacent elements and checking whether the newly formed neighbors can also be removed, think about using a stack.

**Pattern:** String + Stack + Adjacent Pair Cancellation.
