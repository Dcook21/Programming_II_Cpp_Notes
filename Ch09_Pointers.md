# Chapter 9: Pointers

[Back to index](README.md)

---

## Part 1: Addresses and the `&` Operator

- Every variable is stored at a unique **address** in memory
- The **address operator `&`** gets a variable's address (shown in hexadecimal)

```cpp
#include <iostream>
using namespace std;

int main()
{
    int num = -99;
    cout << "Value: " << num << endl;
    cout << "Address: " << &num << endl;   // something like 0x7ffd5c
    return 0;
}
```

**Real life example:** The variable is a house, the value is who lives inside, and the address is the house number on the street.

---

## Part 2: Pointer Variables

- **Pointer:** a variable that holds an **address**, so it "points" to another piece of data
- Defined with `*`: `int *intptr;` reads as "intptr can hold the address of an int"
- Spacing does not matter: `int *p`, `int * p`, and `int* p` are the same
- **`nullptr`** (C++11) means "points to nothing" (address 0). Initialize pointers with it.
- Arrays as parameters and reference variables work like pointers behind the scenes. Pointers are lower level, so **you** manage the address.

---

## Part 3: The Indirection Operator `*` (Dereferencing)

**Definition:** `*` in front of a pointer gives you the **value at the address** it holds.

```cpp
#include <iostream>
using namespace std;

int main()
{
    int x = 25;
    int *intptr = &x;          // intptr holds x's address
    cout << *intptr << endl;   // 25, the value at that address
    *intptr = 100;             // changes x through the pointer
    cout << x << endl;         // 100
    return 0;
}
```

**Trap to remember:** The `*` means two different things:
- In a **definition** (`int *p`) it means "p is a pointer"
- In a **statement** (`*p = 5`) it means "go to the address and use the value there"

**Real life example:** The pointer is a slip of paper with a locker number. `*` means walk to that locker and open it.

---

## Part 4: Arrays and Pointers

- An **array name is the starting address** of the array
- `vals[i]` is the same as `*(vals + i)`
- A pointer can be used like an array name: `valptr[1]`
- There is **no bounds checking** either way

| Access method | Example |
|---------------|---------|
| array name and `[]` | `vals[2] = 17;` |
| pointer and `[]` | `valptr[2] = 17;` |
| array name and arithmetic | `*(vals + 2) = 17;` |
| pointer and arithmetic | `*(valptr + 2) = 17;` |

```cpp
#include <iostream>
using namespace std;

int main()
{
    int vals[] = {4, 7, 11};
    int *valptr = vals;
    cout << *vals << endl;          // 4
    cout << valptr[1] << endl;      // 7
    cout << *(valptr + 2) << endl;  // 11, parentheses are required
    return 0;
}
```

---

## Part 5: Pointer Arithmetic

`valptr + 1` means the address **plus the size of one int**, which is the next element.

| Operation | Example |
|-----------|---------|
| `++`, `--` | `valptr++;` points at the next element |
| `+`, `-` with an int | `*(valptr + 2)` |
| `+=`, `-=` | `valptr += 2;` |
| pointer minus pointer | gives the number of elements between them |

**Real life example:** Moving down a row of mailboxes. "+1" means the next box, not the next inch.

---

## Part 6: Initializing and Comparing Pointers

- Initialize at definition: `int num, *numptr = &num;`
- Types must match: `int *ptr = &cost;` where cost is a `double` will **not** work
- Test for a null pointer with `if (!ptr)`
- `ptr1 == ptr2` compares **addresses**. `*ptr1 == *ptr2` compares the **values** they point to.

---

## Part 7: Pointers as Function Parameters

Works like a reference parameter, so the function can change the caller's variable.
- `*` on the parameter in the prototype and header
- `*` inside the body to dereference
- Pass the **address** with `&` in the call

```cpp
#include <iostream>
using namespace std;

void swapValues(int*, int*);

int main()
{
    int num1 = 2, num2 = -3;
    swapValues(&num1, &num2);
    cout << num1 << " " << num2 << endl;   // -3 2
    return 0;
}

void swapValues(int *x, int *y)
{
    int temp = *x;
    *x = *y;
    *y = temp;
}
```

---

## Part 8: `const` and Pointers

| Kind | Code | Can change the value? | Can point elsewhere? |
|------|------|----------------------|----------------------|
| **Pointer to constant** | `const int *ptr` | No | Yes |
| **Constant pointer** | `int * const ptr = &value;` | Yes | No |
| **Constant pointer to constant** | `const int * const ptr = &value;` | No | No |

- To store the address of a constant (like a `const double payRates[]` array), use a **pointer to const**: `void displayPayRates(const double *rates, int size)`

**How to read it:** read right to left. `int * const ptr` is "ptr is a constant pointer to an int."

**Real life example:** A pointer to constant is a museum visitor: they can walk to any exhibit but cannot touch it. A constant pointer is a security camera bolted in one spot.

---

## Part 9: Dynamic Memory Allocation

- **`new`** allocates memory **while the program runs** and returns its address
- **`delete`** frees it. **`delete []`** frees a dynamic array.
- Only `delete` memory that came from `new`
- `delete` on `nullptr` does nothing, so setting a pointer to `nullptr` after deleting is safe
- If there is not enough memory, the program ends (an exception, see Chapter 16)

```cpp
#include <iostream>
using namespace std;

int main()
{
    int size;
    cout << "How many days of sales? ";
    cin >> size;
    double *sales = new double[size];      // size picked at runtime
    for (int i = 0; i < size; i++)
        sales[i] = i * 100.0;              // or *(sales + i)
    for (int i = 0; i < size; i++)
        cout << sales[i] << " ";
    cout << endl;
    delete [] sales;
    sales = nullptr;
    return 0;
}
```

(One slide writes `*arrayptr[i] = i * i;`, but that is a typo. Correct is `arrayptr[i] = i * i;` or `*(arrayptr + i) = i * i;`.)

**Traps to remember:**
- Forgetting `delete` = **memory leak**
- Using `delete` instead of `delete []` on an array is wrong
- Using a pointer after `delete` = **dangling pointer**

**Real life example:** `new` is renting a storage unit, and `delete` is returning the key.

---

## Part 10: Returning Pointers from Functions

A function can return a pointer (`int* newNum();`), but **only** to:
- data passed in as an argument, or
- dynamically allocated memory

**Never return a pointer to a local variable.** It is destroyed when the function ends.

```cpp
#include <iostream>
using namespace std;

int* makeArray(int);

int main()
{
    int *nums = makeArray(3);
    for (int i = 0; i < 3; i++)
        cout << nums[i] << " ";    // 0 10 20
    cout << endl;
    delete [] nums;
    return 0;
}

int* makeArray(int size)
{
    int *arr = new int[size];      // survives after the function ends
    for (int i = 0; i < size; i++)
        arr[i] = i * 10;
    return arr;
}
```

---

## Part 11: Smart Pointers (C++11)

- **Smart pointers** delete their memory **automatically**, which prevents leaks
- Three types: `unique_ptr`, `shared_ptr`, `weak_ptr`. Needs `#include <memory>`.

```cpp
#include <iostream>
#include <memory>
using namespace std;

int main()
{
    unique_ptr<int> ptr(new int);   // points to an int
    *ptr = 99;
    cout << *ptr << endl;
    return 0;                       // memory freed automatically here
}
```

**Real life example:** A hotel key card that stops working on its own at checkout, so you never forget to turn it in.
