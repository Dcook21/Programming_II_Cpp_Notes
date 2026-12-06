# Chapter 19: Stacks and Queues

[Back to index](README.md)

---

## Part 1: The Stack ADT

- **Stack:** a **LIFO** data structure (**Last In, First Out**). The last item added is the first one removed.
- Examples: plates in a cafeteria, **return addresses for function calls**
- **Static stack:** fixed size, built with an **array**
- **Dynamic stack:** variable size, built with a **linked list**. It can never be full as long as memory is available.

| Operation / function | Job |
|----------------------|-----|
| **push** | add a value onto the **top** |
| **pop** | remove the value from the **top** |
| **isFull** | true if there is no more room (static stacks) |
| **isEmpty** | true if the stack has no elements |

**Example:** `push('E'); push('K'); push('G');` makes the stack (top to bottom) G, K, E. Then `pop()` removes **G**, then **K**, then **E**.

**Real life example:** A stack of plates. You put clean plates on top and take from the top. The first plate in is at the bottom and comes out last.

---

## Part 2: A Static Stack Class

```cpp
#include <iostream>
using namespace std;

class IntStack
{
private:
    int *stackArray;
    int stackSize;
    int top;
public:
    IntStack(int);
    ~IntStack() { delete [] stackArray; }
    void push(int);
    void pop(int&);
    bool isFull() const { return top == stackSize - 1; }
    bool isEmpty() const { return top == -1; }
};

IntStack::IntStack(int size)
{
    stackArray = new int[size];
    stackSize = size;
    top = -1;
}

void IntStack::push(int num)
{
    if (isFull())
        cout << "The stack is full." << endl;
    else
    {
        top++;
        stackArray[top] = num;
    }
}

void IntStack::pop(int& num)
{
    if (isEmpty())
        cout << "The stack is empty." << endl;
    else
    {
        num = stackArray[top];
        top--;
    }
}

int main()
{
    IntStack stack(3);
    stack.push(5);
    stack.push(10);
    stack.push(15);
    int value;
    while (!stack.isEmpty())
    {
        stack.pop(value);
        cout << value << endl;      // 15, 10, 5
    }
    return 0;
}
```

---

## Part 3: The STL `stack` Container

- `#include <stack>`. A **container adapter** built on a `vector`, `list`, or `deque` (deque is the default)
- Functions: **`push`**, **`pop`** (removes, returns nothing), **`top`** (look at the top element), **`empty`**, **`size`**

| Definition | Built on |
|------------|----------|
| `stack<char> cstack;` | deque (default) |
| `stack<char, vector<char>> cstack;` | vector |
| `stack<char, list<char>> cstack;` | list |

Before C++11, put a space between the closing brackets: `vector<char> >`.

```cpp
#include <iostream>
#include <stack>
#include <vector>
using namespace std;

int main()
{
    stack<char, vector<char>> cstack;
    cstack.push('E');
    cstack.push('K');
    cstack.push('G');
    while (!cstack.empty())
    {
        cout << cstack.top() << endl;   // G, K, E
        cstack.pop();
    }
    return 0;
}
```

**Trap to remember:** STL `pop()` does **not** return the value. Read it with `top()` first, then `pop()`.

---

## Part 4: The Queue ADT

- **Queue:** a **FIFO** data structure (**First In, First Out**). The first item added is the first one removed.
- Examples: people in line at a box office, print jobs sent to a printer
- **Rear:** where elements are **added**. **Front:** where elements are **removed**.
- **Enqueue:** add to the rear. **Dequeue:** remove from the front.

**Example:** `enqueue('E'); enqueue('K'); enqueue('G');` gives front E, K, G rear. `dequeue()` removes **E**, then **K**.

**Real life example:** The drive thru line. The first car in line gets its food first.

**Stack vs queue:**

| | Stack | Queue |
|---|------|-------|
| Order | **LIFO** | **FIFO** |
| Add | push (top) | enqueue (rear) |
| Remove | pop (top) | dequeue (front) |
| Real life | plates | a line |

---

## Part 5: The Dequeue Problem in an Array

- In an array queue, removing from the front means **shifting** all the other elements forward, which is slow
- **Fix 1:** let the **front index move** forward instead of shifting (works until rear hits the end of the array)
- **Fix 2:** also let the rear **wrap around** to the start, treating the array as **circular** (use `% queueSize`)

```cpp
#include <iostream>
using namespace std;

class IntQueue
{
private:
    int *queueArray;
    int queueSize;
    int front;
    int rear;
    int numItems;
public:
    IntQueue(int);
    ~IntQueue() { delete [] queueArray; }
    void enqueue(int);
    void dequeue(int&);
    bool isEmpty() const { return numItems == 0; }
    bool isFull() const { return numItems == queueSize; }
};

IntQueue::IntQueue(int s)
{
    queueArray = new int[s];
    queueSize = s;
    front = -1;
    rear = -1;
    numItems = 0;
}

void IntQueue::enqueue(int num)
{
    if (isFull())
        cout << "The queue is full." << endl;
    else
    {
        rear = (rear + 1) % queueSize;     // wrap around
        queueArray[rear] = num;
        numItems++;
    }
}

void IntQueue::dequeue(int& num)
{
    if (isEmpty())
        cout << "The queue is empty." << endl;
    else
    {
        front = (front + 1) % queueSize;   // wrap around
        num = queueArray[front];
        numItems--;
    }
}

int main()
{
    IntQueue q(3);
    q.enqueue(1);
    q.enqueue(2);
    q.enqueue(3);
    int value;
    while (!q.isEmpty())
    {
        q.dequeue(value);
        cout << value << endl;     // 1, 2, 3
    }
    return 0;
}
```

**Dynamic queues:** built with a linked list. They grow as needed and avoid shifting or wrapping.

---

## Part 6: STL `deque` and `queue`

- **`deque`** (`<deque>`): a **double ended queue**. Add or remove at both ends: `push_back`, `push_front`, `pop_back`, `pop_front`
- **`queue`** (`<queue>`): a container adapter built on a `deque` (default) or `list`. Functions: **`push`** (enqueue at rear), **`pop`** (dequeue from front), **`front`**, **`back`**, **`empty`**, **`size`**

```cpp
#include <iostream>
#include <queue>
using namespace std;

int main()
{
    queue<char> cQueue;
    cQueue.push('E');
    cQueue.push('K');
    cQueue.push('G');
    while (!cQueue.empty())
    {
        cout << cQueue.front() << endl;   // E, K, G
        cQueue.pop();
    }
    return 0;
}
```
