# Chapter 7: Arrays and Vectors

[Back to index](README.md)

---

## Part 1: What an Array Is

- **Array:** a variable that holds **multiple values of the same type** in **adjacent** memory locations
- In `int tests[5];`:
  - `int` is the element type
  - `tests` is the array name
  - `5` is the **size declarator** (number of elements)
- **Size in bytes** = number of elements x bytes per element (`int tests[5]` = 20 bytes with 4 byte ints)
- Use a named constant for the size: `const int SIZE = 5; int tests[SIZE];`

**Real life example:** An egg carton. One container, many slots, all holding the same kind of thing.

---

## Part 2: Accessing Elements

- Each element has a **subscript (index)** starting at **0**. The last is **n minus 1**.
- Elements work like normal variables: `tests[0] = 79;`, `cin >> tests[1];`
- The subscript can be any integer expression: `tests[i]`
- `cout << tests;` does **not** print the array (except char arrays). Print element by element.

```cpp
#include <iostream>
using namespace std;

int main()
{
    const int SIZE = 5;
    int numbers[SIZE];
    for (int count = 0; count < SIZE; count++)
        numbers[count] = 99;
    for (int count = 0; count < SIZE; count++)
        cout << numbers[count] << " ";
    cout << endl;
    return 0;
}
```

---

## Part 3: Initialization

- **Initialization list:** `int tests[5] = {79, 82, 91, 77, 84};` (cannot have more values than the size)
- **Partial initialization:** fewer values, and the rest are set to **0**
- **Implicit sizing:** `int quizzes[] = {12, 17, 15, 11};` makes a size 4 array
- **Default:** global arrays start at 0, local arrays hold **garbage**

---

## Part 4: No Bounds Checking and Off by One Errors

- C++ **does not check** that a subscript is valid. Writing past the end corrupts other memory, crashes the program, or causes strange bugs.
- **Off by one error:** a subscript one too high or low, usually from starting at 1 instead of 0

```cpp
#include <iostream>
using namespace std;

int main()
{
    const int SIZE = 100;
    int numbers[SIZE];

    // WRONG: count = 100 writes to numbers[100], which does not exist
    // for (int count = 1; count <= SIZE; count++)
    //     numbers[count] = 0;

    // RIGHT: 0 through 99
    for (int count = 0; count < SIZE; count++)
        numbers[count] = 0;
    cout << "All " << SIZE << " elements set to 0" << endl;
    return 0;
}
```

**Real life example:** Parking in space 101 of a 100 space lot. You end up in someone's yard.

---

## Part 5: Range Based `for` Loop (C++11)

**Definition:** a loop that runs once per element, copying each element into a **range variable**. No counter and no bounds worries.

`for (dataType rangeVariable : array)`

- To **change** the elements, make the range variable a **reference** with `&`
- Use a regular `for` loop when you need the subscript

```cpp
#include <iostream>
using namespace std;

int main()
{
    int numbers[5];
    for (int &val : numbers)        // & lets us change the elements
    {
        cout << "Enter an integer: ";
        cin >> val;
    }
    for (int val : numbers)         // copy is fine for reading
        cout << val << " ";
    cout << endl;
    return 0;
}
```

---

## Part 6: Processing Arrays

- `tests[i]++` adds 1 to the element. `tests[i++]` moves i instead.
- **Copying:** `newTests = tests;` does **not** work. Copy element by element.
- **Comparing:** compare element by element with a flag

```cpp
#include <iostream>
using namespace std;

int main()
{
    const int SIZE = 5;
    int numbers[SIZE] = {12, 45, 7, 89, 23};
    int highest = numbers[0], lowest = numbers[0];
    double sum = 0;
    for (int count = 0; count < SIZE; count++)
    {
        sum += numbers[count];
        if (numbers[count] > highest)
            highest = numbers[count];
        if (numbers[count] < lowest)
            lowest = numbers[count];
    }
    cout << "Average: " << sum / SIZE << endl;
    cout << "Highest: " << highest << " Lowest: " << lowest << endl;
    return 0;
}
```

- **Partially filled array:** make the array as big as the most data you expect, and use a **counter** to track how many slots are used

---

## Part 7: Structured Binding (C++17)

Unpacks an array into separate variables: `auto [score1, score2, score3] = testScores;`. It only works when the array's size is known in that function, not on an array parameter.

---

## Part 8: Parallel Arrays

**Definition:** two or more arrays with related data, connected by the **same subscript**. `id[i]`, `average[i]`, and `grade[i]` all belong to student i.

**Trap to remember:** If you sort one parallel array and not the others, the data gets mismatched. (Structs in Chapter 11 fix this.)

---

## Part 9: Arrays and Functions

- Pass just the name: `showScores(tests, SIZE);`
- Parameter uses empty `[ ]`: `void showScores(int [], int);`
- Arrays act like **reference parameters**. Changes inside the function change the original array.
- Use **`const`** to protect the array: `void showValues(const int nums[], int size)`

```cpp
#include <iostream>
using namespace std;

void showValues(const int[], int);

int main()
{
    const int SIZE = 4;
    int nums[SIZE] = {5, 10, 15, 20};
    showValues(nums, SIZE);
    return 0;
}

void showValues(const int nums[], int size)
{
    for (int index = 0; index < size; index++)
        cout << nums[index] << " ";
    cout << endl;
}
```

**Real life example:** Giving someone your home address (the array name) instead of building them a copy of the house.

---

## Part 10: Two Dimensional Arrays

- Like a spreadsheet table: `int exams[ROWS][COLS];` (first is **rows**, second is **columns**)
- Access with two subscripts: `exams[2][2] = 86;`
- Initialized row by row: `int exams[2][2] = { {84, 78}, {92, 97} };`
- As a parameter, the **column size is required**: `void showArray(const int [][COLS], int rows);`
- Use **nested loops**: the outer loop goes through rows, the inner loop through columns

```cpp
#include <iostream>
using namespace std;

const int COLS = 3;
void showArray(const int[][COLS], int);

int main()
{
    int table[2][COLS] = { {1, 2, 3}, {4, 5, 6} };
    showArray(table, 2);
    return 0;
}

void showArray(const int arr[][COLS], int rows)
{
    for (int r = 0; r < rows; r++)
    {
        for (int c = 0; c < COLS; c++)
            cout << arr[r][c] << " ";
        cout << endl;
    }
}
```

- Three or more dimensions are allowed (`short rectSolid[2][3][5];`). As parameters, give every size except the first.

**Real life example:** Theater seats with a row and a seat number.

---

## Part 11: The STL `vector`

**Definition:** a type from the Standard Template Library that works like an array but **grows automatically**. Needs `#include <vector>`.

| Code | Meaning |
|------|---------|
| `vector<int> scores;` | empty vector |
| `vector<int> scores(30);` | 30 elements |
| `vector<int> scores(30, 0);` | 30 elements, all 0 |
| `vector<int> finals(scores);` | copy of another vector |
| `vector<int> numbers {10, 20, 30};` | initialization list (C++11) |
| `scores.push_back(75);` | add to the end |
| `scores.pop_back();` | remove the last element |
| `scores.size()` | number of elements |
| `scores.clear();` | remove everything |
| `scores.empty()` | true if empty |
| `scores.at(i)` | element at i, **with** bounds checking |
| `scores.capacity()` | how many fit before it needs more memory |
| `scores.resize(n, val)` | change size to n, new elements = val |
| `vec1.swap(vec2)` | exchange contents |

(One slide lists `vec1.reverse()`, but vector has no `reverse` member. Use `reverse(vec.begin(), vec.end());` from `<algorithm>`.)

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main()
{
    vector<int> scores;
    scores.push_back(88);
    scores.push_back(95);
    scores.push_back(72);
    for (int s : scores)
        cout << s << " ";
    cout << endl << "Size: " << scores.size() << endl;
    return 0;
}
```

**Real life example:** An array is a fixed size egg carton. A vector is a shopping bag that stretches as you add items.
