# Chapter 4: Making Decisions

[Back to index](README.md)

---

## Part 1: Relational Operators

**Definition:** operators that compare two values. The result is a **Boolean** (true or false), stored as **1 for true, 0 for false**.

| Operator | Meaning |
|----------|---------|
| `>` | greater than |
| `<` | less than |
| `>=` | greater than or equal to |
| `<=` | less than or equal to |
| `==` | equal to |
| `!=` | not equal to |

If x is 10: `x == 10` is true, `x != 8` is true, `x == 8` is false. You can store the result: `result = x <= y;`

**Trap to remember:** `=` assigns, `==` compares. `if (x = 5)` sets x to 5 and is always true.

**Real life example:** Comparing two prices to see which is cheaper.

---

## Part 2: The `if` Statement

**Definition:** runs a statement only if an expression is true, otherwise skips it.

```cpp
#include <iostream>
using namespace std;

int main()
{
    int score;
    cout << "Enter your score: ";
    cin >> score;
    if (score > 90)
    {
        cout << "You got an A!" << endl;
        cout << "Good job!" << endl;
    }
    return 0;
}
```

**Rules:**
- **No `;`** right after `if (expression)`
- Use `{ }` to make a **block** when running more than one statement
- 0 is false, any other value is true
- Be careful comparing `float`/`double` with `==` because of tiny rounding errors

**Real life example:** "If it is raining, take an umbrella."

---

## Part 3: `if/else`

**Definition:** two paths. If the expression is true, run the first; otherwise, run the second.

```cpp
#include <iostream>
using namespace std;

int main()
{
    int number;
    cout << "Enter a number: ";
    cin >> number;
    if (number % 2 == 0)
        cout << number << " is even." << endl;
    else
        cout << number << " is odd." << endl;
    return 0;
}
```

**Real life example:** If the store is open, go in; else, go home.

---

## Part 4: Nested `if` and `if/else if`

- **Nested if:** an `if` inside another `if`, to test more than one condition. Indent it so it is readable.
- **`if/else if`:** tests conditions one after another until one is true. It is usually simpler than nesting.
- **Trailing `else`:** optional final `else` that catches anything that did not match, which is great for catching errors

```cpp
#include <iostream>
using namespace std;

int main()
{
    int testScore;
    cout << "Enter your test score: ";
    cin >> testScore;
    if (testScore < 0 || testScore > 100)
        cout << "Invalid score." << endl;
    else if (testScore >= 90)
        cout << "A" << endl;
    else if (testScore >= 80)
        cout << "B" << endl;
    else if (testScore >= 70)
        cout << "C" << endl;
    else
        cout << "F" << endl;
    return 0;
}
```

**Real life example:** "If it's raining, take an umbrella; else if it's windy, take a hat; else take sunglasses."

---

## Part 5: `if` with Initialization (C++17)

The `if` can set up a variable first, then test it. The variable only exists inside that `if/else`.

```cpp
#include <iostream>
#include <string>
using namespace std;

int main()
{
    const int MIN_LENGTH = 8;
    string password = "abc123";
    if (int len = password.length(); len < MIN_LENGTH)
        cout << "Your password is too short." << endl;
    else
        cout << "Your password has " << len << " characters." << endl;
    return 0;
}
```

---

## Part 6: Flags

**Definition:** a variable that signals whether a condition exists, usually a `bool` (or an int where 0 is false, nonzero is true). Give it a starting value before using it.

**Real life example:** The little flag on a mailbox. Up means there is mail.

---

## Part 7: Logical Operators

| Operator | Meaning | True when |
|----------|---------|-----------|
| `&&` | AND | **both** sides are true |
| `\|\|` | OR | **either** side is true |
| `!` | NOT | flips true to false and false to true |

With `int x = 12, y = 5, z = -4;`:

| Expression | Result |
|------------|--------|
| `(x > y) && (y > z)` | true |
| `(x > y) && (z > y)` | false |
| `(x <= z) \|\| (y == z)` | false |
| `(x <= z) \|\| (y != z)` | true |
| `!(x >= z)` | false |

- **Precedence:** `!` first, then `&&`, then `||`
- **Short circuit evaluation:** if the left side already decides the answer, the right side is **not** evaluated (false `&&` anything is false, true `||` anything is true)

**Ranges:**
- Inside: `if (grade >= 0 && grade <= 100)`
- Outside: `if (grade < 0 || grade > 100)`

**Trap to remember:** `if (0 <= grade <= 100)` **does not work** in C++. Use `&&`.

**Real life example:** AND is "I need my ID **and** my ticket to get in." OR is "I can pay with cash **or** card."

---

## Part 8: Menus and Input Validation

- **Menu driven program:** the user picks from a list of choices, and the program does that action (built with `if/else if` or `switch`)
- **Input validation:** checking input before using it, because bad input gives bad output. Check the range, reasonableness, valid menu choice, and divide by zero.

---

## Part 9: Comparing Characters and Strings

- Characters are compared by their **ASCII codes**: `'A'` is 65 and `'B'` is 66, so `'A' < 'B'`. `'1'` (49) < `'2'` (50).
- Lowercase letters have **higher** codes than uppercase, so `'a' > 'Z'`
- `string` objects compare character by character the same way:

```cpp
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string name1 = "Mary";
    string name2 = "Mark";
    cout << (name1 > name2) << endl;          // 1: 'y' comes after 'k'
    cout << (name1 < "Mary Jane") << endl;    // 1: shorter matching string is smaller
    return 0;
}
```

**Real life example:** Alphabetizing names in a phone's contacts.

---

## Part 10: The Conditional Operator `? :`

**Definition:** a short if/else in one expression: `expr1 ? expr2 : expr3`
- If expr1 is true, the value is expr2; otherwise it is expr3

```cpp
#include <iostream>
using namespace std;

int main()
{
    int hours = 3;
    int billed = hours < 5 ? 5 : hours;     // minimum charge of 5 hours
    cout << "Billed hours: " << billed << endl;
    return 0;
}
```

Parentheses may be needed because of precedence.

---

## Part 11: The `switch` Statement

**Definition:** picks among several choices based on an **integer** value.

**Rules:**
1. The expression must be an integer (or `char`, which is an integer)
2. Each `case` value must be a **constant** and **unique**
3. `default` is optional but recommended
4. **`break`** exits the switch. Without it, the program **falls through** into the next case.

```cpp
#include <iostream>
using namespace std;

int main()
{
    char choice;
    cout << "Enter A, B, or C: ";
    cin >> choice;
    switch (choice)
    {
        case 'A':
        case 'a': cout << "You picked A" << endl;
                  break;
        case 'B': cout << "You picked B" << endl;
                  break;
        case 'C': cout << "You picked C" << endl;
                  break;
        default:  cout << "Invalid choice" << endl;
    }
    return 0;
}
```

`switch` also supports initialization (C++17): `switch (int value = abs(number); value)`

**Trap to remember:** A missing `break` runs every case below the match.

**Real life example:** An elevator. Press a floor number and it goes straight to that floor.

---

## Part 12: Blocks and Scope

- A variable's **scope** is from where it is defined to the end of its **block** `{ }`
- Variables in `{ }` have **local / block scope**
- An inner block can define a variable with the **same name** as an outer one. Inside, the outer one is hidden. It is legal but confusing, so avoid it.
