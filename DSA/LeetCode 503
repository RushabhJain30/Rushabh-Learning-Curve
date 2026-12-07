https://chatgpt.com/s/m_6b16a47b99848191b65eaa492c51cfaa


# LeetCode 503 — Next Greater Element II

**Difficulty:** Medium  
**Topics:** Array, Stack, Monotonic Stack, Circular Array  
**Language:** Java

## Problem Understanding

We are given an integer array that behaves like a circular array.

For every element, we need to find the next greater element while moving towards the right.

If no greater element exists, we return `-1`.

Since the array is circular, after reaching the last element, we continue searching from the beginning.

## Approach: Monotonic Decreasing Stack

The main idea is to use a stack to store the indices of elements whose next greater element has not been found yet.

Instead of creating another circular array, we simulate circular traversal by iterating through the array twice.

### Steps

1. Create an answer array and initialize every position with `-1`.
2. Create a stack using an integer array to store indices.
3. Traverse the array twice using a loop from `0` to `2 * n - 1`.
4. Use `i % n` to get the actual array index.
5. While the stack is not empty and the current element is greater than the element at the index on top of the stack:
   - Pop the index.
   - Update its answer with the current element.
6. Push the current index only during the first traversal.
7. Return the answer array.

### Java Code

```java
import java.util.Arrays;

class Solution {
    public int[] nextGreaterElements(int[] nums) {

        int n = nums.length;

        int[] ans = new int[n];
        Arrays.fill(ans, -1);

        int[] stack = new int[n];
        int top = -1;

        for (int i = 0; i < 2 * n; i++) {

            int idx = i % n;

            while (top >= 0 &&
                   nums[idx] > nums[stack[top]]) {

                ans[stack[top]] = nums[idx];
                top--;
            }

            if (i < n) {
                stack[++top] = idx;
            }
        }

        return ans;
    }
}
```

## Dry Run

**Input:** `nums = [1, 2, 1]`

| Iteration | Current element | Stack | Action |
|---|---|---|---|
| 0 | 1 | [0] | Push index 0 |
| 1 | 2 | [1] | Pop 0, answer[0] = 2; push 1 |
| 2 | 1 | [1, 2] | Push index 2 |
| 3 | 1 | [1, 2] | No change |
| 4 | 2 | [1] | Pop 2, answer[2] = 2 |
| 5 | 1 | [1] | No change |

**Output:** `[2, -1, 2]`

## Complexity Analysis

Let `n` be the length of the array.

- **Time Complexity: O(n)**

  Although we traverse the array twice, each index is pushed only once and popped at most once. Therefore, the total work is linear.

- **Space Complexity: O(n)**

  We use an answer array and a stack array, both of size `n`.

## What I Learned

- How monotonic decreasing stacks work.
- How to solve circular array problems without creating another array.
- Why storing indices instead of values is useful.
- How to use modulo (`%`) for circular traversal.
- How each element is pushed and popped at most once.

## Key Takeaway

Whenever a problem asks for the next greater element, think about a monotonic stack.

When the array is circular, a useful trick is to traverse it twice using `i % n`.

**Pattern: Monotonic Stack + Circular Array.
