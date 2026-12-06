# 6. Linked Lists (Chapter 18)

[Back to index](README.md)

---

## Part 1: Nodes, Head, and nullptr

**What it is:** A linked list is a chain of **nodes**. Each node holds data plus a `next` pointer to the following node.
- `head` points to the first node. `head == nullptr` means the list is **empty** (0 nodes).
- The last node's `next` is `nullptr`, which marks the end.
- A list with 4 nodes stores 4 `next` pointers (the last one is nullptr).

```cpp
struct ListNode
{
    double value;
    ListNode* next;
};
ListNode* head = nullptr;
```

**Real life example:** A scavenger hunt. Each clue has info plus directions to the next clue, you start at the first clue (head), and the last clue says you are done (nullptr).

---

## Part 2: Linked List vs Array

| | Array | Linked list |
|--|--|--|
| Memory | One contiguous block | Nodes scattered, made with `new` |
| Size | Fixed, or costly resize | Grows one node at a time |
| Insert in middle | Shift everything (O(n)) | Change a couple of pointers |
| Get item 50 | Instant (O(1)) | Follow 49 pointers (O(n)) |
| Extra memory | None | One pointer per node |

**Real life example:** An array is numbered theater seats. A linked list is people spread around a room, each holding a note saying who is next.

---

## Part 3: Traversal (Displaying the List)

```cpp
ListNode* current = head;
while (current != nullptr)
{
    cout << current->value << " ";
    current = current->next;
}
cout << endl;
```
Visits every node once, head to tail, then stops when current becomes nullptr. Works on an empty list too.

**Traps to remember:**
- Use a separate `current` pointer. **Never move `head`** or you lose the list.
- **Never set `head = nullptr`** after displaying. The list is lost and leaks.
- The advance step must be **inside** the loop, or it prints forever.

**Real life example:** Reading a sign in sheet with your finger. The sheet does not change.

---

## Part 4: Sorted Insertion with Two Pointers

**What it is:** Since nodes only point forward, you track two pointers: `nodePtr` (checks values) and `previousNode` (one step behind).

**Steps to insert 10 into 4, 7, 15:**
1. Move both pointers while `nodePtr->value < 10`. They stop with previousNode on **7**, nodePtr on **15**.
2. `newNode = new ListNode; newNode->value = 10;`
3. `newNode->next = nodePtr;` (10 points to 15) **first**
4. `previousNode->next = newNode;` (7 points to 10)
5. If previousNode is still nullptr, the new node becomes the new head.

Result: 4, 7, 10, 15.

**Real life example:** Cutting into a line sorted by height. Grab the taller person's hand first, then the shorter person takes yours, so the chain never breaks.

**Appending to the tail:** allocate the node, make the old tail's `next` point to it, and it becomes the new tail.

---

## Part 5: Deleting a Node

**Steps to delete 3 from 1, 2, 3, 4, 5:**
1. Find it with two pointers: previousNode on 2, nodePtr on 3.
2. Relink first: `previousNode->next = nodePtr->next;` (2 now points to 4)
3. Then free it: `delete nodePtr;`

Result: 1, 2, 4, 5. Head unchanged.

**Deleting the head is a special case:**
```cpp
ListNode* temp = head;
head = head->next;
delete temp;
```

**Traps to remember:**
- Bypassing a node without `delete` = **memory leak**.
- Deleting before relinking loses the rest of the list.
- Check `head != nullptr` before touching it.
- Pass head **by reference** (`ListNode*& head`) if the function can change it.

**Real life example:** Removing someone from a conga line. Person 2 grabs person 4 first, then person 3 leaves.

---

## Part 6: The Destructor

**What it is:** When the list object dies, only the `head` pointer is destroyed automatically. The nodes on the heap would leak, so the destructor frees every node.

```cpp
LinkedList::~LinkedList()
{
    ListNode* nodePtr = head;
    while (nodePtr != nullptr)
    {
        ListNode* nextNode = nodePtr->next;
        delete nodePtr;
        nodePtr = nextNode;
    }
}
```

**Trap to remember:** **Save the next pointer before deleting.** `delete current; current = current->next;` reads freed memory and crashes.

**Real life example:** Crossing stepping stones while removing them. Step onto the next stone before pulling up the one you are on.

---

## Part 7: Doubly and Circular Lists, and the STL

| Type | Structure | Good for |
|------|-----------|----------|
| Singly linked | `next` only | Lightweight, forward only |
| Doubly linked | `prev` and `next` | Moving both ways (undo/redo) |
| Circular | Tail points back to head | Looping forever (round robin scheduling) |

C++ library versions:
- `std::list` = **doubly** linked
- `std::forward_list` = **singly** linked (less memory)

**Undo/redo recommendation:** doubly linked list, because undo is `current = current->prev` and redo is `current = current->next`, both instant.

**Real life example:** Two way street (doubly), traffic circle (circular), one way street (singly).
