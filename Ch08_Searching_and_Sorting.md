# Chapter 8: Searching and Sorting Arrays

[Back to index](README.md)

---

## Part 1: Searching

**Search:** locating an item in a list. Two algorithms: **linear search** and **binary search**.

---

## Part 2: Linear Search (Sequential Search)

**Definition:** starts at the first element and checks each one **in order** until it finds the value or reaches the end.

Array `17, 23, 5, 11, 2, 29, 3`:
- Searching for 11 checks 17, 23, 5, 11 (found)
- Searching for 7 checks all 7 elements (not found)

```cpp
#include <iostream>
using namespace std;

int linearSearch(const int[], int, int);

int main()
{
    const int SIZE = 7;
    int numlist[SIZE] = {17, 23, 5, 11, 2, 29, 3};
    int position = linearSearch(numlist, SIZE, 11);
    if (position == -1)
        cout << "Not found" << endl;
    else
        cout << "Found at subscript " << position << endl;   // 3
    return 0;
}

int linearSearch(const int arr[], int size, int value)
{
    int index = 0;
    int position = -1;
    bool found = false;
    while (index < size && !found)
    {
        if (arr[index] == value)
        {
            found = true;
            position = index;
        }
        index++;
    }
    return position;
}
```

**Pros:** easy, and the array can be in **any order**.
**Cons:** slow. For N elements it checks **N/2 on average** if found, and **all N** if not found.

**Real life example:** Looking for your keys by checking every pocket one by one.

---

## Part 3: Binary Search

**Definition:** works only on a **sorted** array. Check the middle element:
1. If it matches, you are done
2. If the target is smaller, search only the left half (`last = middle - 1`)
3. If larger, search only the right half (`first = middle + 1`)
4. Repeat until found or `first > last`

Array `2, 3, 5, 11, 17, 23, 29`:
- Searching for 11 checks just 11 (the middle)
- Searching for 7 checks 11, 3, 5, then stops (not found)

```cpp
#include <iostream>
using namespace std;

int binarySearch(const int[], int, int);

int main()
{
    const int SIZE = 7;
    int numlist[SIZE] = {2, 3, 5, 11, 17, 23, 29};
    cout << binarySearch(numlist, SIZE, 23) << endl;   // 5
    return 0;
}

int binarySearch(const int array[], int size, int value)
{
    int first = 0, last = size - 1, middle, position = -1;
    bool found = false;
    while (!found && first <= last)
    {
        middle = (first + last) / 2;
        if (array[middle] == value)
        {
            found = true;
            position = middle;
        }
        else if (array[middle] > value)
            last = middle - 1;
        else
            first = middle + 1;
    }
    return position;
}
```

**Pros:** much faster, at most **log₂N** comparisons (about 20 for a million items).
**Cons:** the array **must be sorted**.

**Real life example:** Finding a word in a dictionary. Open to the middle, then go left or right.

---

## Part 4: Sorting

**Sort:** arranging values in order (alphabetical, ascending, or descending). Two algorithms: **bubble sort** and **selection sort**.

---

## Part 5: Bubble Sort

**Definition:**
1. Compare the first two elements and swap them if out of order
2. Move down one, compare the 2nd and 3rd, swap if needed, and so on to the end
3. Make more passes until a pass makes **no swaps**

Example `17, 23, 5, 11`:
- Pass 1: becomes `17, 5, 11, 23`
- Pass 2: becomes `5, 11, 17, 23`
- Pass 3: no swaps, so it is sorted

```cpp
#include <iostream>
using namespace std;

void bubbleSort(int[], int);

int main()
{
    int nums[4] = {17, 23, 5, 11};
    bubbleSort(nums, 4);
    for (int n : nums)
        cout << n << " ";
    cout << endl;
    return 0;
}

void bubbleSort(int array[], int size)
{
    bool swapped;
    do
    {
        swapped = false;
        for (int count = 0; count < size - 1; count++)
        {
            if (array[count] > array[count + 1])
            {
                int temp = array[count];
                array[count] = array[count + 1];
                array[count + 1] = temp;
                swapped = true;
            }
        }
    } while (swapped);
}
```

**Pros:** easy to understand. **Cons:** slow for large arrays.

**Real life example:** Bubbles rising. The biggest values float to the end one pass at a time.

---

## Part 6: Selection Sort

**Definition (ascending):**
1. Find the **smallest** element and swap it into position 0
2. Find the next smallest and swap it into position 1
3. Continue until done

Example `11, 2, 29, 3`, then `2, 11, 29, 3`, then `2, 3, 29, 11`, then `2, 3, 11, 29`

```cpp
#include <iostream>
using namespace std;

void selectionSort(int[], int);

int main()
{
    int nums[4] = {11, 2, 29, 3};
    selectionSort(nums, 4);
    for (int n : nums)
        cout << n << " ";
    cout << endl;
    return 0;
}

void selectionSort(int array[], int size)
{
    for (int start = 0; start < size - 1; start++)
    {
        int minIndex = start;
        for (int index = start + 1; index < size; index++)
            if (array[index] < array[minIndex])
                minIndex = index;
        int temp = array[start];
        array[start] = array[minIndex];
        array[minIndex] = temp;
    }
}
```

**Pros:** more efficient than bubble sort because it makes **fewer swaps**. **Cons:** a little harder to understand.

**Real life example:** Lining up a team by height. Find the shortest person and put them first, then the next shortest, and so on.

---

## Part 7: Searching and Sorting Vectors

The same algorithms work on vectors with small changes:
- Use `vector<type>&` in the prototype and header
- No size parameter needed, because the function can call `.size()`
