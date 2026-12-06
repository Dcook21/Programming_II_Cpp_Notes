# Programming II Notes (Collage Lessons, Fall 2026)

Study notes built from every Collage lesson in HCSC 160 (Computer Programming II).
Each file is broken down **part by part**. Every part has:

1. **What it is**: the idea in plain words
2. **Real life example**: something to tie it to so it sticks
3. **Code piece**: a small piece of C++ in my style (private members, prototypes in the class, definitions outside with `ClassName::`, short `const` getters inline, `endl` for new lines)
4. **Trap to remember**: the mistake the lesson tested

Read one part at a time. Do not move on until you can explain the part out loud without looking.

| # | File | Topic |
|---|------|-------|
| 1 | [01_Classes_and_OOP.md](01_Classes_and_OOP.md) | Classes, encapsulation, constructors, destructors, arrays of objects, UML |
| 2 | [02_Advanced_Classes.md](02_Advanced_Classes.md) | Static members, copy constructors, operator overloading, `this`, conversions |
| 3 | [03_Chars_and_Strings.md](03_Chars_and_Strings.md) | `<cctype>`, C-strings, `<cstring>`, string/number conversion, `std::string` |
| 4 | [04_Structures_and_Enums.md](04_Structures_and_Enums.md) | Structs, nested structs, passing structs, pointers to structs, enums |
| 5 | [05_Exceptions_and_Templates.md](05_Exceptions_and_Templates.md) | try/throw/catch, stack unwinding, function and class templates |
| 6 | [06_Linked_Lists.md](06_Linked_Lists.md) | Nodes, traversal, insertion, deletion, destructor, doubly and circular lists |
| 7 | [07_Recursion.md](07_Recursion.md) | Base case, call stack, factorial, GCD, recursion on lists, QuickSort, recursion vs loops |

## The 10 things that came up the most

1. A class is a **blueprint**; an object is the **house built from it**.
2. Make data `private`, give public getters (marked `const`) and setters (that validate).
3. Never store a value you can calculate (no stored `area`, compute it in `getArea() const`).
4. Every `new` needs one `delete`. Arrays use `delete[]`. Set the pointer to `nullptr` after.
5. Default copy = **shallow copy** = two objects sharing one pointer = crash. Write a deep copy constructor and `operator=` with a self assignment check.
6. Object uses `.`, pointer to object uses `->`. `(*ptr).x` needs the parentheses.
7. C-strings end at `'\0'`. Always leave a slot for it. `strcpy`/`strcat` never check size.
8. A struct cannot be printed, read, or compared with `==` all at once. Go member by member.
9. Catch blocks match by **type**. No match means the program ends.
10. Recursion needs a **base case** and every call must move **closer** to it.
