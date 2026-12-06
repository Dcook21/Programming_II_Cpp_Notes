# 2. Advanced Classes: Static Members, Copying, and Operators

[Back to index](README.md)

---

## Part 1: Static Member Variables

**What it is:** A normal (instance) member gets its own copy inside **every** object. A `static` member has **one copy shared by the whole class**, no matter how many objects exist. It lives for the entire program.

Two steps are required:
1. **Declare** it inside the class: `static int count;`
2. **Define** it outside the class (this creates the memory): `int Counter::count = 0;`

**Real life example:** Each student has their own notebook (instance member), but the whole class shares one whiteboard (static member). Write on the whiteboard and everyone sees it.

**Code piece (my style):**
```cpp
class Counter
{
private:
    static int count;
public:
    Counter();
    static int getCount() { return count; }
};

int Counter::count = 0;

Counter::Counter()
{
    count++;
}
```
After `Counter a, b, c;`, `Counter::getCount()` returns **3**.

**Traps to remember:**
- Forgetting the outside definition causes a **link error**.
- Without `static`, every object has its own `count` and each one says 1.

---

## Part 2: Static Member Functions

**What it is:** A static function belongs to the class, not to an object.
- Call it with the class name: `Counter::getCount()` (works even before any object exists).
- It has **no `this` pointer**, so it can only use **static** members.

**Real life example:** An attendance clicker at the door. It counts everyone, but it does not belong to any one person.

---

## Part 3: Memberwise Copy (Shallow Copy)

**What it is:** If you do not write a copy constructor, C++ copies every member value by value. For a pointer, that copies the **address**, not the data. Now two objects point to the **same** heap memory. This is called **pointer aliasing**.

**What goes wrong:**
1. Changing data through one object changes the other.
2. When one object is destroyed, its destructor deletes the shared memory, and the other object is left with a **dangling pointer**.
3. When the second object is destroyed, it deletes the same memory again: **double delete** crash.

**Real life example:** Two roommates sharing one house key, both thinking it is theirs. When one moves out and turns in the key, the other is locked out.

---

## Part 4: Copy Constructor (Deep Copy)

**What it is:** A constructor that builds a new object as a copy of another. For classes with pointers, it must allocate **new** memory and copy the **values**.

The parameter **must be a reference** (`const Buffer&`). Passing by value would call the copy constructor again forever. `const` promises not to change the original.

**Code piece:**
```cpp
Buffer::Buffer(const Buffer& other)
{
    size = other.size;
    data = new int[size];
    for (int i = 0; i < size; i++)
        data[i] = other.data[i];
}
```

**Real life example:** Shallow copy = giving a friend your house key. Deep copy = building them their own identical house.

---

## Part 5: Operator Overloading Basics

**What it is:** Writing a function named `operator+`, `operator[]`, etc. so built in operators work on your class. It gives existing operators a new meaning for your type. It cannot invent new operators.

When the operator is a member function, the **left side object calls it**:
- `c1 + c2` becomes `c1.operator+(c2)`
- Inside, `this` points to **c1**, and `c2` is the parameter.
- `a - b` means `this` is **a**.

**Real life example:** Teaching a calculator a new type of number. The plus button is the same, but now it knows how to add complex numbers.

---

## Part 6: The `this` Pointer

**What it is:** A hidden pointer inside every **non static** member function that points to the object that called the function.

**Real life example:** When you say "my phone," "my" points to you, the person talking.

---

## Part 7: Overloading `<<`

**What it is:** Lets you write `cout << student;` instead of printing every getter. It is written as a **non member** (usually a `friend`) because the left side is the `ostream`, not your object. It returns the stream by reference so you can chain `cout << s1 << s2;`.

```cpp
ostream& operator<<(ostream& out, const Student& s)
{
    out << s.getName() << " " << s.getID();
    return out;
}
```

**Real life example:** A business card. Everything is formatted once and handed over the same way every time.

---

## Part 8: Copy Assignment Operator `operator=`

**What it is:** Runs on `buf1 = buf2;` when **both objects already exist**. For classes with pointers you need a deep copy here too.

**The 4 steps:**
1. Signature: `Buffer& operator=(const Buffer& other)`
2. **Self assignment check:** `if (this != &other)`
3. Free old memory with `delete[]`, allocate new, copy each value
4. `return *this;` so chaining `a = b = c` works

```cpp
Buffer& Buffer::operator=(const Buffer& other)
{
    if (this != &other)
    {
        delete[] data;
        size = other.size;
        data = new int[size];
        for (int i = 0; i < size; i++)
            data[i] = other.data[i];
    }
    return *this;
}
```

**Real life example:** Replacing your folder's papers with copies of your friend's. Check it is not already your folder, empty yours, copy theirs, hand your folder back.

**Traps to remember:**
- No self check: `a = a;` deletes its own data then copies from freed memory.
- `data = other.data;` is a shallow copy, which leaks and shares memory.
- `delete data;` on an array should be `delete[] data;`.

---

## Part 9: Type Conversion Operators

**What it is:** A member function that converts your object into another type. **No return type is written**, because the name says it.

```cpp
operator double() const { return degrees; }
```

With that, `double result = m + 2.0;` works: the compiler calls `operator double()` automatically on `m`, then does normal addition. If `m` holds 7.5, `result` is **9.5**. `m` itself does not change.

If it is marked `explicit`, you must cast: `static_cast<double>(m) + 2.0`.

**Real life example:** A travel power adapter. Your device stays the same, but it can plug into a different outlet.
