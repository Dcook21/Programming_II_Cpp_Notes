# Chapter 1: Introduction to Computers and Programming

[Back to index](README.md)

---

## Part 1: Why Program?

**Definitions:**
- **Computer:** a programmable machine designed to follow instructions
- **Program:** instructions in computer memory that make it do something
- **Programmer:** the person who writes the instructions

Without programmers, there are no programs. Without programs, a computer cannot do anything.

**Real life example:** A computer is a kitchen and a program is a recipe. The kitchen does nothing until someone hands it a recipe, and the programmer is the chef who writes it.

---

## Part 2: Hardware

**The 5 main hardware categories:**
1. **CPU (Central Processing Unit):** the brain. It has two parts:
   - **Control Unit:** retrieves and decodes program instructions, coordinates all other parts
   - **Arithmetic and Logic Unit (ALU):** does fast math and true/false decisions
2. **Main Memory (RAM):** **volatile**, erased when the program ends or the power goes off
3. **Secondary Storage:** **non volatile**, keeps data when the power is off (hard drives with a moving arm, solid state drives with no moving parts, CDs/DVDs, flash drives)
4. **Input Devices:** send data in (keyboard, mouse, touchscreen, scanner, camera, microphone, disk drives)
5. **Output Devices:** send data out (screen, printer, speakers)

**Memory words:**
- **bit:** the smallest piece of memory, 0 (off/false) or 1 (on/true)
- **byte:** 8 bits in a row
- **address:** the unique number that identifies each byte (example: the number 149 stored in the byte at address 16)

**Real life example:** RAM is a whiteboard (fast, but wiped clean when you leave). Secondary storage is a notebook (slower, but it keeps what you wrote).

**Trap to remember:** RAM is volatile. Storage is non volatile.

---

## Part 3: Software

- **System software:** manages the hardware and the programs that run on it (operating systems, utility programs, software development tools)
- **Application software:** provides services to the user (word processors, games, programs for specific problems)

**Real life example:** System software is the building manager keeping the lights and water on. Application software is the businesses inside the building.

---

## Part 4: Programs and Languages

- **Algorithm:** a set of well defined steps to solve a problem. You start with this.
- **Machine language:** binary numbers like `1011010000000101`. The only thing the computer actually runs.
- **Low level language:** close to the hardware, often binary
- **High level language:** close to human language (C++, Python, Java, C#, Swift, Rust, Go, and others)

**Real life example:** An algorithm is directions written in English. Machine language is the same directions translated into a language only the computer speaks.

---

## Part 5: From Source Code to an Executable

1. Write the source code in a text editor
2. **Preprocessor** converts the `#` directives (like `#include`) into source code
3. **Compiler** converts the source code into machine instructions (object code)
4. **Linker** connects library code to those instructions and produces the **executable file**

Steps 2 to 4 usually happen with one button. An error at any step stops the steps after it.

**IDE (Integrated Development Environment):** one app with all the tools to write, compile, and debug (Visual C++, Visual Studio, and others).

**Real life example:** Writing a book (source code), having an editor fix the format (preprocessor), translating it (compiler), and binding it into a finished book (linker).

---

## Part 6: What a Program Is Made Of

| Element | Definition | Example |
|---------|-----------|---------|
| **Key words** (reserved words) | Special meaning in C++, cannot be used for anything else | `using`, `namespace`, `int`, `double`, `return` |
| **Programmer defined identifiers** | Names you make up for variables and functions | `hours`, `rate`, `pay` |
| **Operators** | Perform operations on data | `+ - * /` arithmetic, `=` assignment, `<< >>` |
| **Punctuation** | Ends a statement or separates items | `;` and `,` |
| **Syntax** | The grammar rules of the language | where each of the above is allowed |

**Real life example:** Key words are words a teacher reserved for herself in class. You cannot name your dog "Teacher."

---

## Part 7: Variables

- **Variable:** a named storage location in memory that holds a piece of data
- **Variable definition (declaration):** tells the type and name, like `double hours, rate, pay;`
- `double` means the variable holds a double precision floating point number (a decimal)

**Real life example:** A labeled jar. The label is the name, the type of jar says what can go in it.

---

## Part 8: Input, Processing, Output

Every program usually:
1. **Gets input** (keyboard or file)
2. **Processes** it
3. **Shows output** (screen or file)

**Real life example:** A blender. Fruit goes in (input), it blends (processing), and a smoothie comes out (output).

---

## Part 9: The Programming Process

Define what the program should do, visualize it, design it with tools like hierarchy charts and pseudocode, check the logic, write the code, compile, fix errors, run it with test data, fix logic errors, and validate the results.

---

## Part 10: Procedural vs Object Oriented

- **Procedural programming:** the focus is on the **process**. Functions are written to work on data.
- **Object oriented programming:** the focus is on **objects**, which hold data and the functions that work on it. You send messages to objects to make them do things.

**Real life example:** Procedural is a to do list of steps. Object oriented is a team of people, each in charge of their own stuff.
