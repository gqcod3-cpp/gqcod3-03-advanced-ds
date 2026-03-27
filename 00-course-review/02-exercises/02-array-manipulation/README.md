# Exercise 02: Array Manipulation with Pointers

## Problem Statement

<p align="justify">
Design a program that manipulates arrays using pointer arithmetic to perform operations such as reversing, finding maximum/minimum values, and calculating the sum of elements. This exercise demonstrates how pointers can traverse arrays efficiently without using array indexing notation.
</p>

## Objective

<p align="justify">
Develop a program that:
</p>

1. Declares an integer array with a fixed size or dynamic allocation
2. Implements a function to reverse the array using only pointer arithmetic
3. Finds the maximum and minimum values in the array using pointers
4. Calculates the sum of all array elements via pointer traversal
5. Displays the original and modified arrays
6. Demonstrates pointer increment/decrement and pointer comparison

## Input Specifications

- **Input 1**: Integer array with predefined values or user input
- **Input 2**: Array size (number of elements)

### Constraints
- Array size must be between 1 and 1000 elements
- Array elements are integers within the range of `int` type
- All operations must use pointer arithmetic (no bracket notation `arr[i]`)
- Must use pointer comparison for loop termination
- Cannot use standard library functions for reverse, min, max, or sum

## Output Specifications

- **Output**: Comprehensive analysis showing:
  - Original array contents
  - Array after reversal
  - Maximum value and its memory address
  - Minimum value and its memory address
  - Sum of all elements
  - Demonstration of pointer arithmetic steps

## Example Test Cases

### Test Case 1: Basic Array Operations
**Input:**
```
Array: {5, 2, 8, 1, 9, 3}
Size: 6
```

**Output:**
```
=== Array Manipulation with Pointers ===

Original Array:
  [0] = 5 (Address: 0x7ffc1d18a700)
  [1] = 2 (Address: 0x7ffc1d18a704)
  [2] = 8 (Address: 0x7ffc1d18a708)
  [3] = 1 (Address: 0x7ffc1d18a70c)
  [4] = 9 (Address: 0x7ffc1d18a710)
  [5] = 3 (Address: 0x7ffc1d18a714)

==================================================
Operation 1: Reverse Array
==================================================
Reversed Array:
  [0] = 3 (Address: 0x7ffc1d18a700)
  [1] = 9 (Address: 0x7ffc1d18a704)
  [2] = 1 (Address: 0x7ffc1d18a708)
  [3] = 8 (Address: 0x7ffc1d18a70c)
  [4] = 2 (Address: 0x7ffc1d18a710)
  [5] = 5 (Address: 0x7ffc1d18a714)

==================================================
Operation 2: Find Maximum Value
==================================================
Maximum Value: 9
Location: 0x7ffc1d18a704 (Index 1 in reversed array)

==================================================
Operation 3: Find Minimum Value
==================================================
Minimum Value: 1
Location: 0x7ffc1d18a708 (Index 2 in reversed array)

==================================================
Operation 4: Calculate Sum
==================================================
Sum of all elements: 28
Average: 4.67

Pointer traversed 6 elements (24 bytes total)
```

**Explanation:**
- Original: [5, 2, 8, 1, 9, 3]
- Reversed: [3, 9, 1, 8, 2, 5]
- Maximum: 9 (same regardless of order)
- Minimum: 1 (same regardless of order)
- Sum: 5+2+8+1+9+3 = 28
- Each int is 4 bytes apart in memory

### Test Case 2: Negative Numbers and Zero
**Input:**
```
Array: {-5, 0, 12, -3, 7, -1}
Size: 6
```

**Output:**
```
=== Array Manipulation with Pointers ===

Original Array:
  [0] = -5 (Address: 0x7ffd8c2a9800)
  [1] = 0 (Address: 0x7ffd8c2a9804)
  [2] = 12 (Address: 0x7ffd8c2a9808)
  [3] = -3 (Address: 0x7ffd8c2a980c)
  [4] = 7 (Address: 0x7ffd8c2a9810)
  [5] = -1 (Address: 0x7ffd8c2a9814)

==================================================
Operation 1: Reverse Array
==================================================
Reversed Array:
  [0] = -1 (Address: 0x7ffd8c2a9800)
  [1] = 7 (Address: 0x7ffd8c2a9804)
  [2] = -3 (Address: 0x7ffd8c2a9808)
  [3] = 12 (Address: 0x7ffd8c2a980c)
  [4] = 0 (Address: 0x7ffd8c2a9810)
  [5] = -5 (Address: 0x7ffd8c2a9814)

==================================================
Operation 2: Find Maximum Value
==================================================
Maximum Value: 12
Location: 0x7ffd8c2a980c (Index 3 in reversed array)

==================================================
Operation 3: Find Minimum Value
==================================================
Minimum Value: -5
Location: 0x7ffd8c2a9814 (Index 5 in reversed array)

==================================================
Operation 4: Calculate Sum
==================================================
Sum of all elements: 10
Average: 1.67

Pointer traversed 6 elements (24 bytes total)
```

**Explanation:**
- Handles negative numbers correctly
- Zero is a valid element
- Min/Max correctly identify negative and positive extremes
- Sum: -5+0+12+(-3)+7+(-1) = 10

### Test Case 3: Single Element Array
**Input:**
```
Array: {42}
Size: 1
```

**Output:**
```
=== Array Manipulation with Pointers ===

Original Array:
  [0] = 42 (Address: 0x7ffe5c3b1900)

==================================================
Operation 1: Reverse Array
==================================================
Reversed Array:
  [0] = 42 (Address: 0x7ffe5c3b1900)
(Array with 1 element remains unchanged)

==================================================
Operation 2: Find Maximum Value
==================================================
Maximum Value: 42
Location: 0x7ffe5c3b1900 (Index 0)

==================================================
Operation 3: Find Minimum Value
==================================================
Minimum Value: 42
Location: 0x7ffe5c3b1900 (Index 0)

==================================================
Operation 4: Calculate Sum
==================================================
Sum of all elements: 42
Average: 42.00

Pointer traversed 1 element (4 bytes total)
```

**Explanation:**
- Edge case: single element
- Max = Min = Sum = the only element
- Reverse operation has no effect
- Demonstrates boundary condition handling

## Key Concepts

This exercise focuses on:

- **Pointer Arithmetic**: Using `ptr++`, `ptr--`, `ptr + n` to navigate arrays
- **Array-Pointer Relationship**: Understanding that array names decay to pointers
- **Pointer Comparison**: Using `ptr1 < ptr2` to control loops
- **Dereferencing in Loops**: Accessing values via `*ptr`
- **Memory Layout**: Seeing how array elements are contiguous in memory
- **In-Place Modification**: Reversing arrays without extra space (O(1) space)

## Approach & Hints

### Step 1: Understand Array-Pointer Relationship

Arrays and pointers are closely related in C++. An array name decays to a pointer to its first element.

```cpp
int arr[5] = {1, 2, 3, 4, 5};
int *ptr = arr;  // Equivalent to: int *ptr = &arr[0];

// These are equivalent:
arr[2]        // Bracket notation
*(arr + 2)    // Pointer arithmetic
*(ptr + 2)    // Using pointer variable
ptr[2]        // Pointers can use brackets too!
```

### Step 2: Reverse Array Using Two Pointers

Use two pointers: one starting at the beginning, one at the end. Swap elements and move pointers toward each other.

```cpp
// Helper function to swap two integers using pointers
void swap(int *x, int *y) {
    int temp = *x;
    *x = *y;
    *y = temp;
}

void reverseArray(int *arr, int size) {
    int *start = arr;           // Point to first element
    int *end = arr + size - 1;  // Point to last element
    
    while (start < end) {
        // Swap values at start and end using swap function
        swap(start, end);
        
        // Move pointers toward center
        start++;
        end--;
    }
}
```

**Key Points:**
- `arr + size - 1` points to the last element (not past-the-end)
- `start < end` ensures we stop when pointers meet
- Increment/decrement moves pointers by `sizeof(int)` bytes automatically
- Using a separate `swap` function makes the code more modular and reusable

### Step 3: Find Maximum Using Pointer Traversal

Traverse the array with a pointer, tracking the maximum value found.

```cpp
int findMax(int *arr, int size) {
    int *ptr = arr;
    int *end = arr + size;
    int max = *ptr;  // Initialize with first element
    
    while (ptr < end) {
        if (*ptr > max) {
            max = *ptr;
        }
        ptr++;  // Move to next element
    }
    
    return max;
}
```

**Alternative - Return Pointer to Max:**
```cpp
int* findMaxPointer(int *arr, int size) {
    int *ptr = arr;
    int *end = arr + size;
    int *maxPtr = ptr;
    
    while (ptr < end) {
        if (*ptr > *maxPtr) {
            maxPtr = ptr;
        }
        ptr++;
    }
    
    return maxPtr;  // Returns address of max element
}
```

### Step 4: Calculate Sum with Pointer

Accumulate sum by dereferencing the pointer at each step.

```cpp
int calculateSum(int *arr, int size) {
    int *ptr = arr;
    int *end = arr + size;
    int sum = 0;
    
    while (ptr < end) {
        sum += *ptr;
        ptr++;
    }
    
    return sum;
}
```

**Alternative - Using Pointer in For Loop:**
```cpp
int calculateSum(int *arr, int size) {
    int sum = 0;
    for (int *ptr = arr; ptr < arr + size; ptr++) {
        sum += *ptr;
    }
    return sum;
}
```

### Step 5: Display Array with Addresses

Show each element's value and memory address to visualize pointer arithmetic.

```cpp
void displayArray(int *arr, int size) {
    int *ptr = arr;
    int index = 0;
    
    while (ptr < arr + size) {
        cout << "  [" << index << "] = " << *ptr 
             << " (Address: " << ptr << ")" << endl;
        ptr++;
        index++;
    }
}
```

**Pointer Arithmetic Insight:**
- If `arr` is at address 0x1000, then:
  - `arr + 0` → 0x1000 (first element)
  - `arr + 1` → 0x1004 (second element, +4 bytes)
  - `arr + 2` → 0x1008 (third element, +8 bytes from start)

### Step 6: Find Minimum (Similar to Maximum)

```cpp
int findMin(int *arr, int size) {
    int *ptr = arr;
    int *end = arr + size;
    int min = *ptr;
    
    while (ptr < end) {
        if (*ptr < min) {
            min = *ptr;
        }
        ptr++;
    }
    
    return min;
}
```

## Implementation Guidelines

### Recommended Structure

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
void swap(int *x, int *y);
void displayArray(int *arr, int size, const char *label);
void reverseArray(int *arr, int size);
int* findMaxPointer(int *arr, int size);
int* findMinPointer(int *arr, int size);
int calculateSum(int *arr, int size);

int main() {
    // Step 1: Initialize array
    int arr[] = {5, 2, 8, 1, 9, 3};
    int size = sizeof(arr) / sizeof(arr[0]);
    
    cout << "=== Array Manipulation with Pointers ===" << endl << endl;
    
    // Step 2: Display original array
    displayArray(arr, size, "Original Array:");
    
    // Step 3: Reverse array
    cout << "\n================================================" << endl;
    cout << "Operation 1: Reverse Array" << endl;
    cout << "================================================" << endl;
    reverseArray(arr, size);
    displayArray(arr, size, "Reversed Array:");
    
    // Step 4: Find maximum
    cout << "\n================================================" << endl;
    cout << "Operation 2: Find Maximum Value" << endl;
    cout << "================================================" << endl;
    int *maxPtr = findMaxPointer(arr, size);
    cout << "Maximum Value: " << *maxPtr << endl;
    cout << "Location: " << maxPtr << endl;
    
    // Step 5: Find minimum
    cout << "\n================================================" << endl;
    cout << "Operation 3: Find Minimum Value" << endl;
    cout << "================================================" << endl;
    int *minPtr = findMinPointer(arr, size);
    cout << "Minimum Value: " << *minPtr << endl;
    cout << "Location: " << minPtr << endl;
    
    // Step 6: Calculate sum
    cout << "\n================================================" << endl;
    cout << "Operation 4: Calculate Sum" << endl;
    cout << "================================================" << endl;
    int sum = calculateSum(arr, size);
    cout << "Sum of all elements: " << sum << endl;
    cout << fixed << setprecision(2);
    cout << "Average: " << (double)sum / size << endl;
    
    return 0;
}

void displayArray(int *arr, int size, const char *label) {
    cout << label << endl;
    int *ptr = arr;
    int index = 0;
    
    while (ptr < arr + size) {
        cout << "  [" << index << "] = " << *ptr 
             << " (Address: " << ptr << ")" << endl;
        ptr++;
        index++;
    }
}

void swap(int *x, int *y) {
    int temp = *x;
    *x = *y;
    *y = temp;
}

void reverseArray(int *arr, int size) {
    int *start = arr;
    int *end = arr + size - 1;
    
    while (start < end) {
        swap(start, end);
        start++;
        end--;
    }
}

int* findMaxPointer(int *arr, int size) {
    int *ptr = arr;
    int *end = arr + size;
    int *maxPtr = ptr;
    
    while (ptr < end) {
        if (*ptr > *maxPtr) {
            maxPtr = ptr;
        }
        ptr++;
    }
    
    return maxPtr;
}

int* findMinPointer(int *arr, int size) {
    int *ptr = arr;
    int *end = arr + size;
    int *minPtr = ptr;
    
    while (ptr < end) {
        if (*ptr < *minPtr) {
            minPtr = ptr;
        }
        ptr++;
    }
    
    return minPtr;
}

int calculateSum(int *arr, int size) {
    int *ptr = arr;
    int *end = arr + size;
    int sum = 0;
    
    while (ptr < end) {
        sum += *ptr;
        ptr++;
    }
    
    return sum;
}
```

### Complexity Analysis

- **Reverse Array**:
  - Time Complexity: O(n/2) ≈ O(n) - Swap n/2 pairs
  - Space Complexity: O(1) - Only uses temporary variable
  
- **Find Maximum/Minimum**:
  - Time Complexity: O(n) - Single pass through array
  - Space Complexity: O(1) - Only uses pointer and max/min variable
  
- **Calculate Sum**:
  - Time Complexity: O(n) - Single pass through array
  - Space Complexity: O(1) - Only uses accumulator variable

- **Overall Program**:
  - Time Complexity: O(n) - Each operation is O(n), performed sequentially
  - Space Complexity: O(1) - All operations are in-place

### Common Mistakes to Avoid

1. **Off-by-One Errors in Pointer Arithmetic**
   ```cpp
   // Wrong - points past the last element
   int *end = arr + size;
   
   // Correct for accessing last element
   int *end = arr + size - 1;
   ```

2. **Forgetting to Dereference**
   ```cpp
   // Wrong - compares addresses, not values
   if (ptr > max)
   
   // Correct - compares values
   if (*ptr > max)
   ```

3. **Incorrect Loop Termination**
   ```cpp
   // Wrong - may access invalid memory
   while (ptr <= arr + size)
   
   // Correct - stops before past-the-end
   while (ptr < arr + size)
   ```

4. **Using Array Notation Instead of Pointers**
   ```cpp
   // Not allowed for this exercise
   if (arr[i] > max)
   
   // Must use pointer arithmetic
   if (*(ptr + i) > max)  // or if (*ptr > max) with ptr++
   ```

## Testing Your Implementation

### Manual Test Cases

Test with these scenarios:

1. **Even-sized array**: `{2, 4, 6, 8}`
2. **Odd-sized array**: `{1, 3, 5, 7, 9}`
3. **All same values**: `{5, 5, 5, 5}`
4. **Already sorted**: `{1, 2, 3, 4, 5}`
5. **Reverse sorted**: `{5, 4, 3, 2, 1}`
6. **Large array**: 100+ elements

---

**Good luck with your implementation!**
