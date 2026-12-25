# Phase 7 — Subject 1: Python Programming

**Course Code:** PS01CMCA51  
**University:** Sardar Patel University  
**Examination:** 70 Marks · 3 Hours  
**Target:** 60+/70  
**Syllabus Coverage:** All Four Official Units Included

These notes follow the official PS01CMCA51 syllabus, with additional exam explanations, worked examples, programming practice and PYQ-based emphasis.

The syllabus gives **25% weightage to each unit**.

**Reference File:** PS01CMCA51 Python Programming Syllabus.pdf

## How to Use the Priority Labels

- **HIGH-YIELD:** Important topics to prepare thoroughly.
- **FREQUENTLY EXAMINED:** Repeated in the available PYQs.
- **CORE CONCEPT:** Foundational knowledge needed for other topics.
- **MODERATE PRIORITY:** Useful for scoring and broader coverage.
- **LIMITED HISTORICAL EVIDENCE:** Included in the syllabus but less represented in the available papers.

## Exam Pattern

Prepare for:

- **8 compulsory MCQs**
- **7 of 9 short questions (14 marks)**
- **Four 12-mark unit-wise descriptive sections**

A descriptive question may contain two 6-mark subquestions with an OR choice.

**Important:** The actual paper instructions take precedence.

## Official syllabus map

| Unit | Official title                                         | Weightage |
| ---- | ------------------------------------------------------ | --------- |
| 1    | Introduction to Python                                 | 25%       |
| 2    | Aggregate Data Types                                   | 25%       |
| 3    | Composite Data Types, Functions and Exception Handling | 25%       |
| 4    | Additional Features of Python                          | 25%       |

The notes below cover the official topic list, including topics that have limited historical PYQ evidence.

# Part 1 of 2 — Units 1 and 2

# UNIT 1 — INTRODUCTION TO PYTHON

> **HIGH-YIELD**

> **FREQUENTLY EXAMINED**

> **CORE CONCEPT**

### Official syllabus coverage

1. Brief history and key characteristics.
2. Advantages and Python application areas.
3. Syntax overview, comments and naming conventions.
4. Primitive data types and data type constructors.
5. Operators.
6. Console input and output.
7. Control structures.

## 1.1 Introduction and history

**Definition**

Python is a high-level, general-purpose, interpreted programming language known for readable syntax, dynamic typing and a large standard library. It supports multiple programming styles, including procedural, object-oriented and functional programming.

**Brief history**

- Python was created by Guido van Rossum.
- Its development began in the late 1980s at CWI in the Netherlands.
- The first public release was in 1991.
- Python 1.0 appeared in 1994.
- Python 2.0 was released in 2000.
- Python 3.0 was released in 2008.
- The name Python was inspired by the comedy series Monty Python's Flying Circus, not by the snake.

The Python Software Foundation (PSF) supports and promotes Python's development.

> **CORE CONCEPT**

### High-level vs low-level language

| High-level language       | Low-level language         |
| ------------------------- | -------------------------- |
| Easier for humans to read | Closer to hardware         |
| More abstraction          | Less abstraction           |
| Generally more portable   | Often hardware-dependent   |
| Example: Python           | Example: Assembly language |

## 1.2 Key characteristics of Python

> **FREQUENTLY EXAMINED**

1. **Simple:** Its syntax is relatively easy to read and write.
2. **High-level:** Programmers do not normally manage low-level hardware details.
3. **Interpreted execution model:** Python programs are executed by a Python runtime.
4. **Dynamically typed:** Variable types are determined at runtime.
5. **Object-oriented:** Supports classes, objects, inheritance and other OOP concepts.
6. **Procedural:** Supports functions and step-by-step instructions.
7. **Portable:** The same source program can generally run on different operating systems when compatible dependencies are available.
8. **Open source:** Its implementation and development are openly available under Python's licensing.
9. **Extensible:** Python can work with code written in other languages.
10. **Large standard library:** Includes modules for mathematics, files, dates, operating-system operations and more.
11. **Automatic memory management:** Python manages object memory automatically.
12. **Interactive:** Statements can be executed in an interactive interpreter.

### Advantages of Python

| Advantage         | Explanation                                               |
| ----------------- | --------------------------------------------------------- |
| Easy to learn     | Readable and relatively concise syntax                    |
| Less code         | Many tasks need fewer lines than in lower-level languages |
| Portable          | Works across Windows, Linux and macOS                     |
| Large libraries   | Existing modules reduce development time                  |
| Rapid development | Useful for prototypes and applications                    |
| Community support | Large user and developer community                        |
| Integration       | Can interface with other languages and systems            |
| Versatile         | Used in web development, automation, data science and AI  |

### Disadvantages / limitations

13. Python can be slower than compiled languages for some CPU-intensive workloads.
14. It may consume more memory than lower-level alternatives.
15. Dynamic typing can allow certain errors to appear only at runtime.
16. It is not generally the first choice for low-level embedded or operating-system kernel development.
17. The Global Interpreter Lock in conventional CPython builds can restrict parallel execution of Python bytecode across threads, although multiprocessing and other implementations offer alternatives.

### Applications of Python

| Area                    | Application                                    |
| ----------------------- | ---------------------------------------------- |
| Web development         | Backend services and APIs                      |
| Data science            | Data cleaning, analysis and visualization      |
| AI and machine learning | Prediction, classification and language models |
| Automation              | Renaming files, repetitive office tasks        |
| Scientific computing    | Numerical calculations and simulations         |
| GUI applications        | Desktop applications using Tkinter             |
| Database applications   | Connecting to SQLite/MySQL                     |
| Networking              | Network scripts and automation                 |
| Education               | Teaching programming fundamentals              |

**Example:**

A Python program can read student marks from a file, calculate averages and store the results in a database.

### Model long-answer question

**Q. Explain the characteristics, advantages and applications of Python.**

**Answer structure for 6 marks:**

- Start with the definition.
- Explain at least six characteristics.
- Write five advantages.
- Mention at least five application areas with examples.
- End by stating that Python is suitable for rapid application development because of its readable syntax and extensive libraries

## 1.3 Syntax Overview ### Basic Program Structure

`python # First Python program ` `python name = "Vishal" age = 20 ` `python print("Name:", name) print("Age:", age) ` **Output:** `text Name: Vishal Age: 20 ` ### Important Syntax Rules 1. Python is case-sensitive. 2. Statements normally end at a newline. 3. Indentation defines code blocks. 4. A colon (`:`) introduces an indented block after statements such as `if`, `for`, `while`, `def` and `class`. 5. Strings can use single quotes, double quotes or triple quotes. 6. Parentheses are used for function calls and grouping expressions. 7. Variables do not require an explicit type declaration. ### Indentation **Correct:** `python age = 20  if age >= 18:  print("Adult")  print("Eligible") ` **Incorrect:** `python if age >= 18: print("Adult") ` The second program raises an `IndentationError` because the body of the `if` statement is not indented. ### Comments A comment explains code and is ignored as executable Python code. **Single-line comment:** `python # This is a comment print("Hello") ` **Multi-line explanatory text:** Python has no separate block-comment syntax. Triple-quoted strings are commonly used for documentation strings (docstrings), or as unassigned strings in some contexts. `python """ This is a documentation string. It describes the purpose of a module, class or function. """ ` **A function docstring example:** `python def add(a, b):  """Return the sum of two numbers."""  return a + b ` ### Identifiers and Naming Conventions An identifier is a name given to a variable, function, class or other program element. **Rules:** - Must begin with a letter or underscore. - Cannot begin with a digit. - Can contain letters, digits and underscores. - Cannot contain spaces. - Cannot be a reserved keyword. - Identifiers are case-sensitive. | Valid | Invalid | Reason | |---|---|---| | `student_name` | `student name` | Space | | `_total` | `2total` | Starts with digit | | `marks1` | `class` | Reserved keyword | | `total_marks` | `total-marks` | Hyphen not permitted | **Common Naming Conventions:** - Variables and functions: `snake_case` - Classes: `PascalCase` - Constants: `UPPER_CASE` - Internal-use names: `_name` **Example:** `python student_name = "Amit" MAX_MARKS = 70 ` `python def calculate_total():  pass ` `python class StudentRecord:  pass ` ### Keywords Keywords are reserved words with predefined meaning in Python. They cannot be used as ordinary identifiers. **Examples:** `python if, else, elif, for, while, break, continue, pass, def, return, class, try, except, finally, import, from, True, False, None, and, or, not, in, is ` **To see the keywords in your Python version:** `python import keyword  print(keyword.kwlist) ` --- ## 1.4 Primitive Data Types > **HIGH-YIELD** > **CORE CONCEPT** A data type specifies what kind of value a variable holds and what operations can be performed on it. ### Main Built-in Types | Type | Meaning | Example | |---|---|---| | `int` | Integer number | `25`, `-10` | | `float` | Floating-point number | `3.14`, `-2.5` | | `complex` | Complex number | `2 + 3j` | | `bool` | Boolean value | `True`, `False` | | `str` | Text/string | `"Python"` | | `NoneType` | Absence of a value | `None` | **Note:** `str` is a built-in sequence type and is covered in greater detail in Unit 2. `NoneType` is included here as a fundamental built-in type. ### 1. Integer (`int`) Stores whole numbers without a decimal point. `python a = 25 b = -10  print(a + b) print(type(a)) ` **Output:** `text 15 <class 'int'> ` ### 2. Floating-point (`float`) Stores numbers with a fractional part. `python price = 99.50 temperature = -2.5  print(type(price)) ` **Output:** `text <class 'float'> ` Floating-point values are approximations for many decimal fractions. Therefore, exact equality checks can sometimes be unreliable. ### 3. Complex (`complex`) A complex number has a real and imaginary component. `python z = 3 + 4j  print(z.real) print(z.imag) ` **Output:** `text 3.0 4.0 ` Python uses `j` to represent the imaginary unit. ### 4. Boolean (`bool`) Stores either `True` or `False`. `python x = 10 y = 5  print(x > y) print(x == y) ` **Output:** `text True False ` Boolean values commonly result from comparison and logical expressions. ### 5. String (`str`) Stores a sequence of characters. `python name = "Python"  print(type(name)) ` Detailed string operations appear in Unit 2. ### 6. None (`NoneType`) Represents the absence of a value. `python result = None  print(result) print(type(result)) ` **Output:** `text None <class 'NoneType'> `
