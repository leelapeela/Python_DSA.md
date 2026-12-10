# Python Functions

## 1. Introduction to Functions

A **function** is a reusable block of code that performs a specific task. It executes only when it is called.

Functions help us:
- Avoid code repetition.
- Organize programs into smaller, manageable parts.
- Improve code readability.
- Reuse code whenever required.
- Make debugging and maintenance easier.

## 2. Creating a Function

In Python, the `def` keyword is used to define a function.

### Syntax

```python
def function_name():
    # Statements
```

### Example

```python
def my_function():
    print("Hello from a function")
```

**Output:** No output is displayed because the function has only been defined, not called.

### Important Points
- `def` is the keyword used to define a function.
- `function_name` is the name of the function.
- Parentheses `()` are used after the function name.
- A colon `:` indicates the beginning of the function body.
- The function body must be properly indented.

## 3. Calling a Function

A function executes only when it is called.

To call a function, write its name followed by parentheses.

### Example

```python
def my_function():
    print("Hello from a function")

my_function()
```

**Output:**
```text
Hello from a function
```

### Calling a Function Multiple Times

The same function can be called multiple times without rewriting its code.

```python
def my_function():
    print("Hello from a function")

my_function()
my_function()
my_function()
```

**Output:**
```text
Hello from a function
Hello from a function
Hello from a function
```

## 4. Function Naming Rules

Function names follow the same naming rules as Python variables.

**Rules:**

1. A function name must start with a letter or underscore (`_`).
2. It can contain letters, numbers, and underscores.
3. It cannot contain spaces or special characters.
4. Function names are case-sensitive.
5. Python keywords cannot be used as function names.

### Examples

**Valid function names:**

```python
calculate_sum()
_private_function()
myFunction2()
```

**Invalid function names:**

```python
2calculate()       # Starts with a number
my-function()      # Contains a hyphen
my function()      # Contains a space
```

**Best Practice:** Use descriptive function names that clearly explain their purpose. Follow the `snake_case` naming convention.

Example: `calculate_total()`, `find_maximum()`, `display_result()`.

## 5. Why Use Functions?

Functions help eliminate repetitive code by allowing us to write a particular task once and reuse it whenever needed.

### Example: Without Functions

```python
temp1 = 77
celsius1 = (temp1 - 32) * 5 / 9
print(celsius1)

temp2 = 95
celsius2 = (temp2 - 32) * 5 / 9
print(celsius2)

temp3 = 50
celsius3 = (temp3 - 32) * 5 / 9
print(celsius3)
```

The same calculation is repeated multiple times.

### Example: With Functions

```python
def fahrenheit_to_celsius(fahrenheit):
    return (fahrenheit - 32) * 5 / 9

print(fahrenheit_to_celsius(77))
print(fahrenheit_to_celsius(95))
print(fahrenheit_to_celsius(50))
```

**Output:**
```text
25.0
35.0
10.0
```

**Advantage:** We write the calculation once and reuse it with different values.

## 6. Return Values

The `return` statement is used to send a result from a function back to the statement that called it.

When Python executes a `return` statement:
- The function immediately stops executing.
- The specified value is sent back to the caller.
- The returned value can be stored in a variable or used directly.

### Example 1: Returning a Value

```python
def get_greeting():
    return "Hello from a function"

message = get_greeting()
print(message)
```

**Output:**
```text
Hello from a function
```

### Example 2: Using Return Directly

```python
def get_greeting():
    return "Hello from a function"

print(get_greeting())
```

**Output:**
```text
Hello from a function
```

### Example 3: Returning a Calculation

```python
def add(a, b):
    return a + b

result = add(10, 20)
print(result)
```

**Output:**
```text
30
```

### Important: Return vs Print

| `return` | `print()` |
|---|---|
| Sends a value back to the caller. | Displays information on the screen. |
| Can be stored in a variable. | Does not return the displayed value. |
| Ends the function when executed. | Does not automatically end the function. |

### Default Return Value

If a function does not contain a `return` statement, Python automatically returns `None`.

```python
def my_function():
    print("Hello")

result = my_function()
print(result)
```

**Output:**
```text
Hello
None
```

## 7. The pass Statement

The `pass` statement is used as a placeholder when a function has no implementation yet.

It allows us to define an empty function without causing an indentation or syntax error.

### Syntax

```python
def function_name():
    pass
```

### Example

```python
def my_function():
    pass

my_function()
```

**Output:** No output.

### Uses of pass
- Creating placeholder functions.
- Defining program structure before implementation.
- Avoiding errors when a code block is intentionally left empty.

## 8. Quick Revision

| Concept | Description |
|---|---|
| `def` | Defines a function. |
| Function Call | Executes a function. |
| `return` | Sends a value back to the caller. |
| `None` | Default return value when no explicit return is provided. |
| `pass` | Acts as an empty placeholder. |
| Indentation | Defines the function body. |
| Reusability | Allows code to be used multiple times. |

## 9. Key Takeaways

- Functions are reusable blocks of code.
- Use `def` to create a function.
- Call a function using its name followed by parentheses.
- Use `return` to send values back from a function.
- A function without an explicit return statement returns `None`.
- Use `pass` when a function needs to be defined but implemented later.
- Follow descriptive `snake_case` naming conventions.

---

**Next Topic:** Python Function Arguments and Parameters.