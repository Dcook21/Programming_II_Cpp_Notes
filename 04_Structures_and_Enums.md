# 4. Structures and Enumerated Types (Chapter 11)

[Back to index](README.md)

---

## Part 1: Abstract Data Types and `struct`

**What it is:** An **abstract data type** (ADT) describes what data a thing holds and what you can do with it, without worrying how it is stored. A `struct` groups variables of **different** types under one name.

```cpp
struct Student
{
    string name;
    int id;
    double gpa;
};
```
The declaration is a blueprint, no memory yet. `Student s1;` creates the memory. End with a semicolon.

**Real life example:** A contact card in your phone. Name, number, and email are different kinds of data saved as one contact.

---

## Part 2: The Dot Operator

**What it is:** `variable.member` reaches one member.
- `p.age = 30;` sets it
- `cin >> student.score;` reads it
- `cout << student.score << endl;` prints it

**Traps to remember (all do not compile):**
- `cout << s1;` or `cin >> book;` on a whole struct. Go member by member (or overload `<<`).
- `if (s1 == s2)`. Compare each member.
- `s1.name = "Alex";` when `name` is a `char` array. Use `strcpy(s1.name, "Alex");`.

**Real life example:** A filing cabinet. You open each drawer one at a time.

---

## Part 3: Initializing a Struct

**What it is:** `Book b = {"1984", "George Orwell", 328};` fills members **in order**.

**Rules:**
- If you give fewer values, the rest become **0** (`'\0'` for char, `""` for string). `SensorData s = {101, 23.5};` makes `status = '\0'`.
- With **no** braces (`SensorData s;` inside main), members hold **garbage**.
- You **cannot skip** a middle member: `{"Animal Farm", , 112}` does not compile.
- Do not hardcode one specific record's values inside the struct declaration.

**Real life example:** A form where the office writes 0 in every box left blank at the end.

---

## Part 4: Arrays of Structs and Nested Structs

**What it is:**
- Array of structs: `Student students[100];` then `students[i].gpa`
- Nested struct: a struct inside a struct, reached with **chained dots** from the outside in: `staff[i].address.city`, `library[2].author.lastName` (third book, index 2)

**Why not parallel arrays:** with `names[]`, `ids[]`, `gpas[]`, the only link is matching index numbers. Sorting one array without the others mixes up records. A struct keeps each record together.

**Real life example:** One folder per customer, with an envelope inside for their address.

---

## Part 5: Passing Structs to Functions

| Way | Signature | Copy? | Can change original? | Use when |
|-----|-----------|-------|------|----------|
| By value | `void f(Image img)` | Yes, full copy | No | Small struct |
| By reference | `void f(UserProfile& u)` | No | Yes | Function must update it |
| By const reference | `void f(const Config& c)` | No | No | Large struct, read only |

Return a newly built struct **by value** (a reference to a local would dangle).

**Real life example:** By value = a photocopy. By reference = handing over your notebook to edit. By const reference = letting someone read your notebook while you hold it.

---

## Part 6: Pointers to Structs and the Arrow `->`

**What it is:** `ptr->member` is the same as `(*ptr).member`.

```cpp
Node n1;
Node* ptr = &n1;
ptr->value = 42;
ptr->load = 3.14;
cout << ptr->value << " " << ptr->load << endl;
```

**Traps to remember:**
- `ptr.value` does not compile. The dot only works on the actual struct.
- `*ptr.value` does not compile. `.` runs first, so you need `(*ptr).value`.
- Check for `nullptr` before using a pointer.

**Real life example:** The pointer is an address on paper. The arrow means go to the house, then open the door.

---

## Part 7: Traditional `enum`

**What it is:** Names for integer constants, starting at 0.
```cpp
enum Day { MONDAY, TUESDAY, WEDNESDAY };
```
Readable (`if (light == RED)` instead of `if (light == 0)`), and usable as numbers for comparisons and array indexes.

**Course rule:** cast to `int` before using an enum as an index or in math (`static_cast<int>(d)`), and cast back with `static_cast<Day>(i)` when looping.

**Real life example:** Numbered meals on a menu. "Number 3" works, but the dish name is clearer.

---

## Part 8: `enum class` (Strongly Typed)

**What it is:**
```cpp
enum class Role { Warrior, Mage, Archer };
Role r = Role::Mage;
```
- **Scoped:** written as `Role::Mage`, so two enum classes can both have `Red` without clashing.
- **No silent conversion to int:** `Role::Mage + 1` or comparing to an int does not compile without a cast.
- Cannot accidentally compare a `Day` to a `Month`.

**Real life example:** A lock that only opens with its own key.
