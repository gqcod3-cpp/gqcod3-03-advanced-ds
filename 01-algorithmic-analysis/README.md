# Unit 01: Algorithmic Analysis - Big O Notation

## Overview

<p align="justify">
This unit introduces one of the most essential skills in computer science: <strong>algorithmic analysis using Big O notation</strong>. Understanding how to measure and express the efficiency of algorithms is fundamental to writing performant C++ code and making informed design decisions in data structures and algorithms.
</p>

<p align="justify">
Whether you're preparing for technical interviews, optimizing production code, or learning to reason about performance trade-offs, this unit provides a solid, practical foundation. You will progress from understanding what Big O notation means, to analyzing time and space complexity of real C++ programs.
</p>

## Unit Structure

```
01-algorithmic-analysis/
│
├── 01-lessons/              # Interactive learning notebooks
│   └── README.md
│
└── 02-exercises/            # Practical coding exercises
    └── README.md
```

## Learning Path

### Phase 1: Fundamentals (Lessons)
**Location**: `01-lessons/`

<p align="justify">
Start with the interactive Jupyter notebooks that introduce Big O concepts through step-by-step C++ code examples. Each lesson builds upon the previous one, moving from notation basics to full complexity analysis.
</p>

**Topics Covered**:
1. **Big O Introduction**: Growth rates, common complexities, and how to read Big O notation
2. **Time Complexity**: Counting operations, simplification rules, and case analysis
3. **Space Complexity**: Memory usage, recursion stack, and time-space trade-offs

[→ Go to Lessons](./01-lessons/)

### Phase 2: Practice (Exercises)
**Location**: `02-exercises/`

<p align="justify">
Apply your knowledge through four progressively challenging exercises. Each exercise includes a clear problem statement, test cases, implementation guidelines, and complexity analysis tasks.
</p>

**Topics Covered**:
1. **Complexity Identification**: Determine Big O from code snippets
2. **Loop Analysis**: Analyze single and nested loop structures
3. **Recursive Complexity**: Apply the recursion tree and Master Theorem
4. **Algorithm Comparison**: Compare and optimize algorithm implementations

[→ Go to Exercises](./02-exercises/)

## Quick Start Guide

### For Complete Beginners

1. **Start Here**: `01-lessons/01-big-o-intro.ipynb`
2. **Follow the sequence**: Complete all three lessons in order
3. **Then practice**: Move to exercises only after finishing all lessons

### For Review/Refresh

1. **Identify gaps**: Quickly scan lesson notebooks to find weak areas
2. **Focus on exercises**: Jump directly to relevant exercises
3. **Reference lessons**: Use lesson notebooks as reference when stuck

## What You'll Master

### Core Concepts

By completing this unit, you will:

- ✓ **Understand Big O notation**: What it means, how to read it, and why it matters
- ✓ **Identify common complexities**: O(1), O(log n), O(n), O(n log n), O(n²), O(2ⁿ)
- ✓ **Analyze time complexity**: Count operations and apply simplification rules
- ✓ **Analyze space complexity**: Reason about memory usage including the call stack
- ✓ **Handle best/worst/average cases**: Understand when each case applies
- ✓ **Compare algorithms**: Choose the right algorithm based on complexity requirements

### Practical Skills

- Identify the complexity class of any given code snippet
- Analyze single, nested, and independent loops
- Determine the complexity of recursive functions
- Rewrite inefficient O(n²) solutions as O(n) or O(n log n) alternatives
- Build intuition for performance trade-offs in data structures

## Prerequisites

### Required Knowledge

- Basic C++ syntax (variables, functions, loops, conditionals)
- Understanding of arrays and basic data types
- Familiarity with recursive functions
- Ability to compile and run C++ programs

### Development Environment

**Compiler Options**:
- GCC 7.0+ (Linux/Mac)
- Clang 5.0+ (Mac/Linux)
- MSVC 2017+ (Windows)

**Recommended Tools**:
- Jupyter Notebook (for lessons)
- Text editor or IDE (VS Code, CLion, Visual Studio)
- Debugger (gdb, lldb, or IDE debugger)

### Installation Check

Verify your setup:
```bash
g++ --version        # Should show 7.0 or higher
jupyter --version    # For running lesson notebooks
```

## Additional Resources

### Official Documentation
- [Big O Cheat Sheet](https://www.bigocheatsheet.com/)
- [cppreference.com - Algorithm Complexity](https://en.cppreference.com/w/cpp/algorithm)

### Recommended Reading
- **"Introduction to Algorithms"** by Cormen, Leiserson, Rivest, and Stein (CLRS) - Chapter 3
- **"The Algorithm Design Manual"** by Steven Skiena - Chapter 2
- **"Cracking the Coding Interview"** by Gayle McDowell - Big O chapter

### Online Tutorials
- [Khan Academy - Asymptotic Notation](https://www.khanacademy.org/computing/computer-science/algorithms)
- [CS50 - Computational Complexity](https://cs50.harvard.edu/)

## Success Tips

1. **Think in growth rates** - Focus on how runtime scales with input size, not exact values
2. **Drop the constants** - O(2n) and O(n) are the same complexity class
3. **Keep the dominant term** - O(n² + n) simplifies to O(n²)
4. **Trace with small inputs** - Use n=1, n=2, n=4 to identify patterns
5. **Draw recursion trees** - Visual tools are key for recursive analysis
6. **Practice consistently** - Complexity analysis is a skill built through repetition
7. **Question your assumptions** - Always ask: best case? worst case? average case?
8. **Benchmark your intuition** - Run code and measure actual times to validate your analysis

---

**Ready to begin?** Start with [Lesson 01: Big O Introduction](./01-lessons/01-big-o-intro.ipynb) or jump to the [Lessons Overview](./01-lessons/).

**Good luck!** Algorithmic analysis is the lens through which great engineers see code. With practice, you'll instinctively recognize complexity patterns at a glance.
