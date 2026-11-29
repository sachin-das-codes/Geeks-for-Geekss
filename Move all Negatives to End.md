## 01. Move all Negatives to End

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/move-all-negative-elements-to-end1813/1)

### Problem Description

**Task:** Given an unsorted array arr[ ] having both negative and positive integers. Place all negative elements at the end of the array without changing the order of positive elements and negative elements.Note: Don't return any array, just in-place on the array.Examples:Input : arr[] = [1, -1, 3, 2, -7, -5, 11, 6 ]

#### Examples

##### Example 1

- **Output:**
```text
[7, 9, 10, 11, -5, -3, -4, -1]
```

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(n)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-11-29 19:58:21
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    void segregateElements(vector<int>& arr) {
        vector<int> temp;
        temp.reserve(arr.size());

        // 1. Store all positive elements (including 0) in order
        for (int num : arr) {
            if (num >= 0) {
                temp.push_back(num);
            }
        }

        // 2. Store all negative elements in order
        for (int num : arr) {
            if (num < 0) {
                temp.push_back(num);
            }
        }

        // 3. Copy back into the original array in-place
        arr = temp;
    }
};
```

*Generated on: 11/29/2026, 8:08:01 PM*