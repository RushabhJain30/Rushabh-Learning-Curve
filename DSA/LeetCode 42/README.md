<img width="1536" height="1024" alt="Trapping Rain Water Study Guide" src="https://github.com/user-attachments/assets/30ea3b63-7f0f-4f25-b0b8-3b75e404dbac" />



# LeetCode 42 — Trapping Rain Water

**Difficulty:** Hard  
**Topics:** Array, Two Pointers, Prefix/Suffix Maximum  
**Language:** Java

## 1. Problem Understanding

We are given an integer array `height[]`, where each element represents the height of a bar.

Each bar has a width of 1.

Our task is to calculate how much rainwater can be trapped between these bars after rainfall.

### Example

**Input:**
```text
height = [0,1,0,2,1,0,1,3,2,1,2,1]
```

**Output:**
```text
6
```

The total trapped rainwater is 6 units.

## 2. Approach 1 — Prefix and Suffix Maximum

The first approach is to calculate the maximum height on the left and right of every index.

For every position:

```text
water[i] = min(leftMax[i], rightMax[i]) - height[i]
```

### Steps

1. Create two arrays: `leftMax[]` and `rightMax[]`.
2. Traverse from left to right and calculate the maximum height encountered so far.
3. Traverse from right to left and calculate the maximum height encountered so far.
4. Calculate the water trapped at every index.
5. Add all the values to get the total water.

**Complexity:**
- Time: O(n)
- Auxiliary Space: O(n)

## 3. Approach 2 — Two Pointers (Optimal)

Instead of maintaining two extra arrays, we can solve the problem using two pointers.

### Intuition

The water trapped at a position depends on the smaller of the maximum heights on its left and right sides.

We maintain:

- `left`: Starting index.
- `right`: Ending index.
- `leftMax`: Maximum height encountered from the left.
- `rightMax`: Maximum height encountered from the right.
- `water`: Total trapped water.

### Steps

1. Initialize `left = 0` and `right = n - 1`.
2. Initialize `leftMax = 0` and `rightMax = 0`.
3. While `left < right`:
   - If `height[left] < height[right]`:
     - Update `leftMax`.
     - Add `leftMax - height[left]` to water.
     - Move `left` forward.
   - Otherwise:
     - Update `rightMax`.
     - Add `rightMax - height[right]` to water.
     - Move `right` backward.
4. Return the total water.

## 4. Java Solution (Optimized)

```java
class Solution {
    public int trap(int[] height) {

        int n = height.length;

        int left = 0;
        int right = n - 1;

        int leftMax = 0;
        int rightMax = 0;

        int water = 0;

        while (left < right) {

            if (height[left] < height[right]) {

                leftMax = Math.max(leftMax, height[left]);

                water += leftMax - height[left];

                left++;

            } else {

                rightMax = Math.max(rightMax, height[right]);

                water += rightMax - height[right];

                right--;
            }
        }

        return water;
    }
}
```

## 5. Dry Run

**Input:**
```text
height = [0,1,0,2,1,0,1,3,2,1,2,1]
```

The amount of water trapped at each index is:

| Index | Height | Water trapped |
|---:|---:|---:|
| 0 | 0 | 0 |
| 1 | 1 | 0 |
| 2 | 0 | 1 |
| 3 | 2 | 0 |
| 4 | 1 | 1 |
| 5 | 0 | 2 |
| 6 | 1 | 1 |
| 7 | 3 | 0 |
| 8 | 2 | 0 |
| 9 | 1 | 1 |
| 10 | 2 | 0 |
| 11 | 1 | 0 |

Total:

```text
0 + 0 + 1 + 0 + 1 + 2 + 1 + 0 + 0 + 1 + 0 + 0 = 6
```

**Output:**
```text
6
```

## 6. Complexity Analysis

### Two Pointer Approach

- **Time Complexity: O(n)**

  Both pointers move towards each other. Every position is processed at most once.

- **Auxiliary Space Complexity: O(1)**

  We only use a few variables and do not create additional arrays.

### Comparison

| Approach | Time | Auxiliary Space |
|---|---|---|
| Prefix/Suffix Maximum | O(n) | O(n) |
| Two Pointers | O(n) | O(1) |

## 7. What I Learned

- How to use two pointers to process an array from both ends.
- How prefix and suffix maximums help solve array problems.
- Why the smaller boundary determines the water that can be trapped.
- How to optimize an O(n) space solution to O(1) auxiliary space.
- How to recognize problems where maintaining maximum values from both directions is useful.

## Key Takeaway

The most important observation is that water at any position is limited by the shorter of its two boundaries.

When a problem involves calculating maximum values from both directions, think about Prefix/Suffix Maximums.

When you want to optimize the extra space, look for a Two Pointer solution.

**Pattern: Two Pointers + Running Maximums.**
