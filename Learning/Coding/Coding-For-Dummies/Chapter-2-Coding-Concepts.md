# Chapter 2 - Coding Concepts

Essential programming concepts from "Coding For Dummies, 2nd Edition"

[Read on O'Reilly](https://learning.oreilly.com/library/view/-/9781394365562/c02.xhtml)

---

## Variables

Variables store data for later use in your program.

- A variable is a small chunk of computer memory set aside for holding program data
- The process of creating a variable is called declaring
- Many languages let you declare a variable without assigning it a value
- Variable names can't include spaces, so use camelCase or underscores
- The var keyword is a common keyword for declaring variables

---

## Data Types

**Strings**
- A string literal is text enclosed in quotation marks (" or ')
- The empty string ("" or '') contains no characters
- You cannot use the same quote mark inside a string that encloses it

**Numbers**
- Integers are whole numbers
- Floating-point numbers have decimal places
- Use exponential notation for very large or small numbers

**Booleans**
- Can only be true or false
- Used in conditional logic

**Arrays/Lists**
- Group multiple related items into a single variable
- Reference items using index numbers in square brackets

---

## Functions

Functions are reusable blocks of code that perform specific tasks.

- Every function has a name, inputs (arguments), statements, and produces a result
- Python uses def to define functions
- Functions should focus on one specific task
- Arguments are values passed to the function
- Functions return values that can be stored in variables

---

## Control Flow

**Conditionals**
- Use if statements to make decisions in your code
- Conditional execution controls when code runs
- Comparison expressions evaluate to true or false
- if...else statements handle multiple scenarios

**Loops**
- Loops repeat code as long as a condition is true
- while loops continue until the expression becomes false
- Loops make code more efficient

---

## Objects

Objects are programmable things with properties and methods.

- Properties are characteristics of the object (data)
- Methods are actions the object can perform
- Events are things that happen to the object
- Use dot notation: object.property or object.method()

---

## Expressions & Operators

Expressions combine values using operators.

- Operands are the input values
- Operators are symbols like +, -, *, /
- Assignment uses = (single equals)
- Comparison uses == (double equals)
- String concatenation: "Java" + "Script" = "JavaScript"
- Number addition: 2 + 2 = 4

---

## Errors & Debugging

**Three Types of Errors:**

1. Syntax Errors - Misspelled keywords, incorrect punctuation, wrong indentation
2. Runtime Errors - Errors during execution (like uninitialized variables)
3. Logic Errors - Code runs but produces wrong results (hardest to find)

**Debugging Techniques:**

- Use comments to document your code
- Comment out problem statements to isolate issues
- Break complex tasks into smaller pieces
- Use break mode to pause execution
- Step through code one statement at a time
- Monitor variable values during execution

---

## Code Quality

**Comments**
- Use // or # to add comments
- Comments explain code but are ignored by the compiler
- Document your scripts with comments

**Formatting**
- Indent nested blocks by 4 spaces (required in Python)
- Indent for readability in all languages
- Organize code into logical blocks

---

## Quick Reference

**Python Essentials:**

```python
# Variables
name = "value"

# Functions  
def function_name():
    # 4-space indent
    return result

# Conditionals
if condition:
    # code
else:
    # code

# Comments
# This is a comment
```

**Key Rules:**
- Save Python files with .py extension
- Run with: python filename.py
- Indent is required in Python (4 spaces)
- Use meaningful variable names
- Test and debug incrementally

---

Related: [[Chapter-1-What-Is-Coding]]
