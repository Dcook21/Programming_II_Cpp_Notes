# Chapter 13: Introduction to Classes

[Back to index](README.md)

---

## Part 1: Procedural vs Object Oriented Programming

- **Procedural:** focuses on the process (actions). Functions work on separate data.
- **Object oriented:** built around data and the functions that work on it, bundled together. **Objects are instances of ADTs.**

**Limits of procedural programming:** if the data structures change, many functions must change too. Big function hierarchies are hard to understand, modify, and extend, and easy to break.

**Real life example:** Procedural is one manager telling every worker every step. Object oriented is departments that each handle their own work.

---

## Part 2: Terms

| Term | Definition |
|------|-----------|
| **Class** | Like a struct, but members can have different access, and it includes functions |
| **Object** | An **instance** of a class |
| **Attributes** | The member variables |
| **Methods / behaviors** | The member functions |
| **Data hiding** | Restricting access to some members |
| **Public interface** | The members available outside the object |

**Real life example:** A class is a **blueprint**, and objects are the **houses** built from it.

---

## Part 3: Access Specifiers

- **`public`:** usable by code outside the class
- **`private`:** usable only by the class's own member functions
- They can be in any order and appear more than once. **The default is `private`.**

**Why private members:** data protection. Outside code must go through the public functions, so the class controls its own data.

**Real life example:** An ATM. The cash vault is private, and the buttons are the public interface.

---

## Part 4: Member Functions, `::`, and `const`

- Put the **prototype** in the class, and define it outside with the **scope resolution operator `::`**: `void Rectangle::setWidth(double w)`
- **`const` after the parameter list** means the function will not change any member variables
- **Mutator (setter):** stores or changes a private member's value
- **Accessor (getter):** retrieves a value without changing it, so it is marked `const`

```cpp
#include <iostream>
using namespace std;

class Rectangle
{
private:
    double width;
    double length;
public:
    Rectangle();
    void setWidth(double w) { width = w; }
    void setLength(double len) { length = len; }
    double getWidth() const { return width; }
    double getLength() const { return length; }
    double getArea() const { return width * length; }
};

Rectangle::Rectangle()
{
    width = 0.0;
    length = 0.0;
}

void showRectangle(const Rectangle&);

int main()
{
    Rectangle r;
    r.setWidth(5.2);
    r.setLength(3.0);
    showRectangle(r);
    return 0;
}

void showRectangle(const Rectangle& rect)
{
    cout << "Width: " << rect.getWidth() << endl;
    cout << "Area: " << rect.getArea() << endl;
}
```

**Trap to remember:** `r.width = 5;` from `main` is a **compiler error**, because width is private.

---

## Part 5: Objects (Instances)

- Define like a struct variable: `Rectangle r;`
- Use members with the **dot operator**: `r.setWidth(5.2);`

---

## Part 6: Avoiding Stale Data

- **Stale data:** a stored value that depends on other members and goes out of date when they change (like storing `area`)
- **Fix:** calculate it in a member function (`getArea()`) instead of storing it

**Real life example:** Writing your age on a card. Next birthday, the card is wrong.

---

## Part 7: Pointers to Objects and Dynamic Objects

- `Rectangle *rPtr = nullptr;` then `rPtr = &otherRectangle;`
- Use **`->`**: `rPtr->setLength(12.5);`
- Dynamically allocate: `Rectangle *r = new Rectangle;`. The **constructor runs** on `new`, and the **destructor runs** on `delete r;`

---

## Part 8: Separating Specification and Implementation

- **Specification file `Rectangle.h`:** the class declaration
- **Implementation file `Rectangle.cpp`:** the member function definitions, with `#include "Rectangle.h"`
- Programs that use the class `#include "Rectangle.h"` and are compiled and linked with `Rectangle.cpp`
- **Include guards** stop a header from being included twice:

```cpp
// Rectangle.h (specification file)
#ifndef RECTANGLE_H
#define RECTANGLE_H
#include <iostream>
using namespace std;

class Rectangle
{
private:
    double width;
    double length;
public:
    Rectangle(double, double);
    double getArea() const { return width * length; }
};
#endif

// Rectangle.cpp (implementation file) starts with: #include "Rectangle.h"
Rectangle::Rectangle(double w, double len)
{
    width = w;
    length = len;
}

// main.cpp also starts with: #include "Rectangle.h"
int main()
{
    Rectangle r(4, 5);
    cout << r.getArea() << endl;
    return 0;
}
```

**Real life example:** A menu (header) shows what you can order, and the kitchen (cpp file) holds the recipes.

---

## Part 9: Inline Member Functions

- Defined **inside** the class declaration: `int getWidth() const { return width; }`
- Best for **short** functions
- **Tradeoff:** a regular function call has overhead (return address, memory for locals). An inline function's code is copied in place of the call, so there is no call overhead, but the program gets **bigger**.

---

## Part 10: Constructors

- A member function that runs **automatically when an object is created**
- **Same name as the class** and **no return type**
- **In place initialization (C++11):** `double width = 0.0;` right in the class
- **Default constructor:** takes no arguments. If you write **no** constructor, C++ makes an empty one for you.
- A constructor where **every** parameter has a default value is also a default constructor: `Rectangle(double = 0, double = 0);`
- If every constructor needs arguments, the class has **no default constructor**, and `Rectangle r;` will not compile
- **Overloaded constructors** need different parameter lists
- **Constructor delegation (C++11):** one constructor calls another to reuse code

```cpp
#include <iostream>
#include <string>
using namespace std;

class ContactInfo
{
private:
    string name;
    string email;
public:
    ContactInfo();
    ContactInfo(string, string);
    string getName() const { return name; }
    string getEmail() const { return email; }
};

ContactInfo::ContactInfo() : ContactInfo("", "")
{
}

ContactInfo::ContactInfo(string n, string e)
{
    name = n;
    email = e;
}

int main()
{
    ContactInfo person("Dallas", "dallas@example.com");
    ContactInfo blank;
    cout << person.getName() << " " << person.getEmail() << endl;
    cout << "[" << blank.getName() << "]" << endl;
    return 0;
}
```

**Trap to remember:** Do not have two default constructors. `Square();` plus `Square(int = 0);` will not compile.

---

## Part 11: Destructors

- Runs **automatically when an object is destroyed**
- Name: `~ClassName()`, with **no return type and no arguments**
- **Only one** per class (cannot be overloaded)
- If the constructor allocates dynamic memory, the destructor should free it

```cpp
#include <iostream>
using namespace std;

class Demo
{
private:
    int id;
public:
    Demo(int);
    ~Demo();
};

Demo::Demo(int i)
{
    id = i;
    cout << "Constructor " << id << endl;
}

Demo::~Demo()
{
    cout << "Destructor " << id << endl;
}

int main()
{
    Demo a(1);
    Demo b(2);
    cout << "End of main" << endl;
    return 0;
}
```
Output: Constructor 1, Constructor 2, End of main, **Destructor 2, Destructor 1** (destroyed in **reverse** order).

**Real life example:** Stacking plates. The last plate you put on is the first you take off.

---

## Part 12: Overloading Member Functions and Private Member Functions

- Regular member functions can be overloaded too (`void setCost(double);` and `void setCost(string);`), with different parameter lists
- A **private member function** can only be called by other member functions. It handles internal work, not the public interface.

---

## Part 13: Arrays of Objects

- `InventoryItem inventory[40];` calls the **default constructor** for each element
- Use an initializer list for constructors with arguments: `InventoryItem inventory[3] = { "Hammer", "Wrench", "Pliers" };`
- More than one argument uses function call form: `{ InventoryItem("Hammer", 6.95, 12), ... }`
- Elements can use different constructors
- Access: `inventory[2].setUnits(30);`

---

## Part 14: UML Class Diagrams

**UML (Unified Modeling Language):** standard diagrams for object oriented systems. A class box has three sections: **name**, **attributes**, **operations**.

```
Rectangle
---------------------------------
- width : double
- length : double
---------------------------------
+ Rectangle(w : double, len : double)
+ setWidth(w : double) : void
+ getWidth() : double
+ getArea() : double
+ ~Rectangle()
---------------------------------
```

- `-` private, `+` public
- Type goes **after a colon**: `width : double`
- Parameters: `setWidth(w : double)`
- Return type after the parentheses: `: void`
- Constructors and destructors have **no return type**
