# Chapter 17: The Standard Template Library (STL)

[Back to index](README.md)

---

## Part 1: What the STL Is

**STL (Standard Template Library):** a big library of ready made **templates** for classes and functions (the templates from Ch16, already written for you).

Three categories:
- **Containers:** class templates that **store and organize data**
- **Iterators:** objects that **act like pointers** to reach the elements in a container
- **Algorithms:** function templates that **do work** on container elements (sort, search, count)

**Real life example:** A kitchen. Containers are the cabinets and fridge, iterators are your hands reaching for items, and algorithms are the recipes.

### Kinds of containers

| Kind | Meaning | Examples |
|------|---------|----------|
| **Sequence** | stored in order, like an array | `array`, `vector`, `deque`, `list` |
| **Associative** | stored in a non sequential way so **finding** is faster | `set`, `map`, `multiset`, `multimap`, and the `unordered_` versions |
| **Adapters** | built on top of other containers | `stack`, `queue`, `priority_queue` |

---

## Part 2: The `array` Class

- `#include <array>`
- A **fixed size** container of one data type. Give the type and the size: `array<int, 5> numbers;`
- Has `size()`, and `[]` works like a normal array
- **`[]` does no bounds checking.** Use `at()` for checking.

```cpp
#include <iostream>
#include <array>
#include <string>
using namespace std;

int main()
{
    array<string, 3> names = {"Sarah", "William", "Alfredo"};
    for (size_t i = 0; i < names.size(); i++)
        cout << names[i] << endl;
    return 0;
}
```

---

## Part 3: Iterators

- **Iterator:** an object that works like a **pointer** to access a container's elements. It uses `*`, `->`, `=`, `==`, `!=`, `++`, `--`, `+`, `-`.
- Define it with the container type: `array<string, 3>::iterator it;` or just `auto it = names.begin();`
- **`begin()`** points to the **first** element. **`end()`** points to the spot **after the last** element (it is not a real element).

| Type | Functions | Access |
|------|-----------|--------|
| **Mutable** `iterator` | `begin()` / `end()` | read and write |
| **Constant** `const_iterator` | `cbegin()` / `cend()` | read only |
| **Reverse** `reverse_iterator` | `rbegin()` / `rend()` | goes **backward**: `++` moves toward the front |

Reverse iterators work with: array, deque, list, map, multimap, multiset, set, vector.

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main()
{
    vector<int> nums = {1, 2, 3, 4, 5};

    for (auto it = nums.begin(); it != nums.end(); it++)
        *it = *it * 10;                 // mutable: changes values

    for (auto it = nums.crbegin(); it != nums.crend(); it++)
        cout << *it << " ";             // 50 40 30 20 10
    cout << endl;
    return 0;
}
```

**Trap to remember:** Never dereference `end()`. It is one spot past the last element.

**Real life example:** An iterator is your finger moving down a list. `end()` is the blank line under the last name.

---

## Part 4: The `vector` Class

- `#include <vector>`. A sequence container like an array, but **dynamic in size**.

| Constructor | Result |
|-------------|--------|
| `vector<int> v;` | empty |
| `vector<int> v(10);` | 10 default elements |
| `vector<int> v(10, 7);` | 10 elements, each 7 |
| `vector<int> v(it1, it2);` | copies a range from another container |
| `vector<int> v(v2);` | copy of v2 |
| `vector<int> v = {1, 2, 3};` | initializer list (C++11) |

| Function | Job |
|----------|-----|
| `push_back(x)` | add to the end |
| `at(i)` | get element i **with bounds checking** (throws `out_of_range`) |
| `insert(it, x)` | insert x **before** the spot `it` points to |
| `insert(it, n, x)` | insert n copies of x |
| `insert(it, first, last)` | insert a range |
| `emplace(it, args)` | build an object in place at a spot |
| `emplace_back(args)` | build an object in place at the end |

**Emplacement (C++11):** `insert` and `push_back` can create **temporary** objects. `emplace` and `emplace_back` take the **constructor arguments** and build the object directly inside the vector, which is faster.

```cpp
#include <iostream>
#include <vector>
#include <string>
using namespace std;

class Product
{
private:
    string name;
    int units;
public:
    Product(string, int);
    string getName() const { return name; }
    int getUnits() const { return units; }
};

Product::Product(string n, int u)
{
    name = n;
    units = u;
}

int main()
{
    vector<Product> products;
    products.emplace_back("T-Shirt", 20);     // no temporary object
    products.emplace_back("Hoodie", 12);
    products.push_back(Product("Cap", 30));   // makes a temporary first

    auto it = products.begin() + 1;
    products.emplace(it, "Socks", 50);        // insert before Hoodie

    for (const Product& p : products)
        cout << p.getName() << ": " << p.getUnits() << endl;
    return 0;
}
```

**Real life example:** `push_back` is building furniture in the garage and carrying it in. `emplace_back` is building it right in the room.

---

## Part 5: `map`, `multimap`, and `unordered_map`

- **Map:** an associative container of **key value pairs**. Use the **key** to look up the **value**.
- `#include <map>`. **Keys are unique** and kept **sorted**.

**Real life example:** A dictionary. The word is the key and the definition is the value. Or student ID (key) to student name (value).

- Each element is a **`pair`**: a struct with **`first`** (the key) and **`second`** (the value). `make_pair(k, v)` builds one.

| Operation | Example | Note |
|-----------|---------|------|
| Initialize | `map<int, string> m = {{101, "Chris"}, {102, "Jess"}};` | |
| `[]` | `m[110] = "Beth";` | adds, **or changes** the value if the key exists |
| `insert` | `m.insert(make_pair(111, "Jake"));` | does **nothing** if the key exists |
| `emplace` | `m.emplace(112, "Emily");` | does nothing if the key exists |
| `at` | `m.at(101)` | throws if the key is missing |
| `count` | `m.count(103)` | 1 if found, 0 if not |
| `erase` | `m.erase(102);` | delete by key |

```cpp
#include <iostream>
#include <map>
#include <string>
using namespace std;

int main()
{
    map<int, string> employees = {{101, "Chris Jones"}, {102, "Jessica Smith"}};
    employees[103] = "Amanda Stevens";
    employees.emplace(104, "Will Osborn");
    employees.erase(102);

    if (employees.count(103))
        cout << employees.at(103) << endl;
    else
        cout << "Employee not found." << endl;

    for (auto [id, name] : employees)          // structured binding (C++17)
        cout << "ID: " << id << " Name: " << name << endl;
    return 0;
}
```

- Map iterators point to a `pair`: `it->first`, `it->second`
- **Objects as values:** the class needs a **default constructor**
- **Objects as keys:** the class needs the **`<` operator** overloaded (so the map can sort)

| Class | Difference |
|-------|-----------|
| **`unordered_map`** (`<unordered_map>`) | keys **not sorted**, but **faster**. Use it for lots of searches when order does not matter. |
| **`multimap`** (`<map>`) | allows **duplicate keys** (one person, many phone numbers). **No `[]`**, so use `insert`/`emplace`. `count(key)` gives how many. `find(key)` gives the first match. `equal_range(key)` gives a pair of iterators for all matches. `erase(key)` deletes all matches. |
| **`unordered_multimap`** | duplicate keys, not sorted, faster |

---

## Part 6: `set`, `multiset`, and `unordered_set`

- **Set:** like a math set. **Every element is unique**, and they are **sorted ascending** automatically. `#include <set>`
- `set<int> numbers = {1, 1, 2, 3, 3};` holds only 1, 2, 3
- `insert(x)` adds. `count(x)` returns 1 or 0. `find(x)` returns an iterator, or `end()` if not found.
- **Objects in a set:** the class needs `<` overloaded

```cpp
#include <iostream>
#include <set>
#include <string>
using namespace std;

int main()
{
    set<string> names = {"Joe", "Karen", "Lisa", "Jackie", "Joe"};
    auto iter = names.find("Karen");
    if (iter != names.end())
        cout << *iter << " was found." << endl;
    else
        cout << "Karen was not found." << endl;

    for (const string& n : names)
        cout << n << endl;       // sorted, Joe only once
    return 0;
}
```

| Class | Difference |
|-------|-----------|
| **`multiset`** (`<set>`) | allows duplicates. `count` can be more than 1. |
| **`unordered_set`** (`<unordered_set>`) | not sorted, faster |
| **`unordered_multiset`** (`<unordered_set>`) | duplicates, not sorted, faster |

**Real life example:** A set is a guest list at the door. Each name gets in once, and the list is alphabetical.

---

## Part 7: The `tuple` Class

- **Tuple:** one object holding **several values**, of the same or different types. `#include <tuple>`

| Task | Code |
|------|------|
| Create | `tuple<int, string, double> item(123, "USB Cable", 8.99);` or `auto t = make_tuple(97, 'A');` |
| Get by index | `get<0>(item)` (index must be a literal or const) |
| Get by type | `get<string>(item)` (only if every type is different) |
| Change | `get<2>(item) = 9.99;` |
| Assign | `tuple2 = tuple1;` (same number of elements) |
| Swap | `t1.swap(t2);` |
| Unpack | `tie(x, y, z) = t;` or `auto [x, y, z] = t;` |

```cpp
#include <iostream>
#include <tuple>
#include <string>
using namespace std;

int main()
{
    tuple<int, string, double> item(123, "USB Cable", 8.99);
    get<2>(item) = 9.99;
    auto [num, name, price] = item;
    cout << num << " " << name << " " << price << endl;
    return 0;
}
```

---

## Part 8: Algorithms

- Function templates in **`<algorithm>`** that work on a **range**: two iterators, the first element and one **past** the last
- Categories include: min/max, sorting, searching, read only sequence, copy/move, swap, replace, remove, reverse, fill, shuffle, set, transform, partition, merge, permutation, heap, lexicographical compare

| Function | Job |
|----------|-----|
| `sort(first, last)` | sort ascending |
| `binary_search(first, last, value)` | true if found (range **must be sorted**) |
| `is_permutation(first1, last1, first2)` | true if range 2 is a rearrangement of range 1 (N items have **N!** arrangements) |
| `for_each(first, last, func)` | call func on every element |
| `count_if(first, last, func)` | count elements where func returns true |
| `set_union`, `set_intersection`, `set_difference`, `set_symmetric_difference`, `includes` | math set operations on sorted ranges |

**Plugging in your own function:** many algorithms accept a function name (a function pointer).

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

bool isNegative(int);

int main()
{
    vector<int> numbers = {5, -2, 8, -7, 1};
    sort(numbers.begin(), numbers.end());
    cout << "Has 8? " << binary_search(numbers.begin(), numbers.end(), 8) << endl;
    int negatives = count_if(numbers.begin(), numbers.end(), isNegative);
    cout << "There are " << negatives << " negative elements." << endl;
    return 0;
}

bool isNegative(int n)
{
    return n < 0;
}
```

---

## Part 9: Function Objects (Functors) and Predicates

- **Function object (functor):** an object that **acts like a function**. It can be called, take arguments, and return a value.
- Make one by writing a class that **overloads `operator()`**
- **Anonymous function object:** created and used right away without a name: `IsEven()(4)`
- **Predicate:** a function or function object that returns `bool`. **Unary** takes one argument. **Binary** takes two.

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

class IsEven
{
public:
    bool operator()(int x) const { return x % 2 == 0; }
};

int main()
{
    IsEven isEven;
    cout << isEven(4) << endl;                 // 1 (true)
    vector<int> v = {1, 2, 3, 4, 6};
    cout << count_if(v.begin(), v.end(), IsEven()) << endl;   // 3, anonymous object
    return 0;
}
```

---

## Part 10: Lambda Expressions

- **Lambda:** a short way to make a function object **without writing a class**. The compiler builds the class for you.
- Format: **`[](parameter list) { function body }`**. The `[]` is the **lambda introducer**.
- Call it right away with arguments after it, or store it in a variable with `auto`

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
using namespace std;

int main()
{
    int x = 2, y = 5;
    cout << [](int a, int b) { return a + b; }(x, y) << endl;    // 7

    auto isEven = [](int n) { return n % 2 == 0; };
    vector<int> v = {1, 2, 3, 4, 5, 6};
    cout << count_if(v.begin(), v.end(), isEven) << endl;       // 3

    for_each(v.begin(), v.end(), [](int n) { cout << n * n << " "; });
    cout << endl;
    return 0;
}
```

**Functional classes:** `#include <functional>` gives ready made function object classes such as `plus<T>`, `minus<T>`, `less<T>`, `greater<T>`. Example: `sort(v.begin(), v.end(), greater<int>());` sorts descending.

**Real life example:** A functor is hiring a contractor with a business card (a named class). A lambda is asking a neighbor to do the job right now (no paperwork).
