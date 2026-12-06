# Chapter 10: Characters, C-Strings, and More About the string Class

[Back to index](README.md)

---

## Part 1: Character Testing

Needs `#include <cctype>`. Each function returns **true or false** and **does not change** the character.

| Function | True if the argument is |
|----------|-------------------------|
| `isalpha` | a letter |
| `isalnum` | a letter or digit |
| `isdigit` | a digit 0 to 9 |
| `islower` | a lowercase letter |
| `isupper` | an uppercase letter |
| `isprint` | a printable character |
| `ispunct` | a punctuation character |
| `isspace` | whitespace (space, tab, newline) |

```cpp
#include <iostream>
#include <cctype>
using namespace std;

int main()
{
    char ch;
    cout << "Enter a character: ";
    cin >> ch;
    if (isalpha(ch))
        cout << "That is a letter." << endl;
    else if (isdigit(ch))
        cout << "That is a digit." << endl;
    else if (ispunct(ch))
        cout << "That is punctuation." << endl;
    return 0;
}
```

**Real life example:** A bouncer checking IDs. He looks but does not change anything.

---

## Part 2: Case Conversion

- **`toupper(ch)`:** returns the uppercase version if ch is lowercase, otherwise returns ch unchanged
- **`tolower(ch)`:** returns the lowercase version if ch is uppercase, otherwise unchanged
- `toupper('e')` gives `'E'`, `toupper('H')` gives `'H'`, `toupper('!')` gives `'!'`

**Trap to remember:** They **return** a new character. Save it: `ch = toupper(ch);`

```cpp
#include <iostream>
#include <cctype>
using namespace std;

int main()
{
    char answer;
    cout << "Continue? (y/n): ";
    cin >> answer;
    answer = toupper(answer);
    if (answer == 'Y')
        cout << "Continuing." << endl;
    return 0;
}
```

---

## Part 3: C-Strings

- **C-string:** characters in adjacent memory ending with the **null character `\0`**
- **String literal (string constant):** text in double quotes, like `"Hi there!"`, stored with `\0` at the end
- Store one in a char array: `char city[20];` (**leave room for `\0`**)
- `cin >> city;` stops at whitespace and does **not** check the size
- **`cin.getline(city, SIZE);`** reads spaces too and stops at SIZE minus 1 characters

**Real life example:** Writing in a row of boxes and drawing a stop line after your last letter.

---

## Part 4: `<cstring>` Library Functions

Arguments can be a C-string name, a pointer to a C-string, or a string literal.

| Function | Job | Example |
|----------|-----|---------|
| `strlen(str)` | length, not counting `\0` | `strlen("Missoula")` is 8 |
| `strcat(str1, str2)` | appends str2 onto str1 | "Missoula, " + "MT" gives "Missoula, MT" |
| `strcpy(str1, str2)` | copies str2 into str1 | `strcpy(name, fname);` |
| `strcmp(str1, str2)` | compares text, 0 if equal | `if (strcmp(a, b) == 0)` |
| `strstr(str1, str2)` | finds str2 inside str1, returns a pointer to the match or NULL | `strstr("Wabash", "aba")` gives "abash" |

```cpp
#include <iostream>
#include <cstring>
using namespace std;

int main()
{
    const int SIZE = 20;
    char location[SIZE] = "Missoula, ";
    char state[3] = "MT";
    strcat(location, state);
    cout << location << endl;              // Missoula, MT
    cout << strlen(location) << endl;      // 12
    return 0;
}
```

**Trap to remember:** `strcat` and `strcpy` do **no bounds checking**. If the destination is too small, they overwrite other memory.

---

## Part 5: C-String and Number Conversion

`#include <cstdlib>`

| Function | Converts |
|----------|----------|
| `atoi("1234")` | C-string to `int` |
| `atol("5678")` | C-string to `long` |
| `atof("35.7")` | C-string to `double` |
| `itoa(num, buffer, base)` | int to a C-string in a given base (not standard C++, and no bounds checking) |

If the C-string has non digits, the result is undefined: it may convert up to the bad character or return 0.

**Modern C++ (`<string>`):**
- **String to number:** `stoi`, `stol`, `stof`, `stod` (these throw an exception on bad input)
- **Number to string:** `to_string(value)`

```cpp
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string text = "1500";
    int score = stoi(text);
    string label = "Score: " + to_string(score + 10);
    cout << label << endl;       // Score: 1510
    return 0;
}
```

**Real life example:** Currency exchange. Text and numbers have to be converted before you can mix them.

---

## Part 6: Writing Your Own C-String Functions

- Pass the char array (a pointer to it)
- Loop until `'\0'`
- You can add your own bounds checking and handle unexpected input

```cpp
#include <iostream>
using namespace std;

void stringCopy(const char[], char[]);

int main()
{
    char original[] = "Hello";
    char copy[10];
    stringCopy(original, copy);
    cout << copy << endl;
    return 0;
}

void stringCopy(const char string1[], char string2[])
{
    int index = 0;
    while (string1[index] != '\0')
    {
        string2[index] = string1[index];
        index++;
    }
    string2[index] = '\0';        // must add the terminator yourself
}
```

---

## Part 7: The C++ `string` Class

`#include <string>`
- `cin >> firstName;` reads one word
- `getline(cin, address);` reads a whole line with spaces
- Compare directly with relational operators: `"George" < "Georgia"` is true

**Ways to define a string:**

| Definition | Meaning |
|------------|---------|
| `string name;` | empty string |
| `string myname("Chris");` | initialized to "Chris" |
| `string yourname(myname);` | copy of myname |
| `string aname(myname, 3);` | the slide says "first 3 characters," but real C++ starts **at position 3** ("is" from "Chris"). For the first 3, use `string aname(myname, 0, 3);` |
| `string verb(myname, 3, 2);` | 2 characters starting at position 3 |
| `string noname(5, 'A');` | "AAAAA" (the slide writes `('A', 5)`, but the real order is count first) |

**`auto` trap:** `auto str = "Hello World";` makes a C-string pointer, **not** a `string`. Use `auto str = "Hello World"s;` to get a `string`.

---

## Part 8: `string` Operators

| Operator | Meaning |
|----------|---------|
| `>>` | reads up to whitespace |
| `<<` | outputs the string |
| `=` | assigns |
| `+=` | appends |
| `+` | joins two strings |
| `[]` | one character by position |
| `> >= < <= == !=` | comparisons |

```cpp
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string word1 = "Hot";
    string word2 = " Dog";
    string phrase = word1 + word2;    // "Hot Dog"
    phrase += " on a bun";            // "Hot Dog on a bun"
    cout << phrase << endl;
    cout << phrase[0] << endl;        // H
    return 0;
}
```

---

## Part 9: `string` Member Functions

| Category | Functions |
|----------|-----------|
| Assignment | `assign`, `copy`, `data` |
| Modification | `append`, `clear`, `erase`, `insert`, `replace`, `swap` |
| Space | `capacity`, `empty`, `length`, `resize`, `size` |
| Substrings | `find`, `front`, `back`, `at`, `substr` |
| Comparison | `compare` |

```cpp
#include <iostream>
#include <string>
using namespace std;

int main()
{
    string word1 = "Hot", word2, phrase;
    word2.assign(" Dog");
    phrase.append(word1);
    phrase.append(word2);                          // "Hot Dog"
    phrase.append(" with mustard relish", 13);     // "Hot Dog with mustard"
    phrase.insert(8, "on a bun ");
    cout << phrase << endl;                        // Hot Dog on a bun with mustard
    cout << phrase.find("bun") << endl;            // 13
    cout << phrase.substr(0, 7) << endl;           // Hot Dog
    return 0;
}
```

**Real life example:** A C-string is a fixed size box you must measure yourself. A `string` is a backpack that resizes and comes with built in tools.
