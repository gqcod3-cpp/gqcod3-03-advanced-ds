# Exercise 02: Predict and Verify

## Objective

Given four loop snippets with an `ops` counter inside, **predict** how many times `ops++` executes for n=8 — without running the code. Then write a `main.cpp` to verify your predictions.

## Problem Statement

Each snippet below already has the counter built in. Your job is **only to analyze and predict** — not to implement anything new.

```cpp
// Snippet A
void snippetA(int n) {
    int ops = 0;
    for (int i = 0; i < n; i++)
        ops++;
    cout << "A: " << ops << endl;
}

// Snippet B
void snippetB(int n) {
    int ops = 0;
    for (int i = 0; i < n; i++)
        for (int j = 0; j < n; j++)
            ops++;
    cout << "B: " << ops << endl;
}

// Snippet C
void snippetC(int n) {
    int ops = 0;
    for (int i = 0; i < n; i++) ops++;
    for (int j = 0; j < n; j++) ops++;
    cout << "C: " << ops << endl;
}

// Snippet D
void snippetD(int n) {
    int ops = 0;
    for (int i = 1; i < n; i *= 2)
        ops++;
    cout << "D: " << ops << endl;
}
```

## Your Prediction (n = 8)

Fill before running:

| Snippet | Predicted ops | Big O | Reason |
| :------ | :------------ | :---- | :----- |
| A       |               |       |        |
| B       |               |       |        |
| C       |               |       |        |
| D       |               |       |        |

## Task

Write a `main.cpp` that calls all four snippets with n=8 and verify your predictions:

```cpp
int main() {
    snippetA(8);
    snippetB(8);
    snippetC(8);
    snippetD(8);
    return 0;
}
```

## Expected Output

```
A: 8
B: 64
C: 16
D: 3
```

## Expected Answers

| Snippet | ops (n=8) | Big O    | T(n)       |
| :------ | :-------- | :------- | :--------- |
| A       | 8         | O(n)     | n          |
| B       | 64        | O(n²)    | n·n = n²   |
| C       | 16        | O(n)     | n + n = 2n |
| D       | 3         | O(log n) | log₂(n)    |

## Common Mistakes

- **B vs C**: B nests the loops (multiply), C sequences them (add) — same code size, very different complexity
- **D gives 3, not log₂(8)=3?**: they are the same — log₂(8) = 3 ✓
- **C is not O(n²)**: two separate loops of n add up to 2n → O(n), not O(n²)
