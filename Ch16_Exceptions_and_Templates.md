# Chapter 16: Exceptions and Templates

[Back to index](README.md)

---

## Part 1: Exceptions

- **Exception:** an object or value that signals an error. It lets the program handle a problem in a controlled way instead of crashing.
- **Throw:** send the error signal
- **Catch / handle:** receive and process it

| Key word | Job |
|----------|-----|
| `throw` | followed by a value, throws an exception |
| `try` | a block `{ }` with code that might throw |
| `catch` | a block `{ }` right after `try` that handles a thrown exception of a matching type |

**Real life example:** A smoke detector (throw) goes off, and the fire department (catch) handles it. The rest of the house keeps running.

---

## Part 2: Flow of Control

1. The code in the `try` block runs and calls a function.
2. If the function **throws**, it stops immediately, and the `try` block is exited.
3. The `catch` blocks are checked **in order** for one whose type matches.
4. A match runs. If no exception is thrown, **all catch blocks are skipped**.

```cpp
#include <iostream>
#include <string>
using namespace std;

int totalDays(int, int);

int main()
{
    int days = 9, weeks = 2;
    try
    {
        int totDays = totalDays(days, weeks);
        cout << "Total days: " << totDays << endl;
    }
    catch (const char *msg)
    {
        cout << "Error: " << msg << endl;
    }
    return 0;
}

int totalDays(int days, int weeks)
{
    if (days < 0 || days > 7)
        throw "invalid number of days";
    return 7 * weeks + days;
}
```
Output: `Error: invalid number of days`

(The slides use `catch (char *msg)`. A string literal is `const char*`, so modern compilers need `catch (const char *msg)`.)

---

## Part 3: Exception Notes

- Built in operations like `new` can throw exceptions
- If you do not need the thrown value, leave off the name, but keep the type: `catch (bad_alloc)`
- **Uncaught exceptions:** thrown outside a `try` block, or no `catch` matches the type. Then **the program terminates**.
- After a catch, the program **cannot go back** to the throw point. It continues after the last catch block.
- Objects created in the `try` block are **destroyed** when an exception is thrown

---

## Part 4: Exception Classes

- A class can define its own **exception class** (inside the class) and throw it from member functions
- An exception class with **no members** just signals the error. One **with members** carries error data to the catch block.
- A class can have **more than one** exception class

```cpp
#include <iostream>
using namespace std;

class Rectangle
{
private:
    double width;
public:
    class NegativeWidth
    {
    private:
        double value;
    public:
        NegativeWidth(double v) { value = v; }
        double getValue() const { return value; }
    };
    void setWidth(double);
    double getWidth() const { return width; }
};

void Rectangle::setWidth(double w)
{
    if (w < 0)
        throw NegativeWidth(w);
    width = w;
}

int main()
{
    Rectangle r;
    try
    {
        r.setWidth(-5);
    }
    catch (const Rectangle::NegativeWidth& e)
    {
        cout << "Error: " << e.getValue() << " is a negative width." << endl;
    }
    return 0;
}
```

---

## Part 5: Nested `try` Blocks, Rethrowing, `bad_alloc`, and `noexcept`

- `try`/`catch` can sit inside another `try` block
- An inner catch can **rethrow** with a bare `throw;` to pass the exception up to an outer catch
- **`bad_alloc`:** thrown when `new` cannot allocate memory (`#include <new>`)
- **`noexcept` (C++11):** says a function does not throw exceptions. It mainly helps the compiler make faster code: `void sayHello() noexcept`

```cpp
#include <iostream>
#include <new>
using namespace std;

int main()
{
    try
    {
        double *ptr = new double[10];
        cout << "Memory allocated." << endl;
        delete [] ptr;
    }
    catch (bad_alloc)
    {
        cout << "Insufficient memory." << endl;
    }
    return 0;
}
```

---

## Part 6: Function Templates

- **Function template:** a **pattern** for a function that works with many data types
- Written with a **type parameter** (like `T`) in place of a real type
- When called, the **compiler generates** a real function for the argument's type
- The template itself uses **no memory** and makes no code until it is called

```cpp
#include <iostream>
using namespace std;

template <typename T>
T times10(T num)
{
    return 10 * num;
}

template <typename T1, typename T2>
double mpg(T1 miles, T2 gallons)
{
    return miles / gallons;
}

int main()
{
    int ival = 3;
    double dval = 2.55;
    cout << times10(ival) << endl;     // 30
    cout << times10(dval) << endl;     // 25.5
    cout << mpg(300, 12.5) << endl;    // 24
    return 0;
}
```

**Rules:**
- Multiple types: `template <typename T1, typename T2>`
- Templates can be **overloaded** if each has a unique parameter list
- **Every type** in the template prefix must be used in the definition
- Templates must be **defined before they are called** (put the whole template above `main`)
- If you pass a class object, every operator the template uses must work for that class (overload them if not)
- **How to write one:** write the function with normal types first, then add the template prefix and replace the types with `T`

**Real life example:** A cookie cutter. Same shape, and you can use it on sugar dough, chocolate dough, or gingerbread.

---

## Part 7: Class Templates

- A class can be a template too. You supply the type **when you create the object**: `Grade<int>`, `Grade<double>`

```cpp
#include <iostream>
using namespace std;

template <class T>
class Grade
{
private:
    T score;
public:
    Grade(T);
    void setGrade(T s) { score = s; }
    T getGrade() const { return score; }
};

template <class T>
Grade<T>::Grade(T s)
{
    score = s;
}

int main()
{
    Grade<int> test(95);
    Grade<double> quiz(8.5);
    cout << test.getGrade() << endl;
    cout << quiz.getGrade() << endl;
    return 0;
}
```

**Class templates and inheritance:** a class template can inherit from another class template. Use `<T>` everywhere the base name appears:

```cpp
#include <iostream>
using namespace std;

template <class T>
class Rectangle
{
protected:
    T width;
    T length;
public:
    Rectangle(T w, T len) { width = w; length = len; }
    T getArea() const { return width * length; }
};

template <class T>
class Square : public Rectangle<T>
{
public:
    Square(T side) : Rectangle<T>(side, side) { }
};

int main()
{
    Square<int> s(4);
    Square<double> d(1.5);
    cout << s.getArea() << endl;    // 16
    cout << d.getArea() << endl;    // 2.25
    return 0;
}
```

**Trap to remember:** Member functions defined outside a class template need **`template <class T>`** above them and **`ClassName<T>::`** in front of the name.
