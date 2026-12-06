# Chapter 6: Functions

[Back to index](README.md)

---

## Part 1: Modular Programming

- **Modular programming:** breaking a program into smaller, manageable **functions** (modules)
- **Function:** a collection of statements that performs a task
- **Why:** easier to write, read, fix, and reuse

**Real life example:** A restaurant kitchen with stations: one person on grill, one on fries, one on drinks, instead of one person doing everything.

---

## Part 2: Function Definition and Call

**Function definition** parts:
1. **Return type:** the type of value it sends back (`void` if nothing)
2. **Name:** same naming rules as variables
3. **Parameter list:** variables that receive the values passed in
4. **Body:** the statements in `{ }`

The first line (like `int main()`) is the **function header**.

**Function call:** the statement that makes the function run: `printHeading();`. After the function finishes, the program goes back to where it was called.

---

## Part 3: Function Prototypes

The compiler must know a function's **name, return type, number of parameters, and parameter types** before it is called. Two ways:
1. Put the whole definition above the function that calls it, or
2. Use a **prototype (function declaration):** the header with a semicolon and no body

**Layout in my style:** includes, `using namespace std;`, prototype above `main`, definition below `main`.

```cpp
#include <iostream>
using namespace std;

void printHeading();                 // prototype

int main()
{
    printHeading();                  // call
    return 0;
}

void printHeading()                  // definition
{
    cout << "Monthly Sales" << endl;
}
```

**Trap to remember:** Calling a function with no prototype or definition above it is a **compiler error**.

**Real life example:** A prototype is a table of contents. It tells the reader a chapter exists before they get to it.

---

## Part 4: Arguments and Parameters

- **Argument (actual parameter):** the value passed in the call
- **Parameter (formal parameter):** the variable in the function that receives it
- The prototype lists the **types**, the header lists **types and names**

```cpp
#include <iostream>
using namespace std;

void evenOrOdd(int);                 // prototype

int main()
{
    int val = 5;
    evenOrOdd(val);                  // val is the argument
    return 0;
}

void evenOrOdd(int num)              // num is the parameter
{
    if (num % 2 == 0)
        cout << num << " is even." << endl;
    else
        cout << num << " is odd." << endl;
}
```

**Notes:**
- A parameter's scope is its own function
- With multiple arguments, the count must match, and they fill parameters **in order**
- Arguments get promoted or demoted to match the parameter types

---

## Part 5: Pass by Value

**Definition:** the argument's value is **copied** into the parameter. Changing the parameter does **not** change the original.

**Real life example:** Handing someone a photocopy. They can write all over it, and your original is fine.

---

## Part 6: The `return` Statement and Value Returning Functions

- `return` ends the function right away. Anything after it does not run.
- A `void` function with no `return` ends at its last `}`
- A **value returning function** sends a value back to the caller. The caller should store it, print it, or use it in an expression.

```cpp
#include <iostream>
using namespace std;

int sum(int, int);
bool isEven(int);

int main()
{
    int total = sum(20, 40);
    cout << "Total: " << total << endl;
    if (isEven(total))
        cout << "It is even." << endl;
    return 0;
}

int sum(int num1, int num2)
{
    return num1 + num2;
}

bool isEven(int number)
{
    return number % 2 == 0;
}
```

**Real life example:** Asking a cashier for change. You give them money (arguments), and they hand back the change (return value).

---

## Part 7: Local and Global Variables

- **Local variable:** defined inside a function, and only visible there. Other functions can have their own variable with the same name.
- **Lifetime:** local variables are created when the function starts and **destroyed when it ends**, so their values are lost between calls
- **Global variable:** defined outside all functions, visible from that point to the end of the file. **Avoid them**, because they make debugging hard.
- **Global constant:** fine to use for values that never change
- Local variables are **not** automatically initialized. Global (non constant) variables are initialized to 0.

**Real life example:** A local variable is a sticky note on your own desk. A global variable is a whiteboard anyone in the office can erase.

---

## Part 8: Static Local Variables

**Definition:** a local variable that **keeps its value between calls**. It is initialized only the first time the function runs (default 0).

```cpp
#include <iostream>
using namespace std;

void showStatic();

int main()
{
    for (int i = 0; i < 3; i++)
        showStatic();
    return 0;
}

void showStatic()
{
    static int calls = 0;
    calls++;
    cout << "Called " << calls << " times" << endl;   // 1, 2, 3
}
```

**Real life example:** A tally counter in your pocket. It remembers the count every time you take it out.

---

## Part 9: Default Arguments

**Definition:** a value used automatically when an argument is left out of the call. It goes in the **prototype**.

```cpp
#include <iostream>
using namespace std;

int getSum(int, int = 0, int = 0);

int main()
{
    cout << getSum(5) << endl;          // 5
    cout << getSum(5, 10) << endl;      // 15
    cout << getSum(5, 10, 20) << endl;  // 35
    return 0;
}

int getSum(int a, int b, int c)
{
    return a + b + c;
}
```

**Rules:**
- Parameters **without** defaults come first: `int getSum(int, int = 0, int);` is **not allowed**
- If you leave out an argument, leave out all the ones after it: `getSum(num1, , num3);` is **not allowed**

---

## Part 10: Pass by Reference

- **Reference variable:** an **alias** (another name) for a variable, written with `&`
- The function works on the **original** variable, not a copy, so it can change it. It is also a way to "return" more than one value.

```cpp
#include <iostream>
using namespace std;

void getDimensions(int&, int&);

int main()
{
    int length, width;
    getDimensions(length, width);
    cout << "Area: " << length * width << endl;
    return 0;
}

void getDimensions(int& len, int& wid)
{
    cout << "Enter length and width: ";
    cin >> len >> wid;
}
```

**Rules:**
- `&` goes in **both** the prototype and the header
- The argument must be a **variable**, not a constant or expression
- Only use it when the function should change the argument

**Real life example:** Handing someone your actual notebook. Whatever they write, you see.

---

## Part 11: Function Overloading

**Definition:** functions with the **same name** but **different parameter lists**. The compiler picks the one that matches the arguments.

```cpp
#include <iostream>
using namespace std;

int square(int);
double square(double);

int main()
{
    cout << square(4) << endl;      // calls the int version: 16
    cout << square(2.5) << endl;    // calls the double version: 6.25
    return 0;
}

int square(int n)
{
    return n * n;
}

double square(double n)
{
    return n * n;
}
```

**Trap to remember:** A different **return type alone** is not enough to overload. The parameter lists must differ.

---

## Part 12: `exit()`, Stubs, and Drivers

- **`exit(code)`:** ends the whole program from any function. Needs `<cstdlib>`. Use `EXIT_SUCCESS` or `EXIT_FAILURE`. Usually for abnormal endings.
- **Stub:** a dummy function used in place of the real one, usually just printing "I was called." Used for testing the program's design.
- **Driver:** a function that tests another function by calling it with different arguments and checking the results.

**Real life example:** A stub is a cardboard cutout standing in for an actor during rehearsal. A driver is the director running a scene over and over to test it.
