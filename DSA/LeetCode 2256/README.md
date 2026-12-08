<img width="1536" height="1024" alt="LeetCode 2256 Prefix Sum Study Guide" src="https://github.com/user-attachments/assets/65ba50cc-c7e3-4c17-8f41-c3b72239b0a2" />


# LeetCode 2256 — Minimum Average Difference

**Difficulty:** Medium  
**Topics:** Array, Prefix Sum, Math  
**Language:** Java

## 1. Problem Understanding

We are given an integer array `nums`.

For every index `i`, we need to calculate:

- **Left Average:** Average of elements from index `0` to `i`.
- **Right Average:** Average of elements from index `i + 1` to the last index.

We then calculate the absolute difference between these two averages.

Our task is to return the index where this difference is minimum.

### Important Conditions

- Use integer division (decimal values are discarded).
- If the right subarray is empty, its average is considered `0`.
- If multiple indices have the same minimum difference, return the smallest index.

## 2. Example

**Input:**
```text
nums = [2, 5, 3, 9, 5, 3]
```

**Output:**
```text
3
```

At index `3`:

- Left subarray = `[2, 5, 3, 9]`
- Left average = `19 / 4 = 4`
- Right subarray = `[5, 3]`
- Right average = `8 / 2 = 4`

Difference = `|4 - 4| = 0`

Therefore, the answer is index `3`.

## 3. Approach — Prefix Sum + Total Sum

The brute-force approach would calculate the left and right sums separately for every index.

That would require O(n²) time.

We can optimize this by calculating the total sum once and maintaining a running left sum.

### Main Observation

Instead of calculating the right sum separately, we can get it using:

```text
rightSum = totalSum - leftSum
```

For every index:

```text
leftAvg  = leftSum / (i + 1)

rightAvg = rightSum / (n - i - 1)
```

We use integer division, as required by the problem.

### Algorithm

1. Calculate the total sum of the array.
2. Initialize `leftSum = 0`.
3. Traverse the array from left to right.
4. Add the current element to `leftSum`.
5. Calculate `rightSum = totalSum - leftSum`.
6. Calculate the left average.
7. If we are at the last index, set the right average to `0`. Otherwise, calculate it normally.
8. Calculate the absolute difference between the averages.
9. If the difference is smaller than the minimum found so far, update the answer index.

## 4. Java Solution (Optimized)

```java
class Solution {
    public int minimumAverageDifference(int[] nums) {

        int n = nums.length;

        long totalSum = 0;

        // Calculate total sum
        for (int num : nums) {
            totalSum += num;
        }

        long leftSum = 0;
        long minDiff = Long.MAX_VALUE;

        int ans = 0;

        for (int i = 0; i < n; i++) {

            leftSum += nums[i];

            long leftAvg = leftSum / (i + 1);

            long rightAvg = 0;

            // Handle the last index
            if (i != n - 1) {
                rightAvg = (totalSum - leftSum) / (n - i - 1);
            }

            long diff = Math.abs(leftAvg - rightAvg);

            if (diff < minDiff) {
                minDiff = diff;
                ans = i;
            }
        }

        return ans;
    }
}
```

## 5. Dry Run

**Input:**
```text
nums = [2, 5, 3, 9, 5, 3]
```

Total sum = `27`

| Index | Left Sum | Right Sum | Left Avg | Right Avg | Difference |
|---|---:|---:|---:|---:|---:|
| 0 | 2 | 25 | 2 | 5 | 3 |
| 1 | 7 | 20 | 3 | 5 | 2 |
| 2 | 10 | 17 | 3 | 5 | 2 |
| 3 | 19 | 8 | 4 | 4 | 0 |
| 4 | 24 | 3 | 4 | 3 | 1 |
| 5 | 27 | 0 | 4 | 0 | 4 |

The minimum difference is `0`, which occurs at index `3`.

**Final Output:**
```text
3
```

## 6. Complexity Analysis

- **Time Complexity: O(n)**

  We traverse the array twice: once to calculate the total sum and once to calculate the average differences.

- **Auxiliary Space Complexity: O(1)**

  We only use a few variables and do not create additional arrays.

## 7. What I Learned

- How to use prefix sums to avoid repeatedly calculating subarray sums.
- How to calculate the right sum using total sum minus left sum.
- Why integer division matters in average calculations.
- How to handle an empty right subarray.
- Why using `long` is important to avoid integer overflow.
- How to maintain a minimum value while traversing an array.

## Key Takeaway

Whenever a problem requires calculating left and right subarray sums repeatedly, think about using a running prefix sum and total sum.
Solved Peacefully..
**Pattern: Prefix Sum + Running Sum + Minimum Tracking.
