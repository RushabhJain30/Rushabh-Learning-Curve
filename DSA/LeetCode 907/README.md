# LeetCode 907 – Sum of Subarray Minimums

**Difficulty:** Medium  
**Topic:** Stack, Monotonic Stack, Contribution Technique  
**Pattern:** Previous Smaller Element + Next Smaller Element

## Problem Statement

Given an integer array `arr`, find the sum of the minimum element of every contiguous non-empty subarray.

Return the answer modulo `1_000_000_007`.

### Example

```java
Input: arr = [3, 1, 2, 4]
Output: 17
```

All subarray minimums:

| Subarray | Minimum |
|---|---:|
| [3] | 3 |
| [1] | 1 |
| [2] | 2 |
| [4] | 4 |
| [3,1] | 1 |
| [1,2] | 1 |
| [2,4] | 2 |
| [3,1,2] | 1 |
| [1,2,4] | 1 |
| [3,1,2,4] | 1 |

Total = `17`

---

# Approach 1: Brute Force

### Intuition

Generate every possible contiguous subarray and maintain its minimum element while extending the subarray.

For every starting index:
1. Initialize the minimum with `arr[i]`.
2. Extend the subarray using another loop.
3. Update the minimum.
4. Add the minimum to the answer.

### Java Code

```java
class Solution {
    public int sumSubarrayMins(int[] arr) {
        int n = arr.length;
        long mod = 1_000_000_007L;
        long sum = 0;

        for (int i = 0; i < n; i++) {
            int min = arr[i];

            for (int j = i; j < n; j++) {
                min = Math.min(min, arr[j]);
                sum = (sum + min) % mod;
            }
        }

        return (int) sum;
    }
}
```

### Complexity Analysis

- Time Complexity: `O(n²)`
- Space Complexity: `O(1)`

**Limitation:** Too slow for large input sizes.

---

# Approach 2: Monotonic Stack – Two Passes

### Intuition

Instead of calculating the minimum of every subarray, calculate how many subarrays consider each element as their minimum.

For every index `i`, find two boundaries:

- **PLE:** Previous Less Element (strictly smaller).
- **NLE:** Next Less or Equal Element.

Let:

- `left[i]` = index of previous strictly smaller element.
- `right[i]` = index of next smaller-or-equal element.

If no boundary exists, use `-1` for the left boundary and `n` for the right boundary.

### Contribution Formula

```text
leftCount  = i - left[i]
rightCount = right[i] - i

contribution = arr[i] * leftCount * rightCount
```

Therefore:

\[
Answer = \sum_{i=0}^{n-1} arr[i](i-left[i])(right[i]-i)
\]

### Java Code

```java
import java.util.Stack;

class Solution {
    public int sumSubarrayMins(int[] arr) {
        int n = arr.length;
        long mod = 1_000_000_007L;

        int[] left = new int[n];
        int[] right = new int[n];

        Stack<Integer> st = new Stack<>();

        // Previous strictly smaller element
        for (int i = 0; i < n; i++) {
            while (!st.isEmpty() &&
                   arr[st.peek()] >= arr[i]) {
                st.pop();
            }

            left[i] = st.isEmpty() ? -1 : st.peek();
            st.push(i);
        }

        st.clear();

        // Next smaller or equal element
        for (int i = n - 1; i >= 0; i--) {
            while (!st.isEmpty() &&
                   arr[st.peek()] > arr[i]) {
                st.pop();
            }

            right[i] = st.isEmpty() ? n : st.peek();
            st.push(i);
        }

        long ans = 0;

        for (int i = 0; i < n; i++) {
            long count = (long)(i - left[i]) * (right[i] - i);
            ans = (ans + count * arr[i]) % mod;
        }

        return (int) ans;
    }
}
```

### Why `>=` on the left and `>` on the right?

This is important when duplicate elements exist.

The asymmetric comparisons ensure that every subarray is assigned to exactly one occurrence of its minimum.

### Complexity Analysis

- Time Complexity: `O(n)`
- Space Complexity: `O(n)`

---

# Approach 3: Monotonic Stack – Single Pass

### Intuition

We can calculate the contribution of an element as soon as we discover its next smaller-or-equal boundary.

Instead of storing both boundary arrays, use one monotonic stack.

When an element is popped:

- `mid` = index of the popped element.
- `left` = index of the previous strictly smaller element remaining in the stack.
- `i` = current index, acting as the next smaller-or-equal boundary.

Its contribution is:

\[
arr[mid] \times (mid-left) \times (i-mid)
\]

We also process a sentinel value at the end to make sure all remaining elements are popped.

### Java Code

```java
import java.util.Stack;

class Solution {
    public int sumSubarrayMins(int[] arr) {
        int n = arr.length;
        long mod = 1_000_000_007L;

        Stack<Integer> st = new Stack<>();
        long ans = 0;

        for (int i = 0; i <= n; i++) {
            // -1 sentinel flushes the remaining stack.
            int curr = (i == n) ? -1 : arr[i];

            while (!st.isEmpty() && arr[st.peek()] >= curr) {
                int mid = st.pop();

                int left = st.isEmpty() ? -1 : st.peek();
                int right = i;

                long count = (long)(mid - left) * (right - mid);

                ans = (ans + count * arr[mid]) % mod;
            }

            if (i < n) {
                st.push(i);
            }
        }

        return (int) ans;
    }
}
```

### Complexity Analysis

- Time Complexity: `O(n)`
- Space Complexity: `O(n)`

**Note:** The sentinel value `-1` is safe because the problem's array values are positive.


# Complexity Comparison

| Approach | Time | Extra Space |
|---|---:|---:|
| Brute Force | O(n²) | O(1) |
| Two-Pass Monotonic Stack | O(n) | O(n) |
| Single-Pass Monotonic Stack | O(n) | O(n) |

# Key Learnings

1. Generating every subarray is often unnecessary.
2. Use contribution technique when an answer can be expressed as the sum of individual element contributions.
3. Monotonic stacks efficiently find previous and next smaller elements.
4. Store indices in the stack, not array values.
5. Handle duplicate elements using asymmetric comparisons.
6. Use `long` for multiplication and accumulation before applying modulo.
7. Clear the stack before reusing it for an independent traversal.
