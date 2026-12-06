# Chapter 11: Structured Data

[Back to index](README.md)

---

## Part 1: Abstract Data Types and Abstraction

- **Abstraction:** a definition that captures general characteristics without details. An abstract triangle is a 3 sided polygon; a specific one might be scalene, isosceles, or equilateral.
- **Data type:** defines what values a variable can store and what operations can be done on them
- **Abstract Data Type (ADT):** a programmer made type that specifies values and operations. The user does **not** need to know how it is stored inside.

**Real life example:** Driving a car. You know the steering wheel and pedals (the operations) without knowing how the engine works (the implementation).

---

## Part 2: Structures

- **Structure (`struct`):** groups multiple variables, of different types, under one name
- The name is the **structure tag**, and the variables inside are **members**

```cpp
#include <iostream>
#include <string>
using namespace std;

struct Student
{
    int studentID;
    string name;
    short yearInSchool;
    double gpa;
};

int main()
{
    Student bill;                 // now memory exists
    bill.studentID = 14579;
    bill.name = "Bill";
    bill.yearInSchool = 2;
    bill.gpa = 3.75;
    cout << bill.name << " " << bill.gpa << endl;
    return 0;
}
```

**Rules:**
- A **semicolon** after the closing `}`
- Names usually start with an uppercase letter
- Same type members can share a line: `string name, address;`
- The declaration does **not** create memory. A variable like `Student bill;` does.

**Real life example:** A contact card holding name, number, and email together.

---

## Part 3: The Dot Operator, Displaying, and Comparing

- Use **`.`** to reach a member: `cin >> stu1.studentID;`, `getline(cin, stu1.name);`, `stu1.gpa = 3.75;`
- **Displaying:** `cout << bill;` does **not** work. Print each member.
- **Comparing:** `if (bill == william)` does **not** work. Compare members: `if (bill.studentID == william.studentID)`

---

## Part 4: Initializing a Structure

- At definition: `Student s = {11465, "Joan", 2, 3.75};`
- Member by member afterward: `s.name = "Joan";`
- **Partial:** `Student bill = {14579};` (the rest become 0 or empty)
- You **cannot skip** a member: `{1234, "John", , 2.83}` is illegal
- You cannot give values inside the struct declaration in this chapter's rules, since it does not allocate memory

---

## Part 5: Arrays of Structures

Replace parallel arrays with one array of structs:

```cpp
#include <iostream>
#include <string>
using namespace std;

struct Student
{
    int studentID;
    string name;
};

int main()
{
    const int NUM_STUDENTS = 3;
    Student stuList[NUM_STUDENTS] = { {101, "Ana"}, {102, "Ben"}, {103, "Cal"} };
    for (int i = 0; i < NUM_STUDENTS; i++)
        cout << stuList[i].studentID << " " << stuList[i].name << endl;
    return 0;
}
```

**Real life example:** One folder per student instead of separate piles of names, IDs, and GPAs that must stay in the same order.

---

## Part 6: Nested Structures

A struct can contain another struct. Use the dot more than once, outside in.

```cpp
#include <iostream>
#include <string>
using namespace std;

struct PersonInfo
{
    string name, address, city;
};

struct Student
{
    int studentID;
    PersonInfo pData;
};

int main()
{
    Student s;
    s.studentID = 2001;
    s.pData.name = "Joanne";
    s.pData.city = "Tulsa";
    cout << s.pData.name << " lives in " << s.pData.city << endl;
    return 0;
}
```

---

## Part 7: Structures and Functions

- Pass one member: `computeGPA(stu.gpa);`
- Pass the whole struct: `showData(stu);`

| Way | Effect |
|-----|--------|
| By value | Copies the whole struct, which is slow and wastes space |
| By reference `&` | Fast, but the function can change it |
| By **const reference** | Fast **and** read only, the best choice for display functions |

A function can **return** a struct. It builds a local one and returns it.

```cpp
#include <iostream>
#include <string>
using namespace std;

struct Student
{
    int studentID;
    double gpa;
};

Student getStudentData();
void showData(const Student&);

int main()
{
    Student stu1 = getStudentData();
    showData(stu1);
    return 0;
}

Student getStudentData()
{
    Student tempStu;
    cout << "Enter ID and GPA: ";
    cin >> tempStu.studentID >> tempStu.gpa;
    return tempStu;
}

void showData(const Student& s)
{
    cout << "ID: " << s.studentID << " GPA: " << s.gpa << endl;
}
```

**Real life example:** By value is a photocopy. By reference is the original. By const reference is letting someone read the original without a pen.

---

## Part 8: Structured Binding (C++17)

Unpacks a struct's members into separate variables, in order:

```cpp
#include <iostream>
#include <string>
using namespace std;

struct Automobile
{
    string make;
    int year;
    double mileage;
};

int main()
{
    Automobile car = { "Porsche", 2020, 12400.0 };
    auto [first, second, third] = car;
    cout << first << endl << second << endl << third << endl;
    return 0;
}
```

---

## Part 9: Pointers to Structures

- `Student *stuPtr = &stu1;`
- `(*stuPtr).studentID` needs the parentheses, because `.` runs before `*`
- **Structure pointer operator `->`:** `stuPtr->studentID` is the cleaner way to write it

```cpp
#include <iostream>
#include <string>
using namespace std;

struct Student
{
    int studentID;
    string name;
};

int main()
{
    Student stu1 = {555, "Dallas"};
    Student *stuPtr = &stu1;
    cout << (*stuPtr).studentID << endl;   // 555
    cout << stuPtr->name << endl;          // Dallas
    return 0;
}
```

**Trap to remember:** `*stuPtr.studentID` does not compile.

**Real life example:** The pointer is the address on paper, and `->` means "go to that house and open this door."

---

## Part 10: Enumerated Data Types (`enum`)

- **Enumerated data type:** a programmer defined type made of **enumerators**, which are named integer constants starting at **0**
- `enum Day { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY };` gives MONDAY = 0 up to FRIDAY = 4
- Enumerators are **not strings**, so no quotes
- Define a variable: `Day workDay = WEDNESDAY;`

**Rules:**
- int to enum: `workDay = 3;` is an **error**. Cast it: `workDay = static_cast<Day>(3);`
- enum to int is fine: `int x = THURSDAY;` gives 3
- Enumerators can be compared: `if (FRIDAY > MONDAY)`
- Math: `day2 = day1 + 1;` fails, so use `day2 = static_cast<Day>(day1 + 1);`
- They can be array subscripts: `sales[MONDAY] = 1525.0;`
- **`++` does not work** on an enum variable. Loop with a cast:

```cpp
#include <iostream>
using namespace std;

enum Day { MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY };

int main()
{
    const int NUM_DAYS = 5;
    double sales[NUM_DAYS] = {1525.0, 1896.5, 1975.63, 1678.33, 1498.52};
    double total = 0;
    for (Day workDay = MONDAY; workDay <= FRIDAY; workDay = static_cast<Day>(workDay + 1))
        total += sales[workDay];
    cout << "Total sales: " << total << endl;
    return 0;
}
```

- **Anonymous enum:** no type name, just constants: `enum { ROOSEVELT, TAFT };`
- Declare the type and a variable together: `enum Car { PORSCHE, FERRARI, JAGUAR } sportsCar;`
- Enumerators must be **unique in the same scope** (two plain enums cannot both have ROOSEVELT)

---

## Part 11: Strongly Typed `enum class` (C++11)

- Lets two enums share an enumerator name
- Use the type name and `::`: `Presidents::ROOSEVELT`
- Get the int with a cast: `static_cast<int>(Presidents::ROOSEVELT)`

```cpp
#include <iostream>
using namespace std;

enum class Presidents { MCKINLEY, ROOSEVELT, TAFT };
enum class VicePresidents { ROOSEVELT, FAIRBANKS, SHERMAN };

int main()
{
    Presidents prez = Presidents::ROOSEVELT;
    VicePresidents vp = VicePresidents::ROOSEVELT;
    cout << static_cast<int>(prez) << " " << static_cast<int>(vp) << endl;   // 1 0
    return 0;
}
```

**Real life example:** Two schools can both have a "Room 101" because you say which school first.
