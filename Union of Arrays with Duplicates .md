## 01. Union of Arrays with Duplicates

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/union-of-two-arrays3538/1)

### Problem Description

**Task:** You are given two arrays a[] and b[], return the union of both the arrays in any order. Elements of a[] and b[] are not necessarily distinct, but output should have only distinct elements. The returned union may have elements in any order, the driver code will print the result in sorted order only.Examples:Input: a[] = [1, 2, 3, 2, 1], b[] = [3, 2, 2, 3, 3, 2]

#### Examples

##### Example 1

- **Output:**
```text
[1, 2, 3]
```
- **Explanation:** Union set of both the arrays will be 1, 2 and 3.

##### Example 2

- **Input:**
```text
a[] = [1, 2, 3], b[] = [4, 5, 6] Output: [1, 2, 3, 4, 5, 6]
```
- **Explanation:** Union set of both the arrays will be 1 and 2.

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(n + m)
- **Expected Auxiliary Space Complexity:** O(n + m)

### Accepted Solutions (3)

#### Solution 1 (C++)

- **Submitted:** 2026-12-01 10:31:20
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
    vector<int> findUnion(vector<int>& a, vector<int>& b) {
        unordered_set<int> s;
        s.reserve(a.size() + b.size()); // Prevents rehashing overhead

        s.insert(a.begin(), a.end());
        s.insert(b.begin(), b.end());

        return vector<int>(s.begin(), s.end());
    }
};
```


#### Solution 2 (C++)

- **Submitted:** 2026-12-01 10:23:06
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
    vector<int> findUnion(vector<int>& a, vector<int>& b) {
        unordered_map<int, int> outUnion;

        // 1. Fixed loop bounds (removed -1)
        for (int i = 0; i < a.size(); i++) {
            outUnion[a[i]]++;
        }
        for (int i = 0; i < b.size(); i++) {
            outUnion[b[i]]++;
        }

        // 2. Extract keys into a vector<int> to match the return type
        vector<int> result;
        for (const auto& pair : outUnion) {
            result.push_back(pair.first);
        }

        return result;
    } // 3. Added the missing closing brace for the function
};
```

*Generated on: 12/1/2026, 10:32:01 AM*