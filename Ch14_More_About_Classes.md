# Chapter 14: More About Classes

[Back to index](README.md)

---

## Part 1: Instance vs Static Members

- **Instance variable:** each object has **its own copy**
- **Static variable:** **one copy shared** by all objects of the class. Declared in the class with `static`, and defined outside the class.
- **Static member function:** can only use static members, and can be called **before any objects exist** with the class name: `Tree::getObjectCount()`

```cpp
#include <iostream>
using namespace std;

class Tree
{
private:
    static int objectCount;
public:
    Tree();
    static int getObjectCount() { return objectCount; }
};

int Tree::objectCount = 0;        // definition outside the class

Tree::Tree()
{
    objectCount++;
}

int main()
{
    Tree oak, elm, pine;
    cout << "There are " << Tree::getObjectCount() << " trees." << endl;   // 3
    return 0;
}
```

(One slide writes `static int getObjectCount() const`. A static function cannot be `const`, because there is no object to protect.)

**Real life example:** Every student has their own notebook (instance), but the class shares one whiteboard (static).

---

## Part 2: Friends of Classes

- **Friend:** a function or class that is **not a member** but **can access private members**
- Declared with `friend` in the class:
  - Stand alone function: `friend void setAVal(IntVal&, int);`
  - Another class's member function: `friend void SomeClass::setNum(int num);`
  - Whole class: `friend class FriendClass;`

```cpp
#include <iostream>
using namespace std;

class Account
{
private:
    double balance;
public:
    Account(double);
    friend void audit(const Account&);
};

Account::Account(double b)
{
    balance = b;
}

void audit(const Account& a)
{
    cout << "Balance is " << a.balance << endl;   // allowed: audit is a friend
}

int main()
{
    Account acct(250.0);
    audit(acct);
    return 0;
}
```

**Real life example:** A trusted friend with a spare key to your house.

---

## Part 3: Memberwise Assignment

- `=` copies an object **member by member**: `instance2 = instance1;`
- Also works at initialization: `Rectangle r2 = r1;`

---

## Part 4: Copy Constructors

- **Copy constructor:** a constructor used when a new object is created as a copy of another object of the same class
- The **default** copy constructor copies field to field, which works fine **unless the class has a pointer**
- With a pointer, both objects point to the **same** memory, so changing one changes the other (a **shallow copy**)
- **Programmer defined copy constructor:** takes a **`const` reference** to the object and allocates **new** memory (a **deep copy**)

```cpp
#include <iostream>
using namespace std;

class SomeClass
{
private:
    int *value;
public:
    SomeClass(int);
    SomeClass(const SomeClass&);
    ~SomeClass();
    int getVal() const { return *value; }
    void setVal(int v) { *value = v; }
};

SomeClass::SomeClass(int val)
{
    value = new int;
    *value = val;
}

SomeClass::SomeClass(const SomeClass& obj)
{
    value = new int;
    *value = *obj.value;          // copy the VALUE, not the address
}

SomeClass::~SomeClass()
{
    delete value;
}

int main()
{
    SomeClass object1(5);
    SomeClass object2 = object1;   // copy constructor runs
    object2.setVal(13);
    cout << object1.getVal() << endl;   // still 5
    cout << object2.getVal() << endl;   // 13
    return 0;
}
```

- The parameter must be a **reference** (passing by value would call the copy constructor forever). Make it `const` so the original cannot be changed by accident.
- (One slide writes `*value = obj.value;`. It must be `*value = *obj.value;`.)

**Real life example:** Shallow copy is giving a friend your house key. Deep copy is building them their own house.

---

## Part 5: The `this` Pointer

- A hidden pointer available in every **non static** member function
- It points to **the object that called the function**: in `student1.getStudentName()`, `this` points to student1

---

## Part 6: Operator Overloading

- Redefine operators like `=`, `+`, `-` for your class. The function is named **`operator`** plus the symbol: `operator+`, `operator=`
- The prototype goes in the class. The **left side object calls it**: `object1 = object2;` is `object1.operator=(object2);`
- Returning `*this` by reference allows chaining: `object1 = object2 = object3;`

```cpp
#include <iostream>
#include <cmath>
using namespace std;

class Point2d
{
private:
    int x, y;
public:
    Point2d(int, int);
    double operator-(const Point2d&) const;
};

Point2d::Point2d(int a, int b)
{
    x = a;
    y = b;
}

double Point2d::operator-(const Point2d& right) const
{
    return sqrt(pow(x - right.x, 2) + pow(y - right.y, 2));
}

int main()
{
    Point2d point1(2, 2), point2(4, 4);
    cout << point2 - point1 << endl;    // 2.82843, the distance
    return 0;
}
```

**Rules:**
- You can change what an operator means, but **not how many operands** it has
- These **cannot** be overloaded: `?:` `.` `.*` `::` `sizeof`
- `++` and `--` are overloaded differently for prefix and postfix (postfix takes a dummy `int` parameter)
- Relational operators should return `bool`
- `<<` and `>>` must take and return a **reference** to `ostream`/`istream` (usually written as friends)
- **`[]`** can make a class act like an array with bounds checking. It returns a **reference**.

**Real life example:** Teaching a calculator's plus button to add a new kind of number.

---

## Part 7: Object Conversion

Write an operator function to convert an object to another type. **No return type is written.**

```cpp
#include <iostream>
using namespace std;

class FeetInches
{
private:
    int feet;
    int inches;
public:
    FeetInches(int, int);
    operator int() const { return feet; }
};

FeetInches::FeetInches(int f, int i)
{
    feet = f;
    inches = i;
}

int main()
{
    FeetInches distance(6, 2);
    int d = distance;          // calls operator int()
    cout << d << endl;         // 6
    return 0;
}
```

---

## Part 8: Aggregation

- **Aggregation:** a class has an object of another class **as a member**
- Models a **"has a"** relationship: a Course **has a** Instructor and **has a** TextBook

```cpp
#include <iostream>
#include <string>
using namespace std;

class Instructor
{
private:
    string name;
public:
    Instructor(string);
    string getName() const { return name; }
};

Instructor::Instructor(string n)
{
    name = n;
}

class Course
{
private:
    string courseName;
    Instructor teacher;           // Course HAS AN Instructor
public:
    Course(string, string);
    void print() const { cout << courseName << " taught by " << teacher.getName() << endl; }
};

Course::Course(string c, string t) : teacher(t)
{
    courseName = c;
}

int main()
{
    Course cs("Programming II", "Dr. Smith");
    cs.print();
    return 0;
}
```

**Real life example:** A car **has an** engine. The engine is its own thing, but it lives inside the car.

---

## Part 9: Lvalues, Rvalues, and Move Semantics

- **Temporary value:** a value made during an expression and thrown away after, like the 12 in `x = 2 * 6;`
- **Lvalue:** a value that **persists** beyond the statement and has a **name** (a variable)
- **Rvalue:** a **temporary** value that cannot be used past the statement that made it
- **Rvalue reference (`&&`):** a reference that can refer **only to temporaries**
- **Move semantics:** a **move constructor** `MyClass(MyClass&&)` and **move assignment operator** **steal** the temporary's resources (like its pointer) instead of copying them, which is faster

**Rule:** any class with a pointer to outside data should have a **copy constructor, move constructor, copy assignment operator, and move assignment operator** (and a destructor).

**Real life example:** Copying is photocopying a whole book. Moving is just handing the book over, since the old owner was going to throw it away anyway.

---

## Part 10: Default Operations, `= default`, and `= delete`

The compiler automatically writes: a **default constructor**, **copy constructor**, **copy assignment operator**, **move constructor**, and **destructor**. If you write any of these yourself, it may stop providing some of the defaults.

- **`= default`:** asks the compiler to generate one: `MyClass() = default;`
- **`= delete`:** forbids one: `MyClass(const MyClass&) = delete;` (now objects cannot be copied)

```cpp
#include <iostream>
using namespace std;

class MyClass
{
private:
    int mydata = 0;
public:
    MyClass() = default;
    MyClass(const MyClass&) = delete;              // no copying allowed
    MyClass& operator=(const MyClass&) = delete;
    int getMyData() const { return mydata; }
};

int main()
{
    MyClass a;
    // MyClass b = a;   // compile error: copy constructor is deleted
    cout << a.getMyData() << endl;
    return 0;
}
```
