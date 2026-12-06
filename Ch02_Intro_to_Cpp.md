# Chapter 2: Introduction to C++

[Back to index](README.md)

---

## Part 1: The Parts of a C++ Program

```cpp
// sample C++ program              <- comment
#include <iostream>                // preprocessor directive
using namespace std;               // which namespace to use

int main()                         // beginning of function named main
{                                  // beginning of block for main
    cout << "Hello, world!";       // output statement
    return 0;                      // send 0 to the operating system
}                                  // end of block for main
```

**Special characters:**

| Character | Name | Meaning |
|-----------|------|---------|
| `//` | Double slash | Start of a comment |
| `#` | Pound sign | Start of a preprocessor directive |
| `< >` | Brackets | Enclose a file name in `#include` |
| `( )` | Parentheses | Used when naming a function |
| `{ }` | Braces | Enclose a group of statements |
| `" "` | Quotation marks | Enclose a string of characters |
| `;` | Semicolon | End of a programming statement |

**Real life example:** A letter. The `#include` is grabbing your supplies, `main` is the body of the letter, and `return 0;` is signing it "all done."

---

## Part 2: `cout`, `endl`, and `\n`

- **`cout`:** displays output on the screen
- **`<<`:** the **stream insertion operator**, sends data to `cout`. You can chain it: `cout << "Hello " << "there!";`
- **`endl`:** a **manipulator** that starts a new line. No quotes around it, and the last letter is a lowercase L, not the number 1.
- **`\n`:** an **escape sequence** that also starts a new line. It goes **inside** the string.

```cpp
#include <iostream>
using namespace std;

int main()
{
    cout << "Programming is" << endl;
    cout << "fun!" << endl;
    return 0;
}
```
Output:
```
Programming is
fun!
```

**Trap to remember:** Two `cout` statements with no `endl` print on the **same line**.

---

## Part 3: `#include`

- Inserts the contents of another file into your program
- It is a **preprocessor directive**, not a C++ statement, so the compiler never sees the line itself
- **No semicolon** at the end

**Real life example:** Copying a page from another book into yours before you start reading.

---

## Part 4: Variables and Literals

- **Variable:** a storage location in memory with a name and a type. It must be **defined before it is used**: `int item;`
- **Literal:** a value written directly in the code
  - `12` is an integer literal
  - `"hello, there"` is a string literal
  - `'A'` is a character literal

**Real life example:** The variable is the jar. The literal is the actual cookie you put in it.

---

## Part 5: Identifiers

- **Identifier:** a name you make up for a variable, function, etc.
- You **cannot** use a C++ key word as an identifier
- Names should describe the purpose, like `itemsOrdered`

**Rules:**
1. First character must be a letter or underscore `_`
2. After that: letters, digits, or underscores
3. Uppercase and lowercase are **different** (`Total` and `total` are two names)

| Identifier | Valid? | Why |
|------------|--------|-----|
| `totalSales` | Yes | |
| `total_Sales` | Yes | |
| `total.Sales` | No | cannot contain `.` |
| `4thQtrSales` | No | cannot start with a digit |
| `totalSale$` | No | cannot contain `$` |

---

## Part 6: Integer Data Types

- Hold whole numbers like 12, 7, and -99
- Types include `short`, `int`, `long`, `long long`, and `unsigned` versions (unsigned = no negatives)
- Same type can be defined on one line: `int length, width;`. Different types need separate definitions.

**Integer literal rules:**
- Stored as `int` by default
- `1234L` stores as `long`, `324LL` as `long long`
- Starts with `0` = base 8 (octal): `075`
- Starts with `0x` = base 16 (hexadecimal): `0x75A`

**Trap to remember:** `075` is **not** seventy five. The leading 0 makes it octal.

---

## Part 7: `char` and Strings

- **`char`:** holds one character (or a very small integer), usually **1 byte**
- The **numeric code** of the character is what is stored: `'C'` is stored as **67**
- Character literals use **single quotes**: `'A'`
- **String literal / C-string:** characters in a row, ending with the **null terminator** `\0`. `"Hello"` is stored as `H e l l o \0`
- **`string` class:** `#include <string>`, then `string firstName = "George";`

```cpp
#include <iostream>
#include <string>
using namespace std;

int main()
{
    char letter = 'C';
    string firstName = "George";
    string lastName = "Washington";
    cout << letter << endl;
    cout << firstName << " " << lastName << endl;
    return 0;
}
```

**Trap to remember:** `'A'` (single quotes) is one char. `"A"` (double quotes) is a string with 2 bytes: `A` and `\0`.

---

## Part 8: Floating Point Data Types

- `float`, `double`, `long double`, for real numbers like 12.45 and -3.8
- Stored like scientific notation, and always signed
- Written as fixed point (`31.4159`) or **E notation** (`3.14159E1`, `6.25e-5`)
- Literals are **double by default**. Force float with `3.14159f`, long double with `0.0000625L`

---

## Part 9: `bool`

- Holds `true` or `false`, stored as small integers: **false = 0, true = 1**

```cpp
#include <iostream>
using namespace std;

int main()
{
    bool allDone = true;
    bool finished = false;
    cout << allDone << " " << finished << endl;   // prints 1 0
    return 0;
}
```

**Real life example:** A light switch. On is 1, off is 0.

---

## Part 10: `sizeof`

Gives the size in bytes of a type or variable.

```cpp
#include <iostream>
using namespace std;

int main()
{
    double amount;
    cout << "A double is stored in " << sizeof(double) << " bytes" << endl;
    cout << "amount is stored in " << sizeof(amount) << " bytes" << endl;
    return 0;
}
```

---

## Part 11: Assignment, Initialization, and `auto`

- **Assignment:** `item = 12;`. The variable receiving the value goes on the **left**. `12 = item;` is an **error**.
- **Initialization:** giving a value when defining: `int length = 12, width = 5, area;`
- **`auto` (C++11):** the compiler figures out the type from the starting value

```cpp
#include <iostream>
using namespace std;

int main()
{
    auto amount = 100;          // int
    auto interestRate = 12.0;   // double
    auto stockCode = 'D';       // char
    auto customerNum = 459L;    // long
    cout << amount << " " << interestRate << " " << stockCode << " " << customerNum << endl;
    return 0;
}
```

---

## Part 12: Scope

- **Scope:** the part of the program where a variable can be used
- A variable **cannot be used before it is defined**

**Real life example:** A school ID only works inside your school's building.

---

## Part 13: Arithmetic Operators

- **Unary** (1 operand): `-5`
- **Binary** (2 operands): `13 - 7`
- **Ternary** (3 operands): `exp1 ? exp2 : exp3`

| Symbol | Operation | Example | Result |
|--------|-----------|---------|--------|
| `+` | addition | `7 + 3` | 10 |
| `-` | subtraction | `7 - 3` | 4 |
| `*` | multiplication | `7 * 3` | 21 |
| `/` | division | `7 / 3` | **2** |
| `%` | modulus (remainder) | `7 % 3` | 1 |

**Traps to remember:**
- Two integers divided give **integer division**: `13 / 5` is **2**. If either is a decimal, you get a decimal: `13 / 5.0` is **2.6**.
- `%` needs **two integers**: `13 % 5.0` is an error.

**Real life example:** Splitting 13 cookies among 5 kids. Each gets 2 (`/`), and 3 are left over (`%`).

---

## Part 14: Comments

- **Single line:** `// comment to end of line`
- **Multi line:** `/* ... */`, can span many lines or sit on one line
- Ignored by the compiler. Used to explain purpose, variables, and tricky code.

---

## Part 15: Named Constants

- A variable whose value **cannot change** while the program runs. Usually written in all caps.

```cpp
#include <iostream>
using namespace std;

int main()
{
    const double TAX_RATE = 0.0675;
    const int NUM_STATES = 50;
    cout << TAX_RATE << " " << NUM_STATES << endl;
    return 0;
}
```

**Real life example:** The speed of light. Nobody gets to change it.

---

## Part 16: Programming Style

- How the code is visually organized: spaces, tabs, blank lines, indentation
- Does **not** change whether the program works, but makes it much easier to read
