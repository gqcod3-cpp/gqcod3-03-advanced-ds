# Exercise 01: Pointer Basics and Swap Function

## Problem Statement

<p align="justify">
Design a program that implements a swap function using pointers to exchange the values of two integer variables. The program should demonstrate pass-by-pointer functionality and show how pointers allow functions to modify variables from the caller's scope.
</p>

## Objective

<p align="justify">
Develop a program that:
</p>

1. Declares two integer variables and initializes them with user input or hardcoded values
2. Implements a `swap` function that takes two integer pointers as parameters
3. Uses pointer dereferencing to exchange the values of the two variables
4. Displays the values before and after the swap operation
5. Demonstrates understanding of memory addresses and pointer manipulation

## Input Specifications

- **Input 1**: First integer value (can be positive, negative, or zero)
- **Input 2**: Second integer value (can be positive, negative, or zero)

### Constraints
- Values must be within the range of `int` type (-2,147,483,648 to 2,147,483,647)
- The swap function must use pointers (not references)
- Must use the address-of operator (`&`) when calling the function
- Must use the dereference operator (`*`) inside the function

## Output Specifications

- **Output**: Display values before and after swap with memory addresses
  - Show initial values of both variables
  - Show memory addresses of both variables
  - Show values after swap operation
  - Confirm the swap was successful

## Example Test Cases

### Test Case 1: Positive Integer Swap
**Input:**
```
a = 10
b = 20
```

**Output:**
```
=== Pointer Swap Demonstration ===

Before Swap:
  Variable a: 10 (Address: 0x7ffc1d18a714)
  Variable b: 20 (Address: 0x7ffc1d18a718)

Calling swap(&a, &b)...

After Swap:
  Variable a: 20 (Address: 0x7ffc1d18a714)
  Variable b: 10 (Address: 0x7ffc1d18a718)

Swap successful! Values exchanged.
```

**Explanation:**
- Before: a=10, b=20
- After: a=20, b=10
- Memory addresses remain the same (only values change)
- The function modifies the original variables through pointers

### Test Case 2: Negative and Positive Values
**Input:**
```
a = -50
b = 75
```

**Output:**
```
=== Pointer Swap Demonstration ===

Before Swap:
  Variable a: -50 (Address: 0x7ffd5e3a9b10)
  Variable b: 75 (Address: 0x7ffd5e3a9b14)

Calling swap(&a, &b)...

After Swap:
  Variable a: 75 (Address: 0x7ffd5e3a9b10)
  Variable b: -50 (Address: 0x7ffd5e3a9b14)

Swap successful! Values exchanged.
```

**Explanation:**
- Works correctly with negative numbers
- Address of `b` is 4 bytes after `a` (typical int size)
- Pointer dereferencing allows modification of original variables

### Test Case 3: Zero and Large Value
**Input:**
```
a = 0
b = 999999
```

**Output:**
```
=== Pointer Swap Demonstration ===

Before Swap:
  Variable a: 0 (Address: 0x7ffe8c2b4820)
  Variable b: 999999 (Address: 0x7ffe8c2b4824)

Calling swap(&a, &b)...

After Swap:
  Variable a: 999999 (Address: 0x7ffe8c2b4820)
  Variable b: 0 (Address: 0x7ffe8c2b4824)

Swap successful! Values exchanged.
```

**Explanation:**
- Handles edge case of zero value
- Works with large positive integers
- Demonstrates pointer reliability across different value ranges

## Key Concepts

This exercise focuses on:

- **Pointer Declaration**: Using `int *ptr` syntax
- **Address-of Operator**: Using `&variable` to get memory addresses
- **Dereference Operator**: Using `*ptr` to access/modify values
- **Pass-by-Pointer**: Modifying caller variables from within a function
- **Memory Addresses**: Understanding variable location in memory
- **Function Parameters**: Pointer parameters vs. value parameters

## Approach & Hints

### Step 1: Declare Variables and Display Initial State

Start by declaring two integer variables and showing their initial values and addresses.

```cpp
#include <iostream>
using namespace std;

int main() {
    int a = 10;
    int b = 20;
    
    cout << "Before Swap:" << endl;
    cout << "  Variable a: " << a << " (Address: " << &a << ")" << endl;
    cout << "  Variable b: " << b << " (Address: " << &b << ")" << endl;
    
    return 0;
}
```

### Step 2: Implement the Swap Function

Create a function that takes two integer pointers and swaps their values using a temporary variable.

```cpp
void swap(int *x, int *y) {
    int temp = *x;  // Store value at address x
    *x = *y;        // Copy value at y to location x
    *y = temp;      // Copy temp to location y
}
```

**Key Points:**
- Parameters are pointers: `int *x, int *y`
- Use `*x` to access the value at the address stored in `x`
- Temporary variable prevents data loss during swap

### Step 3: Call the Swap Function

Call the function by passing the addresses of the variables using the `&` operator.

```cpp
int main() {
    int a = 10;
    int b = 20;
    
    cout << "Before Swap:" << endl;
    cout << "  Variable a: " << a << endl;
    cout << "  Variable b: " << b << endl;
    
    // Pass addresses of a and b
    swap(&a, &b);
    
    cout << "\nAfter Swap:" << endl;
    cout << "  Variable a: " << a << endl;
    cout << "  Variable b: " << b << endl;
    
    return 0;
}
```

**Important:**
- Use `&a` and `&b` to pass addresses (not just `a` and `b`)
- Without `&`, you'd pass copies of values (won't modify originals)

### Step 4: Add Memory Address Visualization

Enhance output to show memory addresses for better understanding.

```cpp
void displayState(const char* label, int a, int b) {
    cout << label << endl;
    cout << "  Variable a: " << a << " (Address: " << &a << ")" << endl;
    cout << "  Variable b: " << b << " (Address: " << &b << ")" << endl;
    cout << endl;
}

int main() {
    int a = 10;
    int b = 20;
    
    displayState("Before Swap:", a, b);
    
    swap(&a, &b);
    
    displayState("After Swap:", a, b);
    
    return 0;
}
```

### Step 5: Alternative - Swap Without Temporary Variable (Advanced)

For additional learning, implement swap using arithmetic operations (no temp variable).

```cpp
void swapNoTemp(int *x, int *y) {
    if (x != y) {  // Prevent issues if pointers are the same
        *x = *x + *y;
        *y = *x - *y;
        *x = *x - *y;
    }
}
```

**Note:** This approach has edge cases (overflow risk, requires same-type variables).

## Implementation Guidelines

### Recommended Structure

```cpp
#include <iostream>
using namespace std;

// Function prototype
void swap(int *x, int *y);
void displayValues(const char* label, int a, int b);

int main() {
    // Step 1: Declare and initialize variables
    int a = 10;
    int b = 20;
    
    // Step 2: Display initial state
    cout << "=== Pointer Swap Demonstration ===" << endl << endl;
    displayValues("Before Swap:", a, b);
    
    // Step 3: Call swap function with addresses
    cout << "Calling swap(&a, &b)..." << endl << endl;
    swap(&a, &b);
    
    // Step 4: Display final state
    displayValues("After Swap:", a, b);
    
    // Step 5: Verify swap
    cout << "Swap successful! Values exchanged." << endl;
    
    return 0;
}

// Function to swap two integers using pointers
void swap(int *x, int *y) {
    int temp = *x;
    *x = *y;
    *y = temp;
}

// Helper function to display values and addresses
void displayValues(const char* label, int a, int b) {
    cout << label << endl;
    cout << "  Variable a: " << a << " (Address: " << &a << ")" << endl;
    cout << "  Variable b: " << b << " (Address: " << &b << ")" << endl;
    cout << endl;
}
```

### Complexity Analysis

- **Time Complexity**: O(1) - Constant time for swap operation
  - Three assignment operations regardless of input size
  - Address dereferencing is O(1)
- **Space Complexity**: O(1) - Only uses one temporary variable
  - No dynamic memory allocation
  - Fixed number of variables regardless of input

### Common Mistakes to Avoid

1. **Forgetting the `&` operator when calling**
   ```cpp
   // Wrong
   swap(a, b);  // Passes copies, won't modify originals
   
   // Correct
   swap(&a, &b);  // Passes addresses, modifies originals
   ```

2. **Confusing pointer declaration with dereferencing**
   ```cpp
   int *ptr;    // Declaration: ptr is a pointer
   *ptr = 10;   // Dereferencing: assign 10 to the location ptr points to
   ```

3. **Not using temporary variable**
   ```cpp
   // Wrong - loses data
   *x = *y;
   *y = *x;  // Both now have the same value!
   
   // Correct - preserves data
   int temp = *x;
   *x = *y;
   *y = temp;
   ```

## Testing Your Implementation

### Manual Test Cases

Test with these scenarios:

1. **Same Values**: `a = 5, b = 5` (should still swap correctly)
2. **Negative Numbers**: `a = -10, b = -20`
3. **Mixed Signs**: `a = -15, b = 30`
4. **Zero Value**: `a = 0, b = 100`
5. **Large Values**: `a = 2147483647, b = -2147483648` (int limits)

---

**Good luck with your implementation!**
