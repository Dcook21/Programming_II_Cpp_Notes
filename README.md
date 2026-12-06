# Programming II C++ Notes

Study notes for HCSC 160 (Computer Programming II), built from the Gaddis *Starting Out with C++* slides (Chapters 1 to 20) and the Collage lessons.

Every chapter is broken down **part by part**:

1. **Definition / what it is:** the idea in plain words, with key words in bold
2. **Real life example:** something to tie it to so it sticks
3. **Code example:** a full C++ program with its `#include` lines and `using namespace std;`, written in my style (private members, constructor prototypes in the class with definitions outside using `ClassName::`, short `const` getters inline, function prototypes above `main` and definitions below, `endl` for new lines). Every example compiles with `g++ -std=c++17`.
4. **Trap to remember:** the mistake that is easy to make

Read one part at a time. Do not move on until you can explain the part out loud without looking.

## Chapter Notes (Slides)

| Ch | File | Topics |
|----|------|--------|
| 1 | [Ch01_Computers_and_Programming.md](Ch01_Computers_and_Programming.md) | Hardware, software, languages, compilers, program parts, programming process |
| 2 | [Ch02_Intro_to_Cpp.md](Ch02_Intro_to_Cpp.md) | Program structure, cout, variables, data types, identifiers, scope, arithmetic, comments, constants |
| 3 | [Ch03_Expressions_and_Interactivity.md](Ch03_Expressions_and_Interactivity.md) | cin, expressions, precedence, type conversion, casting, formatting, math library, random numbers |
| 4 | [Ch04_Making_Decisions.md](Ch04_Making_Decisions.md) | Relational operators, if/else, logical operators, switch, validation |
| 5 | [Ch05_Loops_and_Files.md](Ch05_Loops_and_Files.md) | Increment, while, do while, for, counters, sentinels, nested loops, file I/O |
| 6 | [Ch06_Functions.md](Ch06_Functions.md) | Prototypes, parameters, return, local/global/static, defaults, references, overloading |
| 7 | [Ch07_Arrays_and_Vectors.md](Ch07_Arrays_and_Vectors.md) | Arrays, range based for, parallel arrays, 2D arrays, vectors |
| 8 | [Ch08_Searching_and_Sorting.md](Ch08_Searching_and_Sorting.md) | Linear search, binary search, bubble sort, selection sort |
| 9 | [Ch09_Pointers.md](Ch09_Pointers.md) | Addresses, pointer variables, pointer math, dynamic memory, smart pointers |
| 10 | [Ch10_Characters_CStrings_and_strings.md](Ch10_Characters_CStrings_and_strings.md) | `<cctype>`, C-strings, `<cstring>`, conversions, the string class |
| 11 | [Ch11_Structured_Data.md](Ch11_Structured_Data.md) | ADTs, structs, arrays of structs, nested structs, struct pointers, enums, enum class |
| 12 | [Ch12_Advanced_File_Operations.md](Ch12_Advanced_File_Operations.md) | File modes, error bits, binary files, records, random access, `<filesystem>` |
| 13 | [Ch13_Introduction_to_Classes.md](Ch13_Introduction_to_Classes.md) | Classes, access, accessors/mutators, constructors, destructors, arrays of objects, UML |
| 14 | [Ch14_More_About_Classes.md](Ch14_More_About_Classes.md) | Static members, friends, copy constructors, operator overloading, `this`, aggregation, move semantics |
| 15 | [Ch15_Inheritance_Polymorphism_Virtual_Functions.md](Ch15_Inheritance_Polymorphism_Virtual_Functions.md) | Base and derived classes, protected, virtual functions, polymorphism, abstract classes, multiple inheritance |
| 16 | [Ch16_Exceptions_and_Templates.md](Ch16_Exceptions_and_Templates.md) | try/throw/catch, exception classes, bad_alloc, function and class templates |
| 17 | [Ch17_Standard_Template_Library.md](Ch17_Standard_Template_Library.md) | array, iterators, vector, map, set, tuple, algorithms, functors, lambdas |
| 18 | [Ch18_Linked_Lists.md](Ch18_Linked_Lists.md) | Nodes, append, insert, traverse, delete, destroy, STL list |
| 19 | [Ch19_Stacks_and_Queues.md](Ch19_Stacks_and_Queues.md) | LIFO stacks, FIFO queues, static vs dynamic, STL stack, queue, deque |
| 20 | [Ch20_Recursion.md](Ch20_Recursion.md) | Base case, factorial, GCD, Fibonacci, binary search, Towers of Hanoi, QuickSort |

## Collage Lesson Notes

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
