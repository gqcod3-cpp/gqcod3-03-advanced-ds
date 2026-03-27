# Algorithmic Analysis: Lessons Overview

## Overview

<p align="justify">
This section contains three interactive Jupyter notebooks that guide you through the fundamentals of algorithmic analysis and Big O notation using C++. Each notebook combines theory with executable code so you can observe complexity behavior directly.
</p>

---

## Lesson Catalog

### Lesson 01: Big O Notation Introduction

**Difficulty**: Beginner
**File**: `01-big-o-intro.ipynb`

**Core Concepts**:

- What is algorithmic complexity and why it matters
- Big O notation definition: upper bound on growth rate
- The most common complexity classes with examples
- How to compare algorithms by their growth rates
- Ignoring constants and lower-order terms

**Learning Objectives**:

- Recognize O(1), O(log n), O(n), O(n log n), O(n²), and O(2ⁿ) in code
- Understand that Big O describes behavior as n → ∞
- Compare two algorithms and determine which scales better
- Read and interpret Big O expressions correctly

**Key Takeaway**: Big O notation abstracts away machine-specific details and lets us reason about how an algorithm's resource usage grows relative to its input size.

---

### Lesson 02: Time Complexity

**Difficulty**: Intermediate
**File**: `02-time-complexity.ipynb`

**Core Concepts**:

- Counting elementary operations in C++ code
- Simplification rules: drop constants, keep dominant term
- Best case, worst case, and average case analysis
- Single loops: O(n)
- Nested loops: O(n²), O(n·m)
- Independent sequential blocks: O(f(n) + g(n)) → dominant term
- Logarithmic patterns (halving the input each step)

**Learning Objectives**:

- Systematically count operations in any loop structure
- Apply simplification rules to derive a final Big O expression
- Distinguish best, worst, and average cases for the same algorithm
- Identify the pattern that produces O(log n) complexity

**Key Takeaway**: Time complexity analysis is about counting how many times the critical operation executes as a function of the input size, then simplifying to the dominant term.

---

### Lesson 03: Space Complexity

**Difficulty**: Advanced
**File**: `03-space-complexity.ipynb`

**Core Concepts**:

- What counts as space: variables, arrays, data structures, call stack
- Auxiliary space vs. total space
- O(1) space: in-place algorithms
- O(n) space: linear auxiliary structures
- Recursion and stack frame depth
- Time-space trade-offs

**Learning Objectives**:

- Determine the space complexity of iterative and recursive algorithms
- Understand how recursion depth translates to stack space usage
- Distinguish between in-place and out-of-place algorithms
- Recognize when trading extra space reduces time complexity

**Key Takeaway**: Space complexity is as important as time complexity. Recursive solutions often look elegant but can have hidden O(n) or O(log n) space costs from the call stack.

---

## Key Concepts Reference

### The Big O Hierarchy (slowest to fastest growth)

| Notation   | Name         | Example                |
| :--------- | :----------- | :--------------------- |
| O(1)       | Constant     | Array access by index  |
| O(log n)   | Logarithmic  | Binary search          |
| O(n)       | Linear       | Linear search          |
| O(n log n) | Linearithmic | Merge sort             |
| O(n²)      | Quadratic    | Bubble sort            |
| O(2ⁿ)      | Exponential  | Recursive Fibonacci    |
| O(n!)      | Factorial    | Permutation generation |

### Operation Counting Rules

Each elementary operation counts as **1 unit**. Use these rules to build the T(n) expression before simplifying to Big O:

| Operation                         |       Cost        | Example                                            |
| :-------------------------------- | :---------------: | :------------------------------------------------- |
| Declaration                       |         1         | `int x;`                                           |
| Assignment                        |         1         | `x = 5;`                                           |
| Arithmetic (`+`, `-`, `*`, `/`)   |      1 each       | `a + b` → 1, `a + b - 1` → 2                       |
| Array access                      |         1         | `arr[i]`                                           |
| Comparison (`==`, `<`, `>`, `!=`) |         1         | `arr[i] == target` → 1 access + 1 compare = 2      |
| `for` / `while` loop              |  n × (body cost)  | loop runs n times with body cost k → n·k           |
| `if` statement                    | worst case branch | ignore the condition cost, take the heavier branch |
| Recursive call                    |  T(sub-problem)   | expressed as a recurrence relation                 |

**Example — `int i = 0` inside a loop init**: 1 (decl) + 1 (assign) = 2, counted once outside the multiplication.

---

### Simplification Rules

1. **Drop constants**: O(3n) → O(n)
2. **Drop non-dominant terms**: O(n² + n) → O(n²)
3. **Different variables stay separate**: O(a + b) is NOT O(n), it depends on both a and b
4. **Multiply nested loops**: an outer O(n) loop containing an inner O(n) loop = O(n²)
5. **Add sequential blocks**: O(n) followed by O(n²) = O(n²) (keep dominant)

### Common Questions

**Q: Does O(2n) equal O(n)?**
Yes. Constants are dropped. Both describe linear growth.

**Q: Is O(n + n²) equal to O(n²)?**
Yes. The dominant (fastest-growing) term is kept.

**Q: When does a loop produce O(log n)?**
When the loop variable is multiplied or divided by a constant each iteration (e.g., `i *= 2` or `i /= 2`).

**Q: Does Big O measure time in seconds?**
No. It measures the number of operations relative to input size, independent of hardware.

---

## Debugging Tips

- **Count manually**: For small n (e.g., n=4), trace through the code and count operations
- **Look for the inner-most loop**: The deepest nested operation usually dominates
- **Watch for hidden loops**: `std::sort` is O(n log n), `std::find` is O(n)
- **Recursion = implicit loop**: Each recursive call adds a stack frame

## Additional Resources

- [Big O Cheat Sheet](https://www.bigocheatsheet.com/)
- [Visualgo - Algorithm Visualization](https://visualgo.net/)
- [CLRS - Introduction to Algorithms, Chapter 3](https://mitpress.mit.edu/9780262046305/)
