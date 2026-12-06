# Chapter 15: Inheritance, Polymorphism, and Virtual Functions

[Back to index](README.md)

---

## Part 1: What Is Inheritance?

- **Inheritance:** making a new class from an existing class. The new class is a **specialized version** of the existing one.
- It sets up an **"is a"** relationship: a poodle **is a** dog, a car **is a** vehicle, an UnderGrad **is a** Student.
- **Base class (parent):** the class inherited from
- **Derived class (child):** the class that inherits

```cpp
#include <iostream>
#include <string>
using namespace std;

class Student                          // base class
{
private:
    string name;
public:
    Student(string n) { name = n; }
    string getName() const { return name; }
};

class UnderGrad : public Student       // derived class
{
private:
    string major;
public:
    UnderGrad(string n, string m) : Student(n) { major = m; }
    string getMajor() const { return major; }
};

int main()
{
    UnderGrad u("Dallas", "Computer Science");
    cout << u.getName() << " studies " << u.getMajor() << endl;   // getName came from Student
    return 0;
}
```

**What a derived object has:** all members of the child class **plus** all members of the parent class.
**What it can use directly:** the public members of both (and protected members of the parent, inside the child's own functions).

**Real life example:** A Tesla is a car. It gets everything a car has (wheels, doors) and adds its own things (autopilot).

**Compare with Ch14:** inheritance is **"is a"**. Aggregation is **"has a"**.

---

## Part 2: `protected` and Base Class Access

- **`protected` member:** like private, but **derived classes can access it**
- **Base class access specifier** (the word after the colon) decides how the base members come into the child:

| Base member | `: public` | `: protected` | `: private` |
|-------------|-----------|---------------|------------|
| private | inaccessible | inaccessible | inaccessible |
| protected | protected | protected | private |
| public | **public** | protected | private |

- **`public` inheritance:** a derived object can be treated as a base object (not the other way around). This is the one you use most.
- **`protected`:** more restrictive, but derived classes still know the parent's details
- **`private`:** derived objects can **not** be treated as base objects

**Trap to remember:** Private base members are **never** directly accessible in the child, no matter which specifier you use. Use the base class getters.

**Real life example:** Private is your diary (nobody reads it). Protected is family recipes (only family can use them). Public is your front yard (anyone sees it).

---

## Part 3: Constructors and Destructors in Inheritance

- **Creating** a derived object: the **base constructor runs first**, then the derived constructor
- **Destroying** it: the **derived destructor runs first**, then the base destructor

**Real life example:** Build the foundation before the house. Tear down the house before the foundation.

**Passing arguments to the base constructor:** put it after a colon in the derived constructor's heading. This is **required** if the base class has no default constructor.

```cpp
#include <iostream>
using namespace std;

class Rectangle
{
private:
    double width;
    double length;
public:
    Rectangle(double, double);
    ~Rectangle() { cout << "Rectangle destructor" << endl; }
    double getArea() const { return width * length; }
};

Rectangle::Rectangle(double w, double len)
{
    width = w;
    length = len;
    cout << "Rectangle constructor" << endl;
}

class Square : public Rectangle
{
public:
    Square(double);
    ~Square() { cout << "Square destructor" << endl; }
};

Square::Square(double side) : Rectangle(side, side)
{
    cout << "Square constructor" << endl;
}

int main()
{
    Square sq(4);
    cout << "Area: " << sq.getArea() << endl;
    return 0;
}
```
Output: Rectangle constructor, Square constructor, Area: 16, Square destructor, Rectangle destructor.

**Constructor inheritance (C++11):** `using BaseClass::BaseClass;` inside the derived class inherits the base constructors. **Not inherited:** the default, copy, and move constructors.

---

## Part 4: Redefining Base Class Functions

- **Redefining:** a derived class function with the **same name and same parameter list** as a base class function. It replaces the base version for derived objects.
- **Not the same as overloading** (overloading needs **different** parameter lists)
- Base objects use the base version. Derived objects use the derived version.

**Problem with redefining (static binding):** if base function `x()` calls `y()`, and the derived class redefines `y()`, calling `D.x()` still runs the **base** `y()`. Calls are locked in at **compile time**.

**Class hierarchy:** a derived class can be the base for another class (GradedActivity, then PassFailActivity, then PassFailExam).

---

## Part 5: Polymorphism and Virtual Functions

- **Static binding:** the function call is matched at **compile time** (the default)
- **Dynamic binding:** the function call is matched at **run time**, based on the actual object type
- **Virtual function:** a base class function marked **`virtual`**, expected to be redefined in derived classes. It uses dynamic binding.
- A function that is virtual in the base class is **automatically virtual** in all derived classes
- **Polymorphism:** "many forms." One call works the right way for different object types.
- **Polymorphism needs a reference or a pointer.** Passing by value cuts the object down to the base type.

```cpp
#include <iostream>
using namespace std;

class GradedActivity
{
protected:
    double score;
public:
    GradedActivity(double s) { score = s; }
    virtual ~GradedActivity() { }
    virtual char getLetterGrade() const;
};

char GradedActivity::getLetterGrade() const
{
    if (score >= 90) return 'A';
    if (score >= 80) return 'B';
    if (score >= 70) return 'C';
    if (score >= 60) return 'D';
    return 'F';
}

class PassFailActivity : public GradedActivity
{
private:
    double minPassingScore;
public:
    PassFailActivity(double, double);
    char getLetterGrade() const override;
};

PassFailActivity::PassFailActivity(double mps, double s) : GradedActivity(s)
{
    minPassingScore = mps;
}

char PassFailActivity::getLetterGrade() const
{
    return (score >= minPassingScore) ? 'P' : 'F';
}

void displayGrade(const GradedActivity&);

int main()
{
    GradedActivity test(75);
    PassFailActivity lab(70, 75);
    displayGrade(test);   // C
    displayGrade(lab);    // P  (would be C without virtual)
    return 0;
}

void displayGrade(const GradedActivity& activity)
{
    cout << "Letter grade: " << activity.getLetterGrade() << endl;
}
```

**Real life example:** You press "play" on a remote. A TV plays a show, a speaker plays music. Same button, and each device does its own version at the moment you press it.

---

## Part 6: Base Class Pointers

- A **base class pointer can point to a derived object**: `GradedActivity *ptr = &lab;`
- It **only knows about base class members**, so it cannot call functions that exist only in the derived class
- Redefined functions are **ignored** through the pointer unless the base declares them `virtual`

---

## Part 7: Redefining vs Overriding

| | Redefined | Overridden |
|---|-----------|-----------|
| Base function is | **not** virtual | **virtual** |
| Binding | static (compile time) | dynamic (run time) |

---

## Part 8: Virtual Destructors, `override`, and `final`

- **Virtual destructor:** make destructors virtual in any class that might become a base class. Otherwise, `delete basePtr;` only runs the base destructor, and the derived part leaks.
- **`override` (C++11):** tells the compiler this function **must** override a base virtual function. If it does not match (a typo, a missing `const`), you get a compiler error instead of a silent bug.
- **`final` (C++11):** this function **cannot** be overridden any further

---

## Part 9: Abstract Base Classes and Pure Virtual Functions

- **Pure virtual function:** `virtual void draw() = 0;` with **no definition** in the base class. Every derived class that will have objects **must override it**.
- **Abstract base class:** has **at least one** pure virtual function. You **cannot create objects** of it. It exists only to be a base.

```cpp
#include <iostream>
using namespace std;

class Shape
{
public:
    virtual double getArea() const = 0;   // pure virtual
    virtual ~Shape() { }
};

class Circle : public Shape
{
private:
    double radius;
public:
    Circle(double r) { radius = r; }
    double getArea() const override { return 3.14159 * radius * radius; }
};

class Box : public Shape
{
private:
    double side;
public:
    Box(double s) { side = s; }
    double getArea() const override { return side * side; }
};

int main()
{
    // Shape s;   // error: Shape is abstract
    Shape *shapes[2] = { new Circle(1.0), new Box(3.0) };
    for (int i = 0; i < 2; i++)
    {
        cout << shapes[i]->getArea() << endl;
        delete shapes[i];
    }
    return 0;
}
```

**Real life example:** "Vehicle" is a category. You cannot buy just "a vehicle," you buy a car or a truck. Every real vehicle must know how to `drive()`.

---

## Part 10: Multiple Inheritance

- A derived class can have **more than one base class**: `class Cube : public Square, public RectSolid`
- Pass arguments to both: `Cube::Cube(int side) : Square(side), RectSolid(side, side, side)`
- Base constructors run in the order **listed in the class declaration**, not the order in the constructor's list
- **Problem:** both bases have a member with the same name. **Fixes:** redefine it in the derived class, or pick one with `::` (`Square::getArea()`). Otherwise it is a **compiler error** (ambiguous).

**Real life example:** A smartphone inherits from both a phone and a camera.
