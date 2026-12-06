# Chapter 12: Advanced File Operations

[Back to index](README.md)

---

## Part 1: Files and File Streams

- **File:** a set of data stored on a computer, usually on a disk. Used by word processors, databases, spreadsheets, and compilers.
- Needs `#include <fstream>`
  - **`ifstream`:** input only
  - **`ofstream`:** output only
  - **`fstream`:** input, output, or both. You **must give a mode** when opening.
- `>>` and `<<` read and write. `eof()` tests for the end of an input file.

**Real life example:** `ifstream` is a reading lamp, `ofstream` is a pen, and `fstream` is a pen with a light on it.

---

## Part 2: File Access Flags (Modes)

| Flag | Meaning |
|------|---------|
| `ios::in` | open for input |
| `ios::out` | open for output (erases existing contents by default) |
| `ios::app` | append: all output goes to the end of the file |
| `ios::ate` | start at the end of the file, but you can move around |
| `ios::trunc` | erase existing contents |
| `ios::binary` | binary mode (not text) |

Combine flags with `|`: `dataFile.open("class.txt", ios::in | ios::out);`

**Default modes:**
- **`ifstream`:** input only, cannot write, and **fails if the file does not exist**
- **`ofstream`:** output only, cannot read, **creates** the file if missing, and **erases** it if it exists

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    fstream outFile("output.txt", ios::out);
    for (int i = 1; i <= 5; i++)
        outFile << i << " ";
    outFile.close();

    fstream inFile("output.txt", ios::in);
    int num;
    while (inFile >> num)
        cout << num << endl;
    inFile.close();
    return 0;
}
```

---

## Part 3: Opening and Checking Files

- Open in the definition: `ifstream gradeList("grades.txt");`
- If opening fails, the stream object is **false**: `if (!gradeList)` or `if (gradeList.fail())`
- **Formatting** works the same as with `cout`: `setw`, `setprecision`, `fixed`, `showpoint` (needs `<iomanip>`). One slide says "showprecision," which is a typo for `setprecision`.

---

## Part 4: Passing File Streams to Functions

**Always pass file stream objects by reference.** A stream cannot be copied.

```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

bool openFileIn(fstream&, string);
void showContents(fstream&);

int main()
{
    fstream dataFile;
    if (openFileIn(dataFile, "output.txt"))
    {
        showContents(dataFile);
        dataFile.close();
    }
    else
        cout << "File open error!" << endl;
    return 0;
}

bool openFileIn(fstream& file, string name)
{
    file.open(name, ios::in);
    return !file.fail();
}

void showContents(fstream& file)
{
    string line;
    while (getline(file, line))
        cout << line << endl;
}
```

---

## Part 5: Error Testing with Stream Bits

| Bit | Set when |
|-----|----------|
| `ios::eofbit` | end of file reached |
| `ios::failbit` | an operation failed |
| `ios::hardfail` | an unrecoverable error occurred |
| `ios::badbit` | an invalid operation was attempted |
| `ios::goodbit` | no other bits are set |

| Function | Returns |
|----------|---------|
| `eof()` | true if eofbit is set |
| `fail()` | true if failbit or hardfail is set |
| `bad()` | true if badbit is set |
| `good()` | true if goodbit is set (no errors) |
| `clear()` | clears all flags, or one specific flag |

**Real life example:** Dashboard warning lights on a car, each meaning something different.

---

## Part 6: `getline`, `get`, and `put`

- **`getline(file, str, delimiter)`:** reads a whole line including spaces. The delimiter defaults to `'\n'`: `getline(myFile, address, '\t');`
- **`file.get(ch)`:** reads **one character**, including whitespace
- **`file.put(ch)`:** writes one character

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    ofstream outFile("letters.txt");
    outFile.put('A');
    outFile.put('B');
    outFile.close();

    ifstream inFile("letters.txt");
    char ch;
    while (inFile.get(ch))
        cout << ch << endl;
    inFile.close();
    return 0;
}
```

---

## Part 7: Multiple Files

You can have several files open at once, each with its own stream object. Example: read from one file and write a copy to another.

---

## Part 8: Binary Files

- **Binary file:** stores unformatted data (raw bytes in memory form), not readable text
- Open with `ios::binary`: `inFile.open("nums.dat", ios::in | ios::binary);`
- Use **`read`** and **`write`** instead of `>>` and `<<`. They take a `char*` address and a number of bytes.
- For non char data, cast the address with **`reinterpret_cast<char *>(&num)`**

```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    int numbers[5] = {1, 2, 3, 4, 5};
    fstream file("nums.dat", ios::out | ios::binary);
    file.write(reinterpret_cast<char *>(numbers), sizeof(numbers));
    file.close();

    int input[5];
    file.open("nums.dat", ios::in | ios::binary);
    file.read(reinterpret_cast<char *>(input), sizeof(input));
    file.close();
    for (int n : input)
        cout << n << " ";
    cout << endl;
    return 0;
}
```

(The slides leave out the parentheses in `reinterpret_cast<char *>&num`. It must be `reinterpret_cast<char *>(&num)`.)

**Real life example:** A text file is a printed letter anyone can read. A binary file is a photo of the computer's memory.

---

## Part 9: Records with Structures

Write and read whole structs as **records** with `ios::binary`, `write`, and `read`.

```cpp
#include <iostream>
#include <fstream>
using namespace std;

struct TestScore
{
    int studentId;
    double score;
    char grade;
};

int main()
{
    TestScore oneTest = {1001, 93.5, 'A'};
    fstream gradeFile("grades.dat", ios::out | ios::binary);
    gradeFile.write(reinterpret_cast<char *>(&oneTest), sizeof(oneTest));
    gradeFile.close();

    TestScore loaded;
    gradeFile.open("grades.dat", ios::in | ios::binary);
    gradeFile.read(reinterpret_cast<char *>(&loaded), sizeof(loaded));
    gradeFile.close();
    cout << loaded.studentId << " " << loaded.score << " " << loaded.grade << endl;
    return 0;
}
```

**Trap to remember:** Use plain `char` arrays in record structs, not `string`. A `string` holds a pointer, so writing it to a file saves an address, not the text.

---

## Part 10: Random Access Files

- **Sequential access:** start at the beginning and go in order. To reach record 100, you pass through 99 records first.
- **Random access:** jump straight to any position

| Function | Use |
|----------|-----|
| `seekg(offset, mode)` | move the **read** position ("seek get") |
| `seekp(offset, mode)` | move the **write** position ("seek put") |
| `tellg()` | current read position in bytes |
| `tellp()` | current write position in bytes |

Mode flags: `ios::beg` (from the beginning), `ios::cur` (from the current position), `ios::end` (from the end).
- `inData.seekg(25L, ios::beg);` goes to the **26th byte**
- `outData.seekp(-10L, ios::cur);` goes 10 bytes back

**Trap to remember:** If `eof` is set, call **`clear()`** before `seekg`/`seekp`, or the seek is ignored:
```cpp
#include <iostream>
#include <fstream>
using namespace std;

int main()
{
    fstream gradeFile("output.txt", ios::in);
    char ch;
    while (gradeFile.get(ch))      // read to the end, eof is now set
        ;
    gradeFile.clear();             // clear eof first
    gradeFile.seekg(0L, ios::beg); // back to the beginning
    gradeFile.get(ch);
    cout << "First character: " << ch << endl;
    gradeFile.close();
    return 0;
}
```

Jump to record n: `file.seekg(n * sizeof(record), ios::beg);`

**Real life example:** Sequential is a cassette tape (fast forward through everything). Random access is a playlist where you tap any song.

---

## Part 11: Opening a File for Input and Output

Use `fstream` with `ios::in | ios::out` (and `ios::binary` if needed) to **update** a file: read a record, change it, then write it back in the same spot.

---

## Part 12: The File System Library (C++17)

`#include <filesystem>`, with everything inside `filesystem::`.

**Words:**
- **Directory:** the same thing as a folder
- **Path:** a string that gives the location of a file or directory
  - Windows: `C:\Users\Blake\temp\final_exam.txt`
  - Unix/Linux/macOS: `/home/blake/temp/final_exam.txt`
- **Absolute path:** the full location starting at the **root directory**
- **Current working directory:** where the program runs and creates files by default
- **Relative path:** a location relative to the current working directory: `stacey/images/sheepdog.jpg`
- **Raw string** `R"(...)"`: backslashes are not escape characters: `R"(C:\Notes\meeting.txt)"`

| Function | Job |
|----------|-----|
| `filesystem::path p {"..."};` | a path object. `p.string()` gives it as text |
| `filesystem::exists(p)` | true if it exists |
| `filesystem::copy_file(from, to)` | copy (from must exist, to must **not** exist, or an exception happens) |
| `filesystem::remove(p)` | delete a file or **empty** directory, returns true or false |
| `filesystem::remove_all(p)` | delete a directory **and everything in it**, returns the count deleted |
| `filesystem::rename(src, dest)` | rename or **move** a file or directory |
| `filesystem::current_path()` | get the working directory (or set it with an argument) |
| `filesystem::create_directory(p)` | make a folder, returns true or false |
| `filesystem::directory_iterator(p)` | loop over a folder's items (`recursive_directory_iterator` includes subfolders) |

**`directory_entry` functions:** `path()`, `exists()`, `is_regular_file()`, `is_directory()`, `is_symlink()`, `is_other()`, `file_size()`

**`path` functions:** `root_name()`, `root_directory()`, `root_path()`, `relative_path()`, `parent_path()`, `filename()`, `stem()` (filename without extension), `extension()`

```cpp
#include <iostream>
#include <filesystem>
using namespace std;

int main()
{
    filesystem::path cwd = filesystem::current_path();
    cout << "Working in: " << cwd.string() << endl;
    for (const auto &entry : filesystem::directory_iterator(cwd))
        cout << entry.path().filename().string() << endl;
    return 0;
}
```

**Function call chaining:** calling one function on the result of another in one line: `filesystem::current_path().filename().string()`

**Real life example:** The file system functions are what Finder or File Explorer does: copy, delete, rename, make folders, and list what is inside.
