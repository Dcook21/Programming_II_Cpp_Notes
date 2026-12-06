# Chapter 3: Expressions and Interactivity

[Back to index](README.md)

---

## Part 1: The `cin` Object

- **`cin`:** the standard input object, reads from the keyboard. Needs `<iostream>`.
- **`>>`:** the **stream extraction operator**, pulls data out of `cin` into a variable
- `cin` converts the input to match the variable's type
- **Prompt:** a message telling the user what to enter. Always `cout` a prompt before each `cin`.
- Multiple values: `cin >> height >> width;`. Separate them with spaces when typing. The first value goes to the first variable.

```cpp
#include <iostream>
using namespace std;

int main()
{
    int height, width;
    cout << "Enter the height and width: ";
    cin >> height >> width;
    cout << "Area: " << height * width << endl;
    return 0;
}
```

**Real life example:** A drive thru speaker. The prompt is "What can I get you?" and `cin` is taking the order.

---

## Part 2: Mathematical Expressions and Order of Operations

- **Expression:** a literal, a variable, or a math combination of them: `area = 2 * PI * radius;`

**Order of operations:**
1. Unary negation `-`
2. `*  /  %`, left to right
3. `+  -`, left to right

Parentheses override the order:

| Expression | Value |
|------------|-------|
| `2 + 2 * 2 - 2` | 4 |
| `(2 + 2) * 2 - 2` | 6 |
| `2 + 2 * (2 - 2)` | 2 |
| `(2 + 2) * (2 - 2)` | 0 |

**Associativity:** unary `-` goes right to left. In real C++, `* / % + -` go **left to right**. (One slide says "right to left" for these, but that is a typo on the slide.)

**Algebra in C++:**
- Multiplication needs `*`: area = lw becomes `area = l * w;`
- No exponent operator: area = s² becomes `area = pow(s, 2);` (needs `<cmath>`)
- Use parentheses to keep the order: `m = (y2 - y1) / (x2 - x1);`

**Real life example:** PEMDAS from math class.

---

## Part 3: Type Conversion

C++ does operations between operands of the **same type**. If they differ, it converts one.

**Type hierarchy (highest to lowest):** `long double`, `double`, `float`, `unsigned long`, `long`, `unsigned int`, `int`

- **Type coercion:** automatic conversion
- **Promotion:** converting to a higher type
- **Demotion:** converting to a lower type

**Coercion rules:**
1. `char`, `short`, and `unsigned short` are automatically promoted to `int`
2. With mixed types, the lower one is promoted to the higher one
3. With `=`, the right side is converted to the type of the variable on the left

**Trap to remember:** `int x = 7.9;` stores **7**. The decimal is chopped off (demotion).

**Real life example:** Mixing dollars and cents. You convert everything to the same unit before adding.

---

## Part 4: Overflow and Underflow

- **Overflow:** a value too **large** for the variable
- **Underflow:** a value too **small** for the variable
- The value "wraps around." Depending on the system, you might get a warning, a stop, or a silently wrong value.

**Real life example:** A car odometer rolling from 999999 back to 000000.

---

## Part 5: Type Casting

- **Type cast:** a manual type conversion. Preferred style: `static_cast<type>(value)`

```cpp
#include <iostream>
using namespace std;

int main()
{
    int y1 = 1, y2 = 4, x1 = 1, x2 = 3;
    double m = static_cast<double>(y2 - y1) / (x2 - x1);
    char ch = 'C';
    cout << m << endl;                                       // 1.5
    cout << ch << " is " << static_cast<int>(ch) << endl;    // C is 67
    return 0;
}
```

Older styles still work: **C style** `(int)ch` and **prestandard** `int(ch)`. `static_cast` is preferred.

**Trap to remember:** Without the cast, `3 / 2` is integer division and gives 1, not 1.5.

---

## Part 6: Multiple and Combined Assignment

- **Multiple assignment:** `x = y = z = 5;` works right to left: `x = (y = (z = 5));`
- **Combined assignment:** shorthand

| Operator | Example | Same as |
|----------|---------|---------|
| `+=` | `x += 5;` | `x = x + 5;` |
| `-=` | `y -= 2;` | `y = y - 2;` |
| `*=` | `z *= 10;` | `z = z * 10;` |
| `/=` | `a /= b;` | `a = a / b;` |
| `%=` | `c %= 3;` | `c = c % 3;` |

---

## Part 7: Formatting Output

Needs `#include <iomanip>`. **Stream manipulators** control how output looks.

| Manipulator | Effect | Lasts |
|-------------|--------|-------|
| `setw(x)` | Prints in a field at least x spaces wide | **Next value only** |
| `fixed` | Decimal notation for floating point | Until changed |
| `setprecision(x)` | With `fixed`: x digits after the decimal. Without: x significant digits | Until changed |
| `showpoint` | Always show the decimal point | Until changed |
| `left` / `right` | Justify text in the field | Until changed |

```cpp
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
    double price = 4.5;
    cout << fixed << setprecision(2) << setw(8) << price << endl;   // "    4.50"
    return 0;
}
```

**Real life example:** Lining up prices on a receipt so every number has 2 decimals.

---

## Part 8: Characters and `string` Input

- `cin >> name;` skips leading whitespace and **stops at the first space**
- **`getline(cin, name);`** reads the whole line, spaces included
- **`cin.get(ch);`** reads the next single character, **even whitespace**
- **`cin.ignore();`** skips the next character. `cin.ignore(10, '\n');` skips up to 10 characters or until a newline.

**Trap to remember:** Mixing `cin >>` and `getline` causes skipped input, because `cin >>` leaves the Enter key (`\n`) in the buffer. Put `cin.ignore();` before the `getline`.

```cpp
#include <iostream>
#include <string>
using namespace std;

int main()
{
    int age;
    string name;
    cout << "Age: ";
    cin >> age;
    cin.ignore();
    cout << "Full name: ";
    getline(cin, name);
    cout << name << " is " << age << endl;
    return 0;
}
```

**`string` member functions:**
- `state.length()` gives the number of characters
- `+` joins strings, and `+=` adds onto the end: `greeting1 += name2;`

---

## Part 9: Math Library Functions

`#include <cmath>`. They take and return `double`.

| Function | Meaning |
|----------|---------|
| `pow(x, y)` | x to the power y |
| `sqrt(x)` | square root |
| `sin`, `cos`, `tan` | trig |
| `log(x)` | natural log |
| `abs(x)` | absolute value (int version in `<cstdlib>`) |

---

## Part 10: Random Numbers

**Old way (`<cstdlib>`):**
- `rand()` returns a random int from 0 up to a large number. Same sequence every run unless seeded.
- `srand(x)` seeds the generator. Often `srand(time(0));` with `<ctime>`.

**Modern way (`<random>`):**
1. A **random number engine** makes random bits
2. A **distribution** shapes them into numbers in a range

```cpp
#include <iostream>
#include <random>
using namespace std;

int main()
{
    random_device myEngine;
    uniform_int_distribution<int> randomInt(1, 6);
    int die = randomInt(myEngine);
    cout << "You rolled " << die << endl;
    return 0;
}
```

**Uses:** games, simulations, statistics, encryption.

**Real life example:** The engine is shuffling the deck, and the distribution is drawing a card from the range you want.

---

## Part 11: Hand Tracing

- **Hand trace:** pretend you are the computer. Step through each statement and write down every variable's value in a **trace table**.
- Great for finding logic and math errors.

---

## Part 12: Case Study (General Crates)

Shows how to plan before coding:
1. **Hierarchy chart:** Get Dimensions, then Calculate, then Display
2. **Pseudocode:** plain English steps
3. **Formulas:** volume = length x width x height, cost = volume x 0.23, charge = volume x 0.5, profit = charge minus cost
4. Write the program from the plan
