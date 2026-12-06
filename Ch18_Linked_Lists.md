# Chapter 18: Linked Lists

[Back to index](README.md)

---

## Part 1: What a Linked List Is

- **Linked list:** a chain of data structures called **nodes**, where each node holds a **reference** (an address) to the next node
- Nodes can be **added or removed while the program runs**

**Linked list vs array/vector:**
- A linked list **grows and shrinks** as needed (an array has a fixed size)
- **Inserting between nodes is easy**: just change two pointers, with no shifting

**Real life example:** A scavenger hunt. Each clue (node) has a prize (data) and tells you where the next clue is (pointer). The last clue says "the end."

---

## Part 2: Node Organization

- A **node** contains: **data** (one or more fields) and a **pointer** to another node
- **List head:** a pointer to the **first** node
- The **last node points to `nullptr`**
- **Empty list:** 0 nodes, so the head is `nullptr`

```cpp
#include <iostream>
using namespace std;

struct ListNode
{
    double value;
    ListNode *next;
};

int main()
{
    ListNode *head = nullptr;   // empty list
    if (head == nullptr)
        cout << "The list is empty." << endl;
    return 0;
}
```

Declaring the struct allocates no memory. Nodes are created with `new`.

**Trap to remember:** Always check for `nullptr` before using a pointer: `if (nodePtr != nullptr)`.

---

## Part 3: Operations

The basic operations: **append**, **insert**, **traverse**, **delete a node**, **destroy the list**.

**Creating a new node:**
```cpp
#include <iostream>
using namespace std;

struct ListNode
{
    double value;
    ListNode *next;
};

int main()
{
    double num = 12.5;
    ListNode *newNode = new ListNode;
    newNode->value = num;
    newNode->next = nullptr;
    cout << newNode->value << endl;
    delete newNode;
    return 0;
}
```

**Append (add to the end):**
1. Create the new node.
2. If the list is empty, set `head` to the new node.
3. Otherwise, traverse to the last node and set its `next` to the new node.

**Insert (keep the list in order):** uses two pointers. `nodePtr` finds the first node with a **bigger** value, and `previousNode` **trails one behind**. The new node goes between them.

**Traverse (visit each node):**
1. Set a pointer to `head`.
2. While the pointer is not `nullptr`: process its data, then move to `pointer->next`.

**Delete a node:** two pointers again. Find the node, point the previous node's `next` **around** it, then `delete` it.

**Destroy the list:** traverse, unlink and `delete` every node, then set `head` to `nullptr`. This goes in the **destructor**.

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
public:
    NumberList() { head = nullptr; }
    ~NumberList();
    void appendNode(double);
    void insertNode(double);
    void deleteNode(double);
    void displayList() const;
};

void NumberList::appendNode(double num)
{
    ListNode *newNode = new ListNode;
    newNode->value = num;
    newNode->next = nullptr;

    if (!head)
        head = newNode;
    else
    {
        ListNode *nodePtr = head;
        while (nodePtr->next)
            nodePtr = nodePtr->next;
        nodePtr->next = newNode;
    }
}

void NumberList::insertNode(double num)
{
    ListNode *newNode = new ListNode;
    newNode->value = num;

    ListNode *nodePtr = head;
    ListNode *previousNode = nullptr;
    while (nodePtr != nullptr && nodePtr->value < num)
    {
        previousNode = nodePtr;
        nodePtr = nodePtr->next;
    }

    if (previousNode == nullptr)       // goes first
    {
        newNode->next = head;
        head = newNode;
    }
    else
    {
        previousNode->next = newNode;
        newNode->next = nodePtr;
    }
}

void NumberList::deleteNode(double num)
{
    if (!head)
        return;

    ListNode *nodePtr;
    if (head->value == num)
    {
        nodePtr = head->next;
        delete head;
        head = nodePtr;
        return;
    }

    nodePtr = head;
    ListNode *previousNode = nullptr;
    while (nodePtr != nullptr && nodePtr->value != num)
    {
        previousNode = nodePtr;
        nodePtr = nodePtr->next;
    }
    if (nodePtr)
    {
        previousNode->next = nodePtr->next;   // link around it
        delete nodePtr;
    }
}

void NumberList::displayList() const
{
    ListNode *nodePtr = head;
    while (nodePtr)
    {
        cout << nodePtr->value << endl;
        nodePtr = nodePtr->next;
    }
}

NumberList::~NumberList()
{
    ListNode *nodePtr = head;
    while (nodePtr != nullptr)
    {
        ListNode *nextNode = nodePtr->next;
        delete nodePtr;
        nodePtr = nextNode;
    }
    head = nullptr;
}

int main()
{
    NumberList list;
    list.appendNode(5);
    list.appendNode(19);
    list.insertNode(13);     // 5, 13, 19
    list.deleteNode(13);     // 5, 19
    list.displayList();
    return 0;
}
```

**Real life example of delete:** Removing a person from a line where everyone holds the next person's hand. The person before them grabs the hand of the person after them, then the removed person walks away.

---

## Part 4: Linked List Template

A plain list must state its data type. Using a **template** (Ch16), the type is chosen when the list is defined: `LinkedList<int>`, `LinkedList<string>`.

---

## Part 5: Variations

- **Singly linked list:** each node points to the **next** node only (what we built above)
- **Doubly linked list:** each node has **two** pointers, to the **next** and the **previous** node. You can move both ways.
- **Circular linked list:** the last node points **back to the first** node instead of `nullptr`

**Real life example:** Singly is a one way street. Doubly is a two way street. Circular is a roundabout.

---

## Part 6: STL `list` and `forward_list`

| Container | Header | What it is |
|-----------|--------|-----------|
| **`list`** | `<list>` | a **doubly** linked list |
| **`forward_list`** | `<forward_list>` | a **singly** linked list: only moves forward, uses slightly less memory and is slightly faster to insert into, has most but not all of `list`'s functions |

`list` member functions: `front`, `back`, `end`, `insert`, `merge`, `push_back`, `push_front`, `erase`, `pop_back`, `pop_front`, `unique`

```cpp
#include <iostream>
#include <list>
using namespace std;

int main()
{
    list<int> nums;
    nums.push_back(10);
    nums.push_back(20);
    nums.push_front(5);       // 5 10 20
    nums.pop_back();          // 5 10
    for (int n : nums)
        cout << n << endl;
    return 0;
}
```
