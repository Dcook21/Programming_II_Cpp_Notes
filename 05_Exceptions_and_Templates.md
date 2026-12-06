# 5. Exceptions and Templates (Chapter 16)

[Back to index](README.md)

---

## Part 1: try, throw, catch

**What it is:**
- `throw`: signals an error
- `try`: wraps code that might throw
- `catch (type)`: handles a thrown value of that **type**

When `throw` runs, the rest of the try block is **skipped**, the matching catch runs, and the program continues **after the catch**.

```cpp
double divide(int a, int b)
{
    if (b == 0)
        throw "ERROR: Cannot divide by zero.";
    return static_cast<double>(a) / b;
}
```

**Real life example:** A fire alarm. Everyone stops, leaves the room, goes to the meeting spot (catch), and the day continues after.

---

## Part 2: Why Exceptions Beat Return Codes

**What it is:**
1. A return code like -1 can be **ignored**. An exception cannot; uncaught means the program ends.
2. -1 might be a **real** answer. An exception is a separate signal.
3. Detection (`throw`) is separated from recovery (`catch`), so normal code stays clean.
4. The error travels up automatically to the nearest matching catch.

**Real life example:** A smoke detector vs remembering to check every room by hand.

---

## Part 3: Catch Matches by Type

**Trap to remember:** `throw OverdrawnException();` will **not** be caught by `catch (int e)`. No matching type means the program **terminates**.

---

## Part 4: Stack Unwinding

**What it is:** As an exception travels up the call stack, every function it leaves ends immediately, and their local objects are destroyed in reverse order. Their destructors run, so files close and memory is freed.

**Trap to remember:** Objects declared **inside** the try block are gone after the catch. Declare anything you need afterward **before** the try.

**Real life example:** Evacuating a building. Everyone leaves in order and turns off what they were using on the way out.

---

## Part 5: Custom Exception Classes

**What it is:** Your own class used as the thrown type, often **nested** in the class it belongs to (`Database::ConnectionError`). It can be empty (just a type) or hold a message. Inheriting from `std::exception` gives `what()` and lets a general handler catch it.

```cpp
class BankAccount
{
private:
    double balance;
public:
    class OverdrawnException : public std::exception
    {
    public:
        const char* what() const noexcept override { return "Insufficient funds"; }
    };
    BankAccount(double);
    void withdraw(double);
    double getBalance() const { return balance; }
};

void BankAccount::withdraw(double amount)
{
    if (amount > balance)
        throw OverdrawnException();
    balance -= amount;
}
```
Catch it with `catch (const BankAccount::OverdrawnException& e)`.

**Traps to remember:**
- `throw OverdrawnException;` (no parentheses) names a type, not an object, so it does not compile.
- `std::bad_alloc` is thrown when `new` runs out of memory. Catch it to exit gracefully.

---

## Part 6: Function Templates

**What it is:** One function written with a **type placeholder**. The compiler makes a real version for each type you use, at **compile time**.

```cpp
template <class T>
void swapValues(T& a, T& b)
{
    T temp = a;
    a = b;
    b = temp;
}
```
**Template argument deduction:** the compiler figures out `T` from the arguments. `add(2.5, 4.0)` makes T = **double**.

**Real life example:** A cookie cutter that works on any dough.

---

## Part 7: Overloading Templates

**What it is:** More than one template with the same name and different parameters.
```cpp
template <class T1, class T2>
double maximum(T1 a, T2 b)
{
    return (a > b) ? a : b;
}
```
`maximum(5, 3.7)` fails with only the one type version (T cannot be both int and double). The two type version handles it.

**Real life example:** A phone charger with different tips. Each phone gets the tip that fits.

---

## Part 8: Class Templates

**What it is:** A class written once with type placeholders:
```cpp
template <class T>
class Stack
{
private:
    T items[100];
    int top;
public:
    void push(T item);
};
```
Writing `Stack<double> s;` is called **type instantiation**. The compiler generates a full class with every T replaced, so `push` takes a `double`. Each version is its own type: you cannot push a string onto a `Stack<int>`.

**Why:** one template replaces IntStack, StringStack, DoubleStack. Fix a bug once and every version is fixed. This is how `vector<T>` works.

**Real life example:** One shipping box design, with a label saying what goes inside each box.

---

## Part 9: Class Template Inheritance

**What it is:** A derived template passes its type up to the base template:
```cpp
template <typename T>
class SortedCollection : public Collection<T>
{
public:
    void sort();
};
```
Write `Collection<T>`, not `Collection`. Then a `SortedCollection<int>` is built on a `Collection<int>`, so the types stay consistent. The derived class can **add** features (Stack adds push/pop) or **specialize** one (Circle changes how it draws).

**Real life example:** A base soup recipe with a special version. Whatever ingredient you pick, the base recipe uses the same one underneath.
