# 7. Recursion (Chapter 20)

[Back to index](README.md)

---

## Part 1: What Recursion Is

**What it is:** A function that solves a problem by calling **itself** on a smaller version of the problem. Every recursive function needs:
1. **Base case:** the simplest case, answered directly with no more calls. This is what stops it.
2. **Recursive step:** calls itself with an argument that moves **closer** to the base case.

Without a base case (or without moving toward it), you get **infinite recursion** and a **stack overflow** crash.

**Real life example:** Russian nesting dolls. You keep opening smaller dolls, and you can only stop because there is a smallest solid doll at the center.

---

## Part 2: The Call Stack

**What it is:** Every call pushes a new **stack frame** (its own parameters and local variables). Calls pause and wait. When the base case returns, the frames finish and pop off in **reverse order**.

**Trace: sum of [3, 5, 2]**
- Going down: sum([3,5,2]) waits on sum([5,2]), which waits on sum([2]), which waits on sum([]).
- Base case: sum([]) returns **0**.
- Coming back up: 2 + 0 = 2, then 5 + 2 = 7, then 3 + 7 = **10**.

**Real life example:** A stack of plates. You stack them going down and take them off from the top.

---

## Part 3: Common Recursion Bug

**Trap:** In this flawed Python version, `n = 5` is set **inside** the function, so every call resets n and it never reaches 0.

Correct version:
```python
def print_numbers(n):
    if n == 0:
        return
    print(n)
    print_numbers(n - 1)

print_numbers(5)
```
Also, calling `print_numbers()` with no argument is an error.

**Real life example:** Counting down stairs, but someone keeps putting you back on step 5.

---

## Part 4: Factorial and Fibonacci

```cpp
int factorial(int n)
{
    if (n == 0)
        return 1;
    return n * factorial(n - 1);
}
```
factorial(3): 3 x 2 x 1 x 1 = **6**.

**Fibonacci:** base cases F(0) = 0 and F(1) = 1, then F(n) = F(n-1) + F(n-2).
F(2) = 1, F(3) = 2, **F(4) = 3**. It needs **two** base cases because each step reaches back two values.

---

## Part 5: GCD (Euclid's Algorithm)

**Rule:** if n is 0, return m. Otherwise return gcd(n, m mod n).

**Trace gcd(252, 105):**
1. 105 is not 0. 252 mod 105 = 42. Call gcd(105, 42).
2. 105 mod 42 = 21. Call gcd(42, 21).
3. 42 mod 21 = 0. Call gcd(21, 0).
4. n is 0, return **21**.

**Check:** 21 divides both 252 and 105 evenly.

**Real life example:** Cutting a long strip into pieces the size of a shorter strip and keeping the leftover, until a size fits with nothing left.

---

## Part 6: Recursion on Linked Lists

**Count nodes:**
```cpp
int countNodes(ListNode* node)
{
    if (node == nullptr)
        return 0;
    return 1 + countNodes(node->next);
}
```

**Print in reverse:** call **first**, print **after**.
```cpp
void printReverse(ListNode* node)
{
    if (node != nullptr)
    {
        printReverse(node->next);
        cout << node->value << " ";
    }
}
```
1, 2, 3, 4 prints **4 3 2 1**, because the prints happen as the calls unwind. If the print came before the call, it would print 1 2 3 4.

**Real life example:** Picking up books as you walk, then reading them off the top of the pile.

---

## Part 7: Binary Search

**What it is:** Check the middle of a sorted array. If it is not the target, search only the left or right half. Each step **halves** the interval. Stop when found or when low > high.

---

## Part 8: Divide and Conquer (QuickSort, Towers of Hanoi)

**The pattern:**
1. **Divide** into smaller copies of the same problem
2. **Conquer** each one recursively until a trivial base case
3. **Combine** the results

**QuickSort on [25, 17, 31, 13, 2, 8, 24, 19]:**
1. Pick pivot 25. Partition: [17, 13, 2, 8, 24, 19] 25 [31]. 25 is now in its final spot.
2. Recursively sort each side the same way.
3. Base case: 0 or 1 elements is already sorted.
4. Result: [2, 8, 13, 17, 19, 24, 25, 31].

**Towers of Hanoi (5 disks):** move the top 4 to the spare rod, move the biggest to the target, move the 4 back on top. Each "move 4" is solved the same way.

**Real life example:** Cleaning a house by splitting it into rooms, then areas, then small tasks.

---

## Part 9: Recursion vs Iteration

| | Recursion | Iteration (loop) |
|--|--|--|
| Memory | One stack frame per call, O(n) | One frame, O(1) |
| Speed | Call overhead, a bit slower | Usually faster |
| Readability | Clear for naturally recursive problems (trees, QuickSort) | Clear for simple, linear tasks |
| Risk | Stack overflow if too deep | None from depth |

1,000 items processed recursively = **1,000 stack frames** at the deepest point.

**Rule:** use loops for simple or very deep tasks (especially on small devices), and recursion when depth is small (binary search is about log2(n) levels) or it makes the logic much clearer.

**Real life example:** Packing a bag inside a bag for every item (recursion) vs reusing one organizer (loop).
