## 01. Sort 0s, 1s and 2s

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/sort-an-array-of-0s-1s-and-2s4231/1)

### Problem Description

**Task:** Given an array arr[] containing only 0s, 1s, and 2s. Sort the array in ascending order. Examples:Input: arr[] = [0, 1, 2, 0, 1, 2]

#### Examples

##### Example 1

- **Output:**
```text
[0, 0, 0, 0, 0, 1, 1, 1, 1, 1, 2, 2]
```
- **Explanation:** 0s, 1s and 2s are segregated into ascending order.Follow up: Could you come up with a one-pass algorithm using only constant extra space?

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n)
- **Expected Auxiliary Space Complexity:** O(1)

### Accepted Solutions (1)

#### Solution 1 (C++)

- **Submitted:** 2026-11-29 19:20:24
- **Status:** Correct
- **Marks:** 4

```cpp
class Solution {
  public:
    void sort012(vector<int>& arr) {
        int low = 0;
        int mid = 0;
        int high = arr.size() - 1;

        while (mid <= high) {
            if (arr[mid] == 0) {
                swap(arr[low], arr[mid]);
                low++;
                mid++;
            } 
            else if (arr[mid] == 1) {
                mid++;
            } 
            else { // arr[mid] == 2
                swap(arr[mid], arr[high]);
                high--;
            }
        }
    }
};
```

*Generated on: 11/29/2026, 7:52:14 PM*