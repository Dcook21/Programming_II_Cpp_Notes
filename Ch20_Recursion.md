# Chapter 20: Recursion

[Back to index](README.md)

---

## Part 1: What Recursion Is

- **Recursive function:** a function that **calls itself**
- Each call runs a **new copy** of the function with **its own** parameters and local variables
- When a copy finishes, it **returns to the copy that called it**. When the first copy finishes, it returns to the code that made the first call.

```cpp
#include <iostream>
using namespace std;

void countDown(int);

int main()
{
    countDown(2);
    return 0;
}

void countDown(int num)
{
    if (num == 0)
        cout << "Blastoff!" << endl;
    else
    {
        cout << num << "..." << endl;
        countDown(num - 1);       // recursive call
    }
}
```

**What happens:** `countDown(2)` prints 2..., calls `countDown(1)`, which prints 1..., calls `countDown(0)`, which prints Blastoff! and returns. Then `countDown(1)` returns, then `countDown(2)` returns to main.

**Real life example:** Russian nesting dolls. You open each doll to find a smaller one, until you reach the smallest one that does not open.

---

## Part 2: Base Case and Stopping

- **Purpose:** reduce a complex problem to a **simpler** one
- **Base case:** the simple problem that can be solved **without** another recursive call. Recursion stops there.
- The function must have a **test** for the base case (`if (num == 0)`), and each call must pass a value that moves **closer** to it (`num - 1`)

**Trap to remember:** No base case, or a value that never reaches it, means **infinite recursion**, and the program crashes (stack overflow).

---

## Part 3: Direct vs Indirect Recursion

- **Direct:** a function calls itself
- **Indirect:** A calls B, and B calls A (or A calls B, which calls ..., which calls A)

---

## Part 4: Classic Recursive Functions

| Function | Rule | Base case |
|----------|------|-----------|
| **Factorial** | `n! = n * (n-1)!` | `0! = 1` |
| **GCD** (Euclid) | `gcd(x, y) = gcd(y, x % y)` | `y` divides `x` evenly, so return `y` |
| **Fibonacci** (0, 1, 1, 2, 3, 5, 8, 13, 21 ...) | `fib(n) = fib(n-1) + fib(n-2)` | `n <= 0` gives 0, `n == 1` gives 1 |

```cpp
#include <iostream>
using namespace std;

int factorial(int);
int gcd(int, int);
int fib(int);

int main()
{
    cout << "5! = " << factorial(5) << endl;        // 120
    cout << "gcd(49, 28) = " << gcd(49, 28) << endl; // 7
    for (int i = 0; i < 10; i++)
        cout << fib(i) << " ";                      // 0 1 1 2 3 5 8 13 21 34
    cout << endl;
    return 0;
}

int factorial(int num)
{
    if (num > 0)
        return num * factorial(num - 1);
    return 1;
}

int gcd(int x, int y)
{
    if (x % y == 0)
        return y;
    return gcd(y, x % y);
}

int fib(int n)
{
    if (n <= 0)
        return 0;
    else if (n == 1)
        return 1;
    return fib(n - 1) + fib(n - 2);
}
```

(The Fibonacci slide drops the `return 1;` line for `n == 1`. It is included above.)

---

## Part 5: Recursive Linked List Operations

Recursive functions can be **private** members of a linked list class, called by a **public** function that passes in `head`.

- **Count nodes:** if the pointer is `nullptr`, return 0 (base case). Otherwise return `1 + countNodes(ptr->next)`.
- **Show in reverse:** if the pointer is `nullptr`, return. Otherwise call on the next node **first**, then print the current node on the way back.

```cpp
#include <iostream>
using namespace std;

class NumberList
{
private:
    struct ListNode
    {
        double value;
        ListNode *next;
    };
    ListNode *head;
    int countNodes(ListNode*) const;
    void showReverse(ListNode*) const;
public:
    NumberList() { head = nullptr; }
    ~NumberList();
    void appendNode(double);
    int numNodes() const { return countNodes(head); }
    void displayBackwards() const { showReverse(head); }
};

void NumberList::appendNode(double num)
{
    ListNode *newNode = new ListNode{num, nullptr};
    if (!head)
        head = newNode;
    else
    {
        ListNode *ptr = head;
        while (ptr->next)
            ptr = ptr->next;
        ptr->next = newNode;
    }
}

int NumberList::countNodes(ListNode *nodePtr) const
{
    if (nodePtr == nullptr)
        return 0;
    return 1 + countNodes(nodePtr->next);
}

void NumberList::showReverse(ListNode *nodePtr) const
{
    if (nodePtr == nullptr)
        return;
    showReverse(nodePtr->next);
    cout << nodePtr->value << endl;
}

NumberList::~NumberList()
{
    while (head)
    {
        ListNode *next = head->next;
        delete head;
        head = next;
    }
}

int main()
{
    NumberList list;
    list.appendNode(1);
    list.appendNode(2);
    list.appendNode(3);
    cout << "Nodes: " << list.numNodes() << endl;   // 3
    list.displayBackwards();                        // 3, 2, 1
    return 0;
}
```

---

## Part 6: Recursive Binary Search

Array must be in **ascending order**. **Base cases:** the value is found, or there are no elements left.
1. If the middle element is the value, done.
2. If the middle is too **large**, search the **first half**.
3. If the middle is too **small**, search the **second half**.

```cpp
#include <iostream>
using namespace std;

int binarySearch(const int[], int, int, int);

int main()
{
    int tests[] = {101, 142, 147, 189, 199, 207, 222, 234, 289, 296};
    int result = binarySearch(tests, 0, 9, 234);
    cout << "Found at index " << result << endl;    // 7
    return 0;
}

int binarySearch(const int array[], int first, int last, int value)
{
    if (first > last)
        return -1;                     // base case: not found
    int middle = (first + last) / 2;
    if (array[middle] == value)
        return middle;                 // base case: found
    if (array[middle] < value)
        return binarySearch(array, middle + 1, last, value);
    return binarySearch(array, first, middle - 1, value);
}
```

**Real life example:** Guessing a number from 1 to 100. Each "too high" or "too low" cuts the range in half.

---

## Part 7: Towers of Hanoi

**Rules:** three pegs, discs start on peg 1, move them all to peg 3. Move **one disc at a time**, **never put a disc on a smaller disc**, and every disc stays on a peg except while moving.

**Algorithm:** to move n discs from A to C using B as the temporary peg:
1. Move n minus 1 discs from A to B (using C as temporary).
2. Move the last disc from A to C.
3. Move the n minus 1 discs from B to C (using A as temporary).

```cpp
#include <iostream>
using namespace std;

void moveDiscs(int, int, int, int);

int main()
{
    moveDiscs(3, 1, 3, 2);
    return 0;
}

void moveDiscs(int num, int fromPeg, int toPeg, int tempPeg)
{
    if (num > 0)
    {
        moveDiscs(num - 1, fromPeg, tempPeg, toPeg);
        cout << "Move a disc from peg " << fromPeg << " to peg " << toPeg << endl;
        moveDiscs(num - 1, tempPeg, toPeg, fromPeg);
    }
}
```
3 discs take 7 moves (2 to the n, minus 1).

---

## Part 8: QuickSort

- A recursive algorithm that sorts an array or linked list
- Picks a **pivot** value, then moves elements so **sublist 1** has values **less** than the pivot and **sublist 2** has values **greater or equal**
- Then QuickSorts each sublist. **Base case:** a sublist of size 1.

```cpp
#include <iostream>
using namespace std;

void quickSort(int[], int, int);
int partition(int[], int, int);

int main()
{
    int arr[] = {7, 3, 9, 1, 5};
    quickSort(arr, 0, 4);
    for (int n : arr)
        cout << n << " ";       // 1 3 5 7 9
    cout << endl;
    return 0;
}

void quickSort(int set[], int start, int end)
{
    if (start < end)
    {
        int pivotPoint = partition(set, start, end);
        quickSort(set, start, pivotPoint - 1);
        quickSort(set, pivotPoint + 1, end);
    }
}

int partition(int set[], int start, int end)
{
    int mid = (start + end) / 2;
    swap(set[start], set[mid]);
    int pivotIndex = start;
    int pivotValue = set[start];
    for (int scan = start + 1; scan <= end; scan++)
    {
        if (set[scan] < pivotValue)
        {
            pivotIndex++;
            swap(set[pivotIndex], set[scan]);
        }
    }
    swap(set[start], set[pivotIndex]);
    return pivotIndex;
}
```

**Real life example:** Sorting a class by height. Pick one student, send shorter kids left and taller kids right, then repeat in each group.

---

## Part 9: Exhaustive Algorithms

- **Exhaustive algorithm:** tries **every possible combination** to find the best one
- Example: making change for an amount with the **fewest coins**. Recursion generates all the combinations.

---

## Part 10: Variadic Function Templates

- **Variadic function template:** a template for a function that takes a **variable number of arguments**
- Written as **two** templates: one for the **base case** (one argument left), and one for the **recursive case** (more than one)
- **`typename... TypeArgs`** is the **template parameter pack**. **`TypeArgs... remainingArgs`** is the **function parameter pack**.

```cpp
#include <iostream>
using namespace std;

template <typename T>
T add(T n)
{
    return n;                                   // base case
}

template <typename T, typename... TypeArgs>
T add(T firstArg, TypeArgs... remainingArgs)
{
    return firstArg + add(remainingArgs...);    // recursive case
}

int main()
{
    cout << add(1, 2, 3, 4) << endl;            // 10
    cout << add(1.5, 2.5) << endl;              // 4
    return 0;
}
```

---

## Part 11: Recursion vs Iteration

| | Recursion | Iteration (loops) |
|---|-----------|------------------|
| Plus | models some algorithms most naturally, shorter and simpler code | runs **more efficiently** |
| Minus | may run **less efficiently** (each call uses memory and time) | often **harder to code or understand** for recursive problems |

**Real life example:** Recursion is asking the person in front of you in line "what number are you?", and it passes forward until someone answers. Iteration is walking down the line and counting yourself.
