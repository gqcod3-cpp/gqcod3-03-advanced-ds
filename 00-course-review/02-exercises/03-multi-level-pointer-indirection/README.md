# Exercise 03: Multi-level Pointer Indirection

## Problem Statement

<p align="justify">
Design a program that demonstrates dynamic memory allocation and multi-level pointer indirection (pointer to pointer) to create and manipulate a chain of integer values. The program should allocate memory at runtime, establish pointer chains with 2-3 levels of indirection, and properly deallocate memory to prevent leaks.
</p>

## Objective

<p align="justify">
Develop a program that:
</p>

1. Dynamically allocates memory for integer values using `new`
2. Creates pointer chains using single pointers (`int*`) and double pointers (`int**`)
3. Demonstrates triple pointer (`int***`) for advanced indirection
4. Traverses the pointer chain to access and modify values
5. Properly deallocates all dynamically allocated memory using `delete`
6. Shows memory addresses at each indirection level
7. Implements a function to modify values through pointer chains

## Input Specifications

- **Input 1**: Initial integer value for dynamic allocation
- **Input 2**: New value to update through pointer chain
- **Input 3**: Number of pointer chain levels (2 or 3)

### Constraints
- All memory must be dynamically allocated using `new`
- Must demonstrate at least double pointer (`int**`) usage
- All allocated memory must be freed before program termination
- Values must be within the range of `int` type
- Must check for allocation failures (nullptr checks)
- No memory leaks allowed (use proper `delete` for all `new`)

## Output Specifications

- **Output**: Comprehensive demonstration showing:
  - Memory allocation addresses for each pointer level
  - Value access through each indirection level
  - Pointer chain visualization with addresses
  - Value modifications through pointer chains
  - Memory deallocation confirmation
  - Memory usage statistics

## Example Test Cases

### Test Case 1: Double Pointer Chain (Two Levels)
**Input:**
```
Initial Value: 42
New Value: 100
Indirection Levels: 2
```

**Output:**
```
=== Dynamic Memory and Pointer Chains ===

==================================================
Step 1: Allocating Memory
==================================================
Allocated int at: 0x55a8c2a01eb0
Initial value stored: 42

==================================================
Step 2: Creating Pointer Chain (Level 2)
==================================================
Level 0 (Direct): value at 0x55a8c2a01eb0
Level 1 (Single*): pointer at 0x7ffc1d18a710 → 0x55a8c2a01eb0
Level 2 (Double**): pointer at 0x7ffc1d18a718 → 0x7ffc1d18a710

Pointer Chain Visualization:
  [value] ← [p] ← [pp]
     42      *      **

==================================================
Step 3: Accessing Value Through Pointer Chain
==================================================
Direct access (*p):           42
Single indirection (**pp):    42

Verification: Both methods access the same value ✓

==================================================
Step 4: Modifying Value Through Pointer Chain
==================================================
Before: **pp = 42
Executing: **pp = 100
After:  **pp = 100

Verification through direct pointer:
  *p = 100 ✓

==================================================
Step 5: Memory Deallocation
==================================================
Deallocating memory at: 0x55a8c2a01eb0
Memory successfully freed.

Memory Summary:
  Allocated: 4 bytes (1 int)
  Deallocated: 4 bytes
  Leaked: 0 bytes ✓
```

**Explanation:**
- `value` is dynamically allocated at heap address 0x55a8c2a01eb0
- `p` (on stack at 0x7ffc1d18a710) points to `value`
- `pp` (on stack at 0x7ffc1d18a718) points to `p`
- `**pp` dereferences twice: first to get `p`, then to get `value`
- Value modified from 42 to 100 through double pointer
- Memory properly deallocated with `delete`

### Test Case 2: Triple Pointer Chain (Three Levels)
**Input:**
```
Initial Value: 7
New Value: 777
Indirection Levels: 3
```

**Output:**
```
=== Dynamic Memory and Pointer Chains ===

==================================================
Step 1: Allocating Memory
==================================================
Allocated int at: 0x55f8a3b02ec0
Initial value stored: 7

==================================================
Step 2: Creating Pointer Chain (Level 3)
==================================================
Level 0 (Direct): value at 0x55f8a3b02ec0
Level 1 (Single*): pointer at 0x7ffd8c2a9800 → 0x55f8a3b02ec0
Level 2 (Double**): pointer at 0x7ffd8c2a9808 → 0x7ffd8c2a9800
Level 3 (Triple***): pointer at 0x7ffd8c2a9810 → 0x7ffd8c2a9808

Pointer Chain Visualization:
  [value] ← [p] ← [pp] ← [ppp]
     7       *      **      ***

==================================================
Step 3: Accessing Value Through Pointer Chain
==================================================
Direct access (*p):           7
Double indirection (**pp):    7
Triple indirection (***ppp):  7

Verification: All methods access the same value ✓

==================================================
Step 4: Modifying Value Through Pointer Chain
==================================================
Testing modification at each level:

Via *p:
  Before: 7
  After:  77

Via **pp:
  Before: 77
  After:  777

Via ***ppp:
  Before: 777
  After:  7777

Final value: 7777

==================================================
Step 5: Memory Deallocation
==================================================
Deallocating memory at: 0x55f8a3b02ec0
Memory successfully freed.

Memory Summary:
  Allocated: 4 bytes (1 int)
  Deallocated: 4 bytes
  Leaked: 0 bytes ✓
```

**Explanation:**
- Three levels of indirection demonstrate deep pointer chains
- Each level adds one dereference operation
- Value can be modified through any level of the chain
- All dereferences point to the same memory location
- Only the dynamically allocated value needs `delete`

### Test Case 3: Multiple Allocations with Pointer Array
**Input:**
```
Array Size: 3
Values: [10, 20, 30]
```

**Output:**
```
=== Dynamic Memory and Pointer Chains ===

==================================================
Step 1: Allocating Array of Pointers
==================================================
Allocated pointer array at: 0x7ffc5e3b1900

Allocating individual integers:
  arr[0] → Allocated int at 0x55a8c2a01eb0, value: 10
  arr[1] → Allocated int at 0x55a8c2a01ec0, value: 20
  arr[2] → Allocated int at 0x55a8c2a01ed0, value: 30

==================================================
Step 2: Creating Pointer to Pointer Array
==================================================
Pointer to array (int **ptr) at: 0x7ffc5e3b1908
  ptr → 0x7ffc5e3b1900 (array base address)

==================================================
Step 3: Accessing Values Through Pointer Array
==================================================
Using pointer arithmetic and double dereferencing:
  **(ptr + 0) = 10 (Address: 0x55a8c2a01eb0)
  **(ptr + 1) = 20 (Address: 0x55a8c2a01ec0)
  **(ptr + 2) = 30 (Address: 0x55a8c2a01ed0)

Sum through pointer chain: 60

==================================================
Step 4: Modifying Values
==================================================
Doubling all values through pointer chain:
  **(ptr + 0): 10 → 20
  **(ptr + 1): 20 → 40
  **(ptr + 2): 30 → 60

New sum: 120

==================================================
Step 5: Memory Deallocation
==================================================
Deallocating individual integers:
  Freed: 0x55a8c2a01eb0
  Freed: 0x55a8c2a01ec0
  Freed: 0x55a8c2a01ed0

Memory Summary:
  Allocated: 12 bytes (3 ints)
  Deallocated: 12 bytes
  Leaked: 0 bytes ✓
```

**Explanation:**
- Array of pointers demonstrates practical use of `int**`
- Each array element points to dynamically allocated int
- Double pointer accesses array elements
- Proper cleanup requires deleting each allocated int
- Demonstrates dynamic data structure foundation

## Key Concepts

This exercise focuses on:

- **Dynamic Memory Allocation**: Using `new` and `delete` operators
- **Heap vs Stack**: Understanding where different variables are stored
- **Double Pointers (`int**`)**: Pointers to pointers for indirect access
- **Triple Pointers (`int***`)**: Three levels of indirection
- **Memory Leaks**: Importance of matching every `new` with `delete`
- **Pointer Chain Traversal**: Following multiple levels of indirection
- **Address-of-Address**: Taking addresses of pointer variables
- **Nullptr Checks**: Verifying successful allocation

## Approach & Hints

### Step 1: Allocate Dynamic Memory

Use `new` to allocate memory on the heap and check for allocation success.

```cpp
int *p = new int;        // Allocate single int
*p = 42;                 // Store value

if (p == nullptr) {
    cout << "Allocation failed!" << endl;
    return 1;
}

cout << "Allocated at: " << p << endl;
cout << "Value: " << *p << endl;
```

**Key Points:**
- `new` returns a pointer to allocated memory
- Always check if allocation succeeded (modern C++ rarely returns nullptr though)
- Memory is on the heap, persists until explicitly freed

### Step 2: Create Double Pointer Chain

Create a pointer to the pointer to establish a two-level chain.

```cpp
int *p = new int(42);    // Allocate and initialize
int **pp = &p;           // pp points to p

// Accessing the value:
cout << "Via *p:   " << *p << endl;     // One dereference
cout << "Via **pp: " << **pp << endl;   // Two dereferences

// Both access the same value!
```

**Memory Layout:**
```
Heap:    [42] at 0x1000
         ↑
Stack:   [p: 0x1000] at 0x2000
         ↑
Stack:   [pp: 0x2000] at 0x3000
```

### Step 3: Create Triple Pointer Chain

Extend the chain to three levels for deeper understanding.

```cpp
int *p = new int(7);
int **pp = &p;
int ***ppp = &pp;

// Accessing through different levels:
cout << "*p:     " << *p << endl;       // Direct: 7
cout << "**pp:   " << **pp << endl;     // Double: 7
cout << "***ppp: " << ***ppp << endl;   // Triple: 7
```

**Visualization:**
```
***ppp → **pp → *p → [7]
  ↓       ↓      ↓
 ppp  →   pp →   p  → value
```

### Step 4: Modify Through Pointer Chain

Demonstrate that modifications work at any indirection level.

```cpp
int *p = new int(10);
int **pp = &p;

// Modify through double pointer
**pp = 20;

cout << "*p: " << *p << endl;      // Shows 20
cout << "**pp: " << **pp << endl;  // Shows 20

// Both refer to the same memory location!
```

### Step 5: Proper Memory Deallocation

Free dynamically allocated memory to prevent leaks.

```cpp
int *p = new int(42);
int **pp = &p;

// Do work...

// Only delete the dynamically allocated memory
delete p;      // Frees the int on the heap
p = nullptr;   // Good practice: avoid dangling pointer

// DON'T delete pp - it's a stack variable!
// pp goes out of scope automatically
```

**Critical Rules:**
- Only `delete` what you `new`
- Don't `delete` stack variables
- Set pointers to `nullptr` after deleting to avoid dangling pointers

### Step 6: Working with Pointer Arrays

Create arrays of pointers for more complex structures.

```cpp
// Array of 3 int pointers
int **arr = new int*[3];

// Allocate individual ints
for (int i = 0; i < 3; i++) {
    arr[i] = new int(i * 10);
}

// Access values
for (int i = 0; i < 3; i++) {
    cout << "arr[" << i << "] = " << *arr[i] << endl;
    // Or: cout << "arr[" << i << "] = " << *(*(arr + i)) << endl;
}

// Cleanup - free in reverse order
for (int i = 0; i < 3; i++) {
    delete arr[i];  // Free each int
}
delete[] arr;       // Free the pointer array
```

## Implementation Guidelines

### Recommended Structure

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

// Function prototypes
void demonstrateDoublePointer();
void demonstrateTriplePointer();
void demonstratePointerArray();
void displayMemoryInfo(void *addr, const char *label);

int main() {
    cout << "=== Dynamic Memory and Pointer Chains ===" << endl << endl;
    
    // Demonstrate different pointer chain levels
    demonstrateDoublePointer();
    cout << "\n" << string(50, '=') << "\n" << endl;
    demonstrateTriplePointer();
    cout << "\n" << string(50, '=') << "\n" << endl;
    demonstratePointerArray();
    
    return 0;
}

void demonstrateDoublePointer() {
    cout << "Double Pointer Demonstration" << endl;
    cout << string(50, '-') << endl;
    
    // Step 1: Allocate memory
    int *p = new int(42);
    cout << "Allocated int at: " << p << endl;
    cout << "Initial value: " << *p << endl << endl;
    
    // Step 2: Create double pointer
    int **pp = &p;
    cout << "Single pointer p at: " << &p << endl;
    cout << "Double pointer pp at: " << &pp << endl << endl;
    
    // Step 3: Access through chain
    cout << "Accessing value:" << endl;
    cout << "  *p:   " << *p << endl;
    cout << "  **pp: " << **pp << endl << endl;
    
    // Step 4: Modify through chain
    cout << "Modifying through **pp:" << endl;
    cout << "  Before: " << **pp << endl;
    **pp = 100;
    cout << "  After:  " << **pp << endl;
    cout << "  Via *p: " << *p << " (same value)" << endl << endl;
    
    // Step 5: Cleanup
    delete p;
    cout << "Memory deallocated successfully." << endl;
}

void demonstrateTriplePointer() {
    cout << "Triple Pointer Demonstration" << endl;
    cout << string(50, '-') << endl;
    
    // Allocate and create chain
    int *p = new int(7);
    int **pp = &p;
    int ***ppp = &pp;
    
    cout << "Created 3-level pointer chain:" << endl;
    cout << "  Value address:  " << p << endl;
    cout << "  *p address:     " << &p << endl;
    cout << "  **pp address:   " << &pp << endl;
    cout << "  ***ppp address: " << &ppp << endl << endl;
    
    // Access at each level
    cout << "Accessing through different levels:" << endl;
    cout << "  *p:     " << *p << endl;
    cout << "  **pp:   " << **pp << endl;
    cout << "  ***ppp: " << ***ppp << endl << endl;
    
    // Modify through triple pointer
    cout << "Modifying via ***ppp:" << endl;
    ***ppp = 777;
    cout << "  New value: " << ***ppp << endl;
    cout << "  Verified via *p: " << *p << endl << endl;
    
    // Cleanup
    delete p;
    cout << "Memory deallocated successfully." << endl;
}

void demonstratePointerArray() {
    cout << "Pointer Array Demonstration" << endl;
    cout << string(50, '-') << endl;
    
    const int SIZE = 3;
    int **arr = new int*[SIZE];
    
    // Allocate individual integers
    cout << "Allocating " << SIZE << " integers:" << endl;
    for (int i = 0; i < SIZE; i++) {
        arr[i] = new int((i + 1) * 10);
        cout << "  arr[" << i << "] at " << arr[i] 
             << ", value: " << *arr[i] << endl;
    }
    cout << endl;
    
    // Access through double pointer
    int **ptr = arr;
    cout << "Accessing via double pointer:" << endl;
    for (int i = 0; i < SIZE; i++) {
        cout << "  **(ptr + " << i << ") = " << **(ptr + i) << endl;
    }
    cout << endl;
    
    // Cleanup
    cout << "Deallocating memory:" << endl;
    for (int i = 0; i < SIZE; i++) {
        cout << "  Freed: " << arr[i] << endl;
        delete arr[i];
    }
    delete[] arr;
    cout << "\nAll memory deallocated successfully." << endl;
}

void displayMemoryInfo(void *addr, const char *label) {
    cout << label << ": " << addr << endl;
}
```

### Complexity Analysis

- **Memory Allocation**:
  - Time Complexity: O(1) per allocation
  - Space Complexity: O(n) where n is number of allocations
  
- **Pointer Chain Creation**:
  - Time Complexity: O(1) - Just address assignment
  - Space Complexity: O(k) where k is indirection level
  
- **Value Access/Modification**:
  - Time Complexity: O(k) where k is number of dereferences
  - Space Complexity: O(1) - No additional space needed

- **Memory Deallocation**:
  - Time Complexity: O(1) per deallocation
  - Must match each `new` with exactly one `delete`

### Common Mistakes to Avoid

1. **Memory Leaks - Forgetting to Delete**
   ```cpp
   // Wrong - memory leak
   int *p = new int(42);
   // ... use p ...
   // Forgot to delete!
   
   // Correct
   int *p = new int(42);
   // ... use p ...
   delete p;
   p = nullptr;
   ```

2. **Deleting Stack Variables**
   ```cpp
   int *p = new int(42);
   int **pp = &p;
   
   // Wrong - pp is on the stack!
   delete pp;  // ERROR!
   
   // Correct - only delete heap allocations
   delete p;
   ```

3. **Double Deletion**
   ```cpp
   int *p = new int(42);
   delete p;
   delete p;  // ERROR - double delete!
   
   // Correct - set to nullptr after delete
   delete p;
   p = nullptr;
   delete p;  // Safe - deleting nullptr is a no-op
   ```

4. **Using Wrong Delete Form**
   ```cpp
   // Wrong - array allocated but single delete
   int *arr = new int[10];
   delete arr;      // Should be delete[]!
   
   // Correct
   int *arr = new int[10];
   delete[] arr;    // Use delete[] for arrays
   ```

5. **Dangling Pointers**
   ```cpp
   int *p = new int(42);
   int **pp = &p;
   
   delete p;
   // p now dangles - points to freed memory
   
   cout << **pp;  // ERROR - dereferencing freed memory!
   
   // Correct - nullify after delete
   delete p;
   p = nullptr;
   // Now pp points to a nullptr (safer)
   ```

## Testing Your Implementation

### Manual Test Cases

Test with these scenarios:

1. **Single allocation**: One `int*`, verify proper cleanup
2. **Double pointer**: `int**` chain, modify through chain
3. **Triple pointer**: `int***` chain, access at each level
4. **Array of pointers**: Multiple allocations, iterate and cleanup
5. **Null pointer**: Test behavior with `nullptr` assignments
6. **Large allocations**: Allocate arrays of 1000+ elements

### Memory Leak Detection

Run with valgrind on Linux/Mac:
```bash
g++ -g program.cpp -o program
valgrind --leak-check=full ./program
```

Expected output should show:
```
All heap blocks were freed -- no leaks are possible
```

---

**Good luck with your implementation!**
