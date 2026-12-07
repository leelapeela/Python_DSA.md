# Python Basics

## 1. Python Setup and Execution

### Check Python Version
To check the installed Python version, use the following command in the Command Prompt or Terminal:

```bash
python --version
```

### Run a Python File
To execute a Python file in the terminal:

```bash
python file_name.py
```

### Python File Saving Format
Python files are saved with the `.py` extension.

Example: `filename.py`

---

## 2. Python Statements

1. A computer program is a list of instructions to be executed by a computer.
2. These programming instructions are called **statements**.
3. In Python, statements are generally written on separate lines. We don't need to use a semicolon (`;`) at the end of every statement, unlike many other programming languages.
4. Statements are executed one by one, in the same order in which they are written.

**Example:**

```python
x = 10
y = 20
print(x + y)
```

**Output:**
```text
30
```

---

## 3. Python Output – print()

The `print()` function is used to display text and output values.

### 3.1 Print Text

Use the `print()` function to display text.

**Example:**
```python
print("Hello, Python!")
```

**Output:**
```text
Hello, Python!
```

**Note:** Each `print()` call displays its output on a new line by default.

### 3.2 Single or Double Quotes

Text in Python must be enclosed within quotation marks.

We can use either:
- Double quotes (`" "`)
- Single quotes (`' '`)

**Example:**
```python
print("Hello")
print('Hi')
```

**Output:**
```text
Hello
Hi
```

### 3.3 Print Without a New Line

If we want to print multiple words on the same line, we can use the `end` parameter.

**Example:**
```python
print("Hello", end="")
print("World")
```

**Output:**
```text
HelloWorld
```

### 3.4 Print Numbers

We can use the `print()` function to display numbers.

Unlike text, numbers do not need to be enclosed within quotation marks.

**Example:**
```python
print(3)
```

**Output:**
```text
3
```

We can also perform mathematical operations inside the `print()` function.

**Example:**
```python
print(3 + 3)
```

**Output:**
```text
6
```

### 3.5 Mix Text and Numbers

We can combine text and numbers in a single output by separating them with a comma (`,`).

**Example:**
```python
print("I am", 35, "years old.")
```

**Output:**
```text
I am 35 years old.
```

---

## 4. Python Comments

Comments are used to explain Python code.

**Uses of comments:**
- To explain the code.
- To make the code more readable.
- To prevent the execution of specific lines of code while testing.

### 4.1 Single-Line Comments

A single-line comment starts with the hash symbol (`#`).

**Example:**
```python
# This is a comment
print("Hello")
```

Comments can also be placed at the end of a line. Python ignores the comment portion.

**Example:**
```python
print("Hello")  # Display Hello
```

We can also use comments to prevent Python from executing a particular statement.

**Example:**
```python
# print("This statement will not execute")
print("Hello")
```

### 4.2 Multi-Line Comments

Python does not have a special syntax for multi-line comments.

We can use the `#` symbol on multiple lines or use an unassigned multi-line string.

Triple quotes can be used to create multi-line strings.

**Example:**
```python
"""
This is
a multiline
string.
"""
```

**Note:** Triple-quoted text is technically a string literal, not a comment. For actual multi-line comments, using `#` on each line is recommended.

---

## 5. Python Variables

Variables are containers used for storing data values.

### 5.1 Creating Variables

- Python does not have a separate command for declaring variables.
- A variable is created when we first assign a value to it.
- Variables do not need to be declared with any particular data type.
- Python automatically identifies the data type based on the assigned value.

**Example:**
```python
x = 5
y = "Leela"

print(x)
print(y)
```

**Output:**
```text
5
Leela
```

Variables can also change their data type after they have been created.

**Example:**
```python
x = 4
x = "Sally"

print(x)
```

**Output:**
```text
Sally
```

### 5.2 Casting

Casting is used to specify or convert the data type of a variable.

Python provides the following functions:

- `str()` – Converts a value into a string.
- `int()` – Converts a value into an integer.
- `float()` – Converts a value into a floating-point number.

**Example:**
```python
x = str(3)
y = int(3)
z = float(3)

print(x)
print(y)
print(z)
```

**Output:**
```text
3
3
3.0
```

### 5.3 Get the Type of a Variable

We can find the data type of a variable using the `type()` function.

**Example:**
```python
x = 5
y = "Leela"

print(type(x))
print(type(y))
```

**Output:**
```text
<class 'int'>
<class 'str'>
```

### 5.4 Single or Double Quotes

String variables can be declared using either single or double quotation marks.

**Example:**
```python
name1 = "Leela"
name2 = 'Python'

print(name1)
print(name2)
```

**Output:**
```text
Leela
Python
```

### 5.5 Case-Sensitive Variables

Python variable names are case-sensitive.

This means uppercase and lowercase letters are treated as different characters.

For example:
- `a` and `A` are different variables.
- `name` and `Name` are different variables.

**Example:**
```python
a = 10
A = 20

print(a)
print(A)
```

**Output:**
```text
10
20
```

**Remember:** Python treats `a` and `A` as two different variables.