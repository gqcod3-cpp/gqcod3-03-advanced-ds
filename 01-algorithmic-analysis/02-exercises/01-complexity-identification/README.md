# Exercise 01: Identify the Complexity

## Objective

Given a set of C++ functions, determine the **time complexity** of each one. Apply the T(n) counting rules to build the expression, then simplify to Big O.

## Problem Statement

For each function below:
1. Identify what `n` represents
2. Build the T(n) expression line by line using the counting rules
3. Simplify to Big O

```cpp
// Function A
int funcA(int n) {
    return n * n + 2 * n + 1;
}

// Function B
void funcB(int n) {
    for (int i = 0; i < n; i++) {
        cout << i;
    }
}

// Function C
void funcC(int n) {
    for (int i = 0; i < n; i++) {
        for (int j = i; j < n; j++) {
            cout << i << "," << j;
        }
    }
}

// Function D
void funcD(vector<int>& arr) {
    int n = arr.size();
    for (int i = 0; i < n / 2; i++) {
        int temp = arr[i];
        arr[i] = arr[n - 1 - i];
        arr[n - 1 - i] = temp;
    }
}

// Function E
bool funcE(int n) {
    for (int i = 2; i * i <= n; i++) {
        if (n % i == 0) return false;
    }
    return true;
}
```

## Your Answer

Fill this table applying T(n) analysis to each function:

| Function | T(n) | Big O | Justification |
|:---------|:-----|:------|:--------------|
| A | | | |
| B | | | |
| C | | | |
| D | | | |
| E | | | |

---

## Expected Answers

| Function | T(n) | Big O | Key reason |
|:---------|:-----|:------|:-----------|
| A | 3 | O(1) | Only arithmetic, no loops |
| B | 2 + n·1 = n + 2 | O(n) | Single loop, body costs 1 |
| C | 2 + n·(n·1) = n² + 2 | O(n²) | Nested loops multiply |
| D | 2 + (n/2)·7 = 3.5n + 2 | O(n) | Single loop — limit n/2 drops as constant |
| E | loop stops when i > √n | O(√n) | Condition `i*i <= n` → at most √n iterations |

## Common Mistakes

- **`n/2` as limit → not O(log n)**: the counter still increments by 1, so it's O(n)
- **`i*i <= n` → O(√n) not O(n)**: the loop stops at √n, not at n
- **Nested loops always O(n²)**: only if both bounds depend on n — if the inner is constant, it's O(n)
