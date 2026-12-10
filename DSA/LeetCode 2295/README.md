# LeetCode 2295 — Replace Elements in an Array

## 1. Problem Understanding

We are given:
- An integer array `nums`.
- A 2D array `operations`, where each operation contains two values: `[oldValue, newValue]`.

For every operation, we need to replace `oldValue` with `newValue` wherever it appears in `nums`.

All operations must be performed in the given order.

After performing all operations, return the modified array.

### Example

```java
Input:
nums = [1, 2, 4, 6]

operations = [
    [1, 3],
    [4, 7],
    [6, 1]
]

Output: [3, 2, 7, 1]
```

## 2. Approach — HashMap (Value → Index)

I used a HashMap to solve this problem efficiently.

The main idea is to store the index of every element in the array so that we can directly access and update an element without searching through the entire array.

### Steps

1. Create a HashMap to store `value → index`.
2. Traverse the original array and store every element along with its index.
3. Iterate through all the operations.
4. Extract `oldValue` and `newValue` from each operation.
5. Use the HashMap to find the index of `oldValue`.
6. Update the element at that index in the array.
7. Remove the old value from the HashMap.
8. Insert the new value with the same index.
9. After processing all operations, return the updated array.

**Why update the HashMap after every operation?**

Because subsequent operations may refer to values introduced by previous operations.

If we don't update the map, it will contain outdated value-to-index mappings, resulting in incorrect answers.

## 3. Java Solution (Optimized)

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int[] arrayChange(int[] nums, int[][] operations) {

        int N = nums.length;

        Map<Integer, Integer> map = new HashMap<>();

        // Store value -> index
        for (int i = 0; i < N; i++) {
            map.put(nums[i], i);
        }

        // Process operations
        for (int i = 0; i < operations.length; i++) {

            int oldVal = operations[i][0];
            int newVal = operations[i][1];

            int index = map.get(oldVal);

            // Update array
            nums[index] = newVal;

            // Update HashMap
            map.remove(oldVal);
            map.put(newVal, index);
        }

        return nums;
    }
}
