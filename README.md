# Leetcode-1260-Shift-2D-Grid-
Java solution for LeetCode 1260 - Shift 2D Grid using efficient index mapping and modular arithmetic. Includes detailed explanation, dry run, complexity analysis, and interview-ready implementation.
# 1260. Shift 2D Grid

![LeetCode](https://img.shields.io/badge/LeetCode-1260-orange)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-success)
![Language](https://img.shields.io/badge/Language-Java-red)
![Status](https://img.shields.io/badge/Solution-Accepted-brightgreen)
![License](https://img.shields.io/badge/License-MIT-blue)

## Problem Statement

Given an `m × n` integer matrix `grid` and an integer `k`, shift the grid `k` times.

In one shift operation:

- `grid[i][j]` moves to `grid[i][j + 1]`
- `grid[i][n - 1]` moves to `grid[i + 1][0]`
- `grid[m - 1][n - 1]` moves to `grid[0][0]`

Return the grid after performing all shifts.

---

## Examples

### Example 1

**Input**

```text
grid = [[1,2,3],
        [4,5,6],
        [7,8,9]]
k = 1
```

**Output**

```text
[[9,1,2],
 [3,4,5],
 [6,7,8]]
```

---

### Example 2

**Input**

```text
grid = [[3,8,1,9],
        [19,7,2,5],
        [4,6,11,10],
        [12,0,21,13]]
k = 4
```

**Output**

```text
[[12,0,21,13],
 [3,8,1,9],
 [19,7,2,5],
 [4,6,11,10]]
```

---

### Example 3

**Input**

```text
grid = [[1,2,3],
        [4,5,6],
        [7,8,9]]
k = 9
```

**Output**

```text
[[1,2,3],
 [4,5,6],
 [7,8,9]]
```

---

## Constraints

- `m == grid.length`
- `n == grid[i].length`
- `1 ≤ m ≤ 50`
- `1 ≤ n ≤ 50`
- `-1000 ≤ grid[i][j] ≤ 1000`
- `0 ≤ k ≤ 100`

---

# Approach

Instead of shifting the grid one step at a time, treat the matrix as a **single one-dimensional array**.

For every element:

1. Convert its `(row, column)` position into a **linear index**.
2. Shift the index by `k`.
3. Convert the new index back into `(row, column)`.
4. Place the element in its new position.

This avoids performing `k` separate shifts and achieves an efficient solution.

---

# Algorithm

1. Let `m` be the number of rows and `n` be the number of columns.
2. Compute `k %= (m × n)` since shifting by the total number of elements returns the original grid.
3. Create a new matrix of size `m × n`.
4. For every element:
   - Calculate its linear index.
   - Compute the shifted index.
   - Convert the shifted index back to row and column.
   - Store the value in the new position.
5. Convert the resulting matrix into `List<List<Integer>>`.
6. Return the final grid.

---

# Java Solution

```java
class Solution {
    public List<List<Integer>> shiftGrid(int[][] grid, int k) {
        final int m = grid.length;
        final int n = grid[0].length;

        List<List<Integer>> ans = new ArrayList<>();
        int[][] arr = new int[m][n];

        k %= m * n;

        for (int i = 0; i < m; ++i)
            for (int j = 0; j < n; ++j) {
                int index = (i * n + j + k) % (m * n);
                int x = index / n;
                int y = index % n;
                arr[x][y] = grid[i][j];
            }

        for (int[] row : arr)
            ans.add(Arrays.stream(row).boxed().collect(Collectors.toList()));

        return ans;
    }
}
```

---

# Dry Run

### Input

```text
grid =

1 2 3
4 5 6
7 8 9

k = 1
```

### Linear Representation

```text
[1,2,3,4,5,6,7,8,9]
```

After shifting by one position:

```text
[9,1,2,3,4,5,6,7,8]
```

Converted back into a matrix:

```text
9 1 2
3 4 5
6 7 8
```

---

# Complexity Analysis

### Time Complexity

```text
O(m × n)
```

Every element is processed exactly once.

### Space Complexity

```text
O(m × n)
```

An additional matrix is used to store the shifted result.

---

# Key Concepts

- Matrix Manipulation
- Index Mapping
- Simulation
- Modular Arithmetic
- Array Transformation

---

# Why This Solution Works

The algorithm maps every matrix position to a unique one-dimensional index.

After adding `k` using modular arithmetic, each element is placed directly into its final destination without repeatedly shifting the matrix.

This guarantees:

- Correct ordering
- Efficient execution
- Simple implementation

---

# Repository Structure

```text
.
├── README.md
├── Solution.java
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
└── .gitignore
```

---

# Related Topics

- Array
- Matrix
- Simulation
- Modular Arithmetic

---

# Author

**Ammar Ahmad**

If this repository helped you, consider giving it a ⭐ to support future LeetCode solutions.
