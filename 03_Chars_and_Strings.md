# 3. Characters, C-Strings, and std::string (Chapter 10)

[Back to index](README.md)

---

## Part 1: Testing Characters with `<cctype>`

**What it is:** Functions that look at one `char` and answer true or false. They **never change** the character.

| Function | True when |
|----------|-----------|
| `isalpha(ch)` | letter |
| `isdigit(ch)` | digit 0 to 9 |
| `isalnum(ch)` | letter or digit |
| `islower(ch)` / `isupper(ch)` | lowercase / uppercase letter |
| `isspace(ch)` | space, tab, newline |
| `ispunct(ch)` | punctuation |

**Real life example:** A security guard checking IDs. Just looking, not changing anything.

**Uses:** username only letters (`isalpha`), password needs a digit (`isdigit`), uppercase (`isupper`), and symbol (`ispunct`).

**Trap to remember:** To check "uppercase letter," use `isalpha(c) && isupper(c)` (or just `isupper(c)`). Returning true as soon as `isalpha` is true wrongly accepts lowercase letters.

---

## Part 2: Converting Case

**What it is:** `toupper(ch)` and `tolower(ch)` **return** a new character. Non letters come back unchanged.

**Trap to remember:** You must **save** the result: `input[i] = tolower(input[i]);`. Just calling `tolower(input[i]);` does nothing.

**Real life example:** Writing every name on a guest list in the same format so "YES", "Yes", and "yes" match.

---

## Part 3: C-Strings and the Null Terminator

**What it is:** A C-string is a `char` array that ends with `'\0'`. That character is how C++ knows where the text stops. You always need **one extra slot** for it: `char name[10]` holds at most **9** characters.

**Real life example:** Filling in boxes on a form and drawing a line after your last letter so the reader knows where you stopped.

---

## Part 4: `cin >>` vs `cin.getline()`

| | `cin >> name;` | `cin.getline(name, 20);` |
|--|--|--|
| Stops at | first whitespace | Enter, or the size limit |
| "hello world" gives | `hello` | `hello world` |
| Checks array size? | No | Yes (reads up to 19, adds `'\0'`) |

With `cin >>`, the rest (" world") stays in the input buffer and gets read by the next `cin`.

**Real life example:** A cashier who stops scanning at the first divider bar.

---

## Part 5: `<cstring>` Functions

| Function | Job |
|----------|-----|
| `strlen(s)` | counts characters until `'\0'` (does not count it) |
| `strcpy(dest, src)` | copies src into dest |
| `strcat(dest, src)` | adds src onto the end of dest |
| `strcmp(a, b)` | compares text (0 means equal) |

**Traps to remember:**
- `strcpy` and `strcat` **never check** if dest is big enough. Too long = **buffer overflow**, which corrupts memory and is a real security hole.
- Without `'\0'`, `strlen` keeps reading past the array.
- "Hello" + "World" = 10 characters + `'\0'` = 11. A size 11 array fits **exactly**, but only by luck. Check first:

```cpp
if (strlen(first) + strlen(second) + 1 <= sizeof(combined))
{
    strcpy(combined, first);
    strcat(combined, second);
}
```

**Real life example:** Pouring a drink without looking at the cup. Fast, until it overflows.

---

## Part 6: Strings to Numbers and Back

| Legacy (C-string) | Modern (std::string) |
|------|------|
| `atoi("1500")` gives 1500 | `stoi("1500")` gives 1500 |
| `atoi("abc")` silently gives **0** | `stoi("abc")` **throws** `invalid_argument` |
| `itoa` is not standard, writes into a buffer | `to_string(3.5)` returns a std::string |

**Why convert:** text can be read and displayed but not used in math. "900" > "1500" alphabetically, but 900 < 1500 as numbers.

**Real life example:** `atoi` is a cashier who rings up an unreadable price tag as $0. `stoi` stops and calls for a price check.

---

## Part 7: Writing Your Own C-String Functions

**What it is:** Loop character by character until `'\0'`, and add `'\0'` yourself when you build or shorten a string.

- Arrays are passed to functions by address, so changes affect the original.
- To **shorten** a string, just put `'\0'` at the new end. The old characters are still in memory but ignored.

```cpp
void truncate(char* str, int len)
{
    int i = 0;
    while (str[i] != '\0' && i < len)
        i++;
    str[i] = '\0';
}
```
`"algorithmic"` with len 5 becomes `"algor"` (`'\0'` at index 5).

**Real life example:** A bookmark. The rest of the pages are still there, but the reader stops at the bookmark.

**Trap to remember:** Never write `'\0'` outside the array. Check the bounds first.

---

## Part 8: `std::string`

**What it is:** A class that manages its own size and memory.

| Task | Code |
|------|------|
| join | `a = a + b;` or `a += b;` |
| compare | `t == u` (returns bool) |
| insert | `s.insert(2, "abc");` |
| replace all | `s.assign("world");` or `s = "world";` |
| length | `s.length()` |
| need a C-string | `s.c_str()` |

**Trace:** `word = "Hello"` then `append(" World")` gives "Hello World", `insert(5, ",")` gives "Hello, World", `assign("Hi")` gives **"Hi"** (assign replaces everything).

**Real life example:** A char array is a fixed size lunchbox. A std::string is a backpack that expands.

**Trap to remember:** `arr1 == arr2` on C-strings compares **addresses**, not text. Use `strcmp`, or use `std::string`.
