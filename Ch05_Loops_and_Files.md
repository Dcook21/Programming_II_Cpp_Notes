# Chapter 5: Loops and Files

[Back to index](README.md)

---

## Part 1: Increment and Decrement

- **`++`** adds 1: `val++;` is `val = val + 1;`
- **`--`** subtracts 1: `val--;` is `val = val - 1;`
- **Prefix** (`++val`): change first, then use the value
- **Postfix** (`val++`): use the value first, then change it

```cpp
#include <iostream>
using namespace std;

int main()
{
    int num, val = 12;
    cout << val++ << endl;   // prints 12, val is now 13
    cout << ++val << endl;   // val becomes 14, prints 14
    num = --val;             // val becomes 13, num = 13
    num = val--;             // num = 13, then val becomes 12
    cout << num << " " << val << endl;   // 13 12
    return 0;
}
```

**Trap to remember:** `++` must be used on a variable. `(num1 + num2)++` is an error.

**Real life example:** Prefix is "add the point, then read the score." Postfix is "read the score, then add the point."

---

## Part 2: The `while` Loop

**Definition:** a **loop** repeats statements. `while` repeats as long as its expression is true. It is a **pretest loop**: it checks before each run, so it may run **zero times**.

```cpp
#include <iostream>
using namespace std;

int main()
{
    int number = 1;
    while (number <= 5)
    {
        cout << "Hello" << endl;
        number++;
    }
    return 0;
}
```

**Infinite loop:** a loop that never stops because nothing makes the expression false. Removing `number++;` above would make it infinite.

**Real life example:** "While the plate has food, keep eating."

---

## Part 3: Input Validation with `while`

Read the input; while it is invalid, show an error and read again.

```cpp
#include <iostream>
using namespace std;

int main()
{
    int number;
    cout << "Enter a number less than 10: ";
    cin >> number;
    while (number >= 10)
    {
        cout << "Invalid entry! Enter a number less than 10: ";
        cin >> number;
    }
    cout << "You entered " << number << endl;
    return 0;
}
```

---

## Part 4: Counters

**Definition:** a variable that goes up or down each time the loop runs. It can control the loop (the **loop control variable**). It must be initialized before the loop.

---

## Part 5: The `do-while` Loop

**Definition:** a **posttest loop**. It runs the body first, then checks. It **always runs at least once**. Note the **semicolon** after `while (expression);`

```cpp
#include <iostream>
using namespace std;

int main()
{
    int x = 1;
    do
    {
        cout << x << endl;     // prints 1 once, even though x < 0 is false
    } while (x < 0);
    return 0;
}
```

**Best use:** menus, so the user comes back to the menu after each choice.

**Real life example:** Tasting the soup first, then deciding if it needs more salt.

---

## Part 6: The `for` Loop

**Definition:** a pretest loop built for counting: `for (initialization; test; update)`

**How it runs:**
1. Initialization runs once
2. Check the test. If false, stop.
3. Run the body
4. Run the update, then go back to step 2

```cpp
#include <iostream>
using namespace std;

int main()
{
    for (int count = 1; count <= 5; count++)
        cout << "Hello" << endl;
    return 0;
}
```

**Variations:**
- Multiple statements with commas: `for (x = 1, y = 1; x <= 5; x++, y++)`
- Skip the initialization if it is already done: `for (; num <= 10; num++)`
- A variable declared in the initialization only exists inside the loop

**Trap to remember:** No semicolon after the `)`. `for (...);` makes an empty loop.

---

## Part 7: Running Totals and Sentinels

- **Running total:** a sum built up over each loop pass
- **Accumulator:** the variable that holds the running total (start it at 0)
- **Sentinel:** a special value that means "end of data," like -999 for test scores. Used when the user does not know how many values there are.

```cpp
#include <iostream>
using namespace std;

int main()
{
    int points, total = 0;
    cout << "Enter points (-1 to stop): ";
    cin >> points;
    while (points != -1)
    {
        total += points;
        cin >> points;
    }
    cout << "Total: " << total << endl;
    return 0;
}
```

**Real life example:** A cashier adding up items (accumulator) until you say "that's all" (sentinel).

---

## Part 8: Which Loop to Use

| Loop | Type | Best for |
|------|------|----------|
| `while` | pretest | Input validation, sentinel lists |
| `do-while` | posttest, runs at least once | Repeating a menu |
| `for` | pretest | Known number of repetitions |

---

## Part 9: Nested Loops

**Definition:** a loop inside another loop.
- The **inner** loop runs all of its repetitions for **each** repetition of the outer loop
- Total inner repetitions = outer count x inner count

```cpp
#include <iostream>
using namespace std;

int main()
{
    for (int row = 1; row <= 3; row++)          // outer
    {
        for (int col = 1; col <= 3; col++)      // inner
            cout << row * col << " ";
        cout << endl;
    }
    return 0;
}
```

**Real life example:** A clock. The minute hand goes all the way around for every one move of the hour hand.

---

## Part 10: Files

Files keep data **between program runs**. Steps: **open, use, close**.

- `#include <fstream>`
- **`ifstream`:** input from a file
- **`ofstream`:** output to a file (creates the file, and **erases** an existing one)
- **`fstream`:** both

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    ofstream outFile;
    outFile.open("numbers.txt");
    for (int i = 1; i <= 3; i++)
        outFile << i << endl;
    outFile.close();

    ifstream inFile;
    int number;
    inFile.open("numbers.txt");
    if (!inFile)
    {
        cout << "File open failure!" << endl;
        return 1;
    }
    while (inFile >> number)        // stops when nothing more can be read
        cout << number << endl;
    inFile.close();
    return 0;
}
```

**Key points:**
- An input file **must already exist** to open it
- Test for failure with `if (!inFile)` or `inFile.fail()`
- `>>` returns false when nothing is read, so `while (inFile >> number)` reads the whole file
- **Always close files**, because buffered output might not be written yet and there is a limit on open files
- Since C++11, `open` takes a `string` filename. Older C++ needs `filename.c_str()`, which converts a `string` to a C-string.

**Real life example:** A notebook. Open it, read or write, then close it so nothing falls out.

---

## Part 11: `break` and `continue`

- **`break`:** exits the loop right away. In a nested loop, it only exits the **inner** loop.
- **`continue`:** skips to the next repetition (in a `for` loop, the update still runs)
- Use both sparingly, because they make code harder to follow
