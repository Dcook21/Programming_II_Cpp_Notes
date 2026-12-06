# 1. Classes and Object Oriented Design

[Back to index](README.md)

---

## Part 1: Procedural vs Object Oriented

**What it is:** In procedural code, data (like a student's name and ID) sits in loose variables and the functions that use it are scattered around. Any part of the program can change the data. Object oriented code puts the data **and** the functions that work on it together in one unit called a class.

**Real life example:** A student's file in the registrar's office. You cannot walk into the cabinet and edit your file yourself. You go to the front desk (public functions), and they check your request before changing anything.

**Trap to remember:** The first step in designing a class is noticing that data and behavior belong together.

---

## Part 2: Class = Blueprint, Object = House

**What it is:** A class definition does not store any data. It is a blueprint. An **object** is made when you declare a variable of that class type. That is when memory is set aside.

**Real life example:** One house blueprint can build many houses. Each house has its own rooms, but they all follow the same plan.

**Code piece:**
```cpp
class Student
{
private:
    string name;
    int id;
public:
    void setName(string);
    void setID(int);
    string getName() const { return name; }
    int getID() const { return id; }
};
```
Do not forget the **semicolon** after the closing brace.

---

## Part 3: Access Specifiers (private and public)

**What it is:**
- `private`: only the class's own member functions can touch it. Members are private **by default** in a class.
- `public`: the interface that outside code is allowed to use.

**Real life example:** An ATM. You never touch the cash in the vault (private), you go through the machine's buttons (public), and it checks your request first.

**Trap to remember:** If outside code writes `student.id = 5;` on a private member, it **does not compile**. That compile error is the proof that encapsulation works.

---

## Part 4: Scope Resolution Operator `::`

**What it is:** When you write a member function's body **outside** the class, you put `ClassName::` in front of the name. That tells the compiler the function belongs to that class.

**Code piece:**
```cpp
void Student::setID(int i)
{
    if (i >= 0)
        id = i;
}
```

**Trap to remember:** If you forget `Student::`, the compiler thinks it is a regular standalone function, and `id` becomes an "undefined identifier" error.

---

## Part 5: Accessors, Mutators, and `const`

**What it is:**

| Type | Job | Changes the object? | Marked `const`? |
|------|-----|---------------------|-----------------|
| Mutator (setter) | Sets a value, can validate it | Yes | No |
| Accessor (getter) | Returns a value | No | Yes |
| Computed query | Calculates something from the data | No | Yes |

Putting `const` after the parameter list promises the function will not change the object. The compiler enforces it.

**Real life example:** A getter is like looking at your bank balance on the app. Looking should never change it.

**Code piece:**
```cpp
double getArea() const { return width * length; }
```

---

## Part 6: Stale Data

**What it is:** If you **store** a value that depends on other values (like keeping an `area` member), it goes out of date when someone changes `width` but forgets to recalculate. That old value is called **stale data**.

**Fix:** Do not store it. Calculate it every time inside a `const` function.

**Real life example:** Writing your age on a sticky note. Next year, the note is wrong. It is better to calculate your age from your birthday every time.

---

## Part 7: Header Files vs Source Files

**What it is:**
- **Specification** (the class declaration with prototypes) goes in the header: `Rectangle.h`
- **Implementation** (the function bodies) goes in the source file: `Rectangle.cpp`
- Use quotes for your own headers: `#include "Rectangle.h"` (quotes search your project folder first)

**Why:** Many files can include the header and use the class without seeing how it works, and you can change the `.cpp` without breaking other code.

**Real life example:** A restaurant menu (header) tells you what you can order. The recipes (source file) stay in the kitchen.

---

## Part 8: Inline Functions

**What it is:** A function written **inside** the class body is automatically inline. The compiler can paste the function's code where it is called instead of doing a normal function call.

| | Regular function | Inline function |
|--|--|--|
| Where | `.cpp` file | Inside the class in the `.h` |
| Call overhead | Normal call cost | No call cost |
| Size | Smaller program | Can bloat the program if overused |
| Best for | Loops, branches, long logic | Tiny one line getters and setters |

**Real life example:** Keeping a pen in your pocket (inline) vs in your backpack (regular). Pocket is faster for something you use constantly, but you cannot fit everything in your pockets.

**Trap to remember:** `inline` is only a request. Too much inlining makes the executable bigger.

---

## Part 9: Stack Objects vs Heap Objects (Pointers to Objects)

**What it is:**

| | Stack (direct) | Heap (dynamic) |
|--|--|--|
| How | `Rectangle box;` | `Rectangle* ptr = new Rectangle;` |
| Access | `box.setWidth(5);` | `ptr->setWidth(5);` |
| Cleanup | Automatic at end of scope | You must `delete ptr;` |

`ptr->setWidth(5)` is shorthand for `(*ptr).setWidth(5)`. The parentheses are needed because `.` runs before `*`.

**Real life example:** A stack object is a backpack you carry and drop automatically when you leave. A heap object is a rented storage unit. You keep it until you turn in the key (`delete`).

**Traps to remember:**
- **Memory leak:** forgot `delete`. The memory is stuck forever.
- **Dangling pointer:** after `delete ptr;`, `ptr` still holds the old address. Using it is undefined behavior. Fix: `ptr = nullptr;`
- **Double delete:** deleting the same address twice crashes.

---

## Part 10: Constructors

**What it is:** A special function that runs **automatically** when an object is created. Same name as the class. **No return type.**

- **Default constructor:** no parameters.
- **Parameterized constructor:** takes values.
- **Overloading:** more than one constructor with different parameter lists.
- **In place initialization (C++11):** `int x = 0;` right in the class.
- **Rule:** If you write any constructor, C++ stops giving you a free default one.

**Code piece (my style):**
```cpp
class Rectangle
{
private:
    int width;
    int height;
public:
    Rectangle();
    Rectangle(int);
    Rectangle(int, int);
    int getWidth() const { return width; }
    int getHeight() const { return height; }
};

Rectangle::Rectangle() : Rectangle(0, 0) {}
Rectangle::Rectangle(int w) : Rectangle(w, 1) {}
Rectangle::Rectangle(int w, int h) : width(w), height(h) {}
```

---

## Part 11: Constructor Delegation

**What it is:** One constructor calls another constructor in the same class (C++11). You write the real setup **once** and every other constructor reuses it.

**Real life example:** One coffee machine with preset buttons. Every button uses the same machine, just with different settings.

**Trap to remember:** In `class Point { int x = 0; int y = 0; public: Point(int xVal) : x(xVal) {} };`, `Point(5)` makes `y = 0` because it keeps its in place default.

---

## Part 12: Destructors

**What it is:** Runs **automatically** when an object dies (end of scope, or `delete` on a heap object). Name is `~ClassName()`. **No return type, no parameters.** Its job is cleanup, like freeing heap memory the object owns.

**Code piece:**
```cpp
Buffer::Buffer(int s)
{
    size = s;
    data = new int[size];
}

Buffer::~Buffer()
{
    delete[] data;
}
```

**Real life example:** A hotel checkout that automatically returns your room key when you leave.

**Traps to remember:**
- `void ~Buffer();` is wrong. No return type.
- Memory from `new int[...]` needs `delete[]`, not `delete`.
- **Never** call `buf.~Buffer();` yourself. It would run twice and double delete.
- A destructor only needs `virtual` when the class is a base class deleted through a base pointer.

**Order of events with `delete ptr;`:** destructor runs first (frees what the object owns), then the object's own memory is freed.

---

## Part 13: Arrays of Objects

**What it is:** An array where every element is an object.
- `Student roster[30];` calls the **default constructor** 30 times.
- `Point arr[3] = { Point(1,2), Point(3,4), Point(5,6) };` uses the parameterized constructor.
- Access with subscript then dot: `roster[1].getName()` is the **second** student.

**Real life example:** A row of numbered mailboxes. Same design, one resident each, and the carrier walks the row by number.

---

## Part 14: UML Class Diagrams

**What it is:** A box with **three compartments**:
1. Top: class name
2. Middle: attributes as `visibility name : type`
3. Bottom: operations as `visibility name(param : type) : returnType`

Visibility: `+` public, `-` private. Type goes **after** a colon (opposite of C++). Constructors and destructors have **no return type**.

```
Account
------------------------------
- balance : double
+ owner : string
------------------------------
+ Account(balance : double, owner : string)
+ deposit(amount : double) : void
+ ~Account()
```

**Real life example:** A building blueprint with a title, a list of rooms, and labels for which rooms are private.

**Traps to remember:** Wrong types (int vs double), wrong return type, and missing `+`/`-` were all errors the lesson tested.
