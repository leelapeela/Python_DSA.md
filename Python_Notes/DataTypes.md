Python Programming Notes
A beginner-friendly reference covering Python data types, strings, operators, and collection data structures.
Table of Contents
1. Python Built-in Data Types
2. Random Numbers
3. Strings
4. String Slicing
5. String Methods
6. String Concatenation and Formatting
7. Escape Characters
8. Booleans
9. Python Operators
10. Lists
11. Tuples
12. Sets
13. Frozensets
14. Dictionaries
15. Quick Comparison of Collections
1. Python Built-in Data Types
A data type defines the kind of value a variable stores and the operations that can be performed on it. Python provides several built-in data types.
Categories of Built-in Data Types
Category	Data types	Purpose
Text	str	Stores text
Numeric	int, float, complex	Stores numbers
Sequence	list, tuple, range	Stores ordered sequences
Mapping	dict	Stores key-value pairs
Set	set, frozenset	Stores unique elements
Boolean	bool	Represents True or False
Binary	bytes, bytearray, memoryview	Handles binary data
None	NoneType	Represents the absence of a value


Checking a Variable's Data Type
Use the type() function to identify the data type of an object.
x = 25
print(type(x))
Output:
<class 'int'>
Creating Values of Different Data Types
text_value = "Hello"                     # str
integer_value = 20                       # int
float_value = 30.5                       # float
complex_value = 2 + 3j                   # complex

list_value = ["red", "green", "blue"]     # list
tuple_value = ("red", "green", "blue")    # tuple
range_value = range(5)                   # range

dict_value = {"name": "Alex", "age": 20}  # dict
set_value = {"red", "green", "blue"}     # set
frozen_value = frozenset({"red", "blue"}) # frozenset

boolean_value = True                     # bool
bytes_value = b"Hello"                   # bytes
bytearray_value = bytearray(5)           # bytearray
memoryview_value = memoryview(bytes(5))  # memoryview

none_value = None                        # NoneType
Note: Avoid using built-in type names such as str, list, dict, and int as variable names. Doing so can hide the built-in types and functions.

2. Random Numbers
Python provides the random module to generate pseudo-random values. Import the module before using its functions.
import random

number = random.randrange(1, 10)
print(number)
randrange(1, 10) selects a number from 1 up to, but not including, 10.

Some useful functions:
Function	Description
random.random()	Returns a float from 0.0 up to, but not including, 1.0
random.randint(a, b)	Returns an integer between a and b, including both endpoints
random.randrange(start, stop)	Selects a value from the specified range; stop is excluded
random.choice(sequence)	Selects one item from a non-empty sequence


3. Strings
A string (str) is a sequence of Unicode characters used to represent text. Strings are written inside single quotes, double quotes, or triple quotes.
Creating Strings
single_quote = 'Hello'
double_quote = "Python"
multiline = """This is a
multiline string."""
Different quotation marks can be used when the text itself contains a quote.
message1 = "It's a beautiful day."
message2 = 'She said, "Hello!"'
Strings as Sequences
Each character in a string has an index. Python uses zero-based indexing.
word = "PYTHON"

print(word[0])  # P
print(word[1])  # Y
print(word[-1]) # N
- Positive indexing starts at 0 from the left.
- Negative indexing starts at -1 from the right.
- A single character is a string of length one; Python does not have a separate character data type.
Looping Through a String
word = "Python"

for character in word:
    print(character)
Finding String Length
Use len() to find the number of characters.
word = "Python"
print(len(word))
Output:
6
Checking Whether Text Exists
Use in and not in to check whether a character or substring is present.
text = "Learn Python"

print("Python" in text)      # True
print("Java" not in text)    # True
Important Points
- Strings are ordered and support indexing and slicing.
- Strings are immutable. Their individual characters cannot be changed directly.
- String operations and methods produce new values; they do not modify the original string.
4. String Slicing
Slicing extracts a portion of a string.
Syntax
string[start:end:step]
- start: index where slicing begins (included).
- end: index where slicing stops (excluded).
- step: interval between selected characters; defaults to 1.
word = "PYTHON"

print(word[1:4])   # YTH
print(word[:3])    # PYT
print(word[2:])    # THON
print(word[-3:])   # HON
print(word[::2])   # PTO
print(word[::-1])  # NOHTYP
Important Points
- The start index is included; the end index is excluded.
- If start is omitted, slicing begins at the start of the string.
- If end is omitted, slicing continues to the end.
- Negative indexes count from the end.
- Slicing returns a new string and does not change the original string.
5. String Methods
Python provides built-in string methods for searching, transforming, and processing text.
Method	Description
upper()	Converts all letters to uppercase
lower()	Converts all letters to lowercase
capitalize()	Converts the first character to uppercase
title()	Converts the first character of each word to uppercase
strip()	Removes leading and trailing whitespace
lstrip()	Removes leading whitespace
rstrip()	Removes trailing whitespace
replace(old, new)	Replaces occurrences of a substring
split()	Splits a string and returns a list
join(iterable)	Joins strings from an iterable using the given separator
find(sub)	Returns the first index of a substring, or -1 if not found
count(sub)	Counts occurrences of a substring
startswith(prefix)	Checks whether a string starts with a prefix
endswith(suffix)	Checks whether a string ends with a suffix


Examples
text = "  learn python  "

print(text.upper())                 # "  LEARN PYTHON  "
print(text.lower())                 # "  learn python  "
print(text.strip())                 # "learn python"
print(text.replace("python", "Java")) # "  learn Java  "
print(text.split())                 # ['learn', 'python']
Important Points
- String methods are called using the dot (.) operator.
- Strings are immutable, so methods do not change the original string.
- strip() removes whitespace from the beginning and end, not between words.
- split() returns a list of substrings.
- join() combines strings and is called on the separator string.
6. String Concatenation and Formatting
String Concatenation
Concatenation means joining two or more strings. Use the + operator.
first_name = "Alex"
last_name = "Morgan"

full_name = first_name + " " + last_name
print(full_name)
Output:
Alex Morgan
Python does not automatically insert spaces between concatenated strings.
String Formatting
String formatting inserts variables and expressions into a string.
F-Strings
F-strings are a clear and convenient way to format strings. Place f before the quotation mark and put variables or expressions inside {}.
name = "Alex"
age = 20

print(f"My name is {name} and I am {age} years old.")
print(f"Next year, I will be {age + 1}.")
Formatting Decimal Values
Use a format specification such as .2f to display two digits after the decimal point.
price = 45.6789
print(f"Price: {price:.2f}")
Output:
Price: 45.68
format() Method
name = "Alex"
age = 20

print("My name is {} and I am {} years old.".format(name, age))
Important Points
- Combining a string and a number directly with + causes a TypeError; convert the number or use formatting.
- F-strings were introduced in Python 3.6.
- F-strings support expressions and formatting specifications inside {}.
- The format() method is another way to insert values into strings.
7. Escape Characters
An escape character is a backslash (\) followed by another character. It represents special characters inside a string.
Escape sequence	Meaning
\'	Single quotation mark
\"	Double quotation mark
\\	Backslash
\n	New line
\r	Carriage return
\t	Horizontal tab
\b	Backspace
\f	Form feed
\ooo	Character represented by an octal value
\xhh	Character represented by a hexadecimal value


Example
print("Hello\nPython")
print("Name:\tAlex")
print("It\'s Python")
print("C:\\Users\\Alex")
Output:
Hello
Python
Name:   Alex
It's Python
C:\Users\Alex
8. Booleans
The Boolean data type (bool) has only two values: True and False. Booleans are commonly used in comparisons and decision-making.
Boolean Expressions
Comparison expressions return a Boolean value.
print(10 > 5)   # True
print(10 == 5)  # False
print(10 != 5)  # True
The bool() Function
Use bool() to evaluate whether a value is truthy or falsy.
print(bool(10))       # True
print(bool(0))        # False
print(bool("Python")) # True
print(bool(""))       # False
Common falsy values include:
- False
- None
- Numeric zero, such as 0, 0.0, and 0j
- Empty strings, such as ""
- Empty collections, such as [], (), {}, and set()
Most other values are truthy.
Boolean Values in Conditions
age = 20

if age >= 18:
    print("Eligible")
else:
    print("Not eligible")
Boolean Functions
A function can return True or False.
def is_even(number):
    return number % 2 == 0

print(is_even(8))  # True
Type Checking with isinstance()
value = 25
print(isinstance(value, int))  # True
isinstance() checks whether an object belongs to a specified type or class.
9. Python Operators
Operators are symbols or keywords that perform operations on values and variables. The values on which operators act are called operands.

Python has the following main operator categories.
9.1 Arithmetic Operators
Arithmetic operators perform mathematical calculations.

Assume a = 10 and b = 3.
Operator	Operation	Example	Result
+	Addition	a + b	13
-	Subtraction	a - b	7
*	Multiplication	a * b	30
/	Division	a / b	3.333...
%	Modulus (remainder)	a % b	1
**	Exponentiation	a ** b	1000
//	Floor division	a // b	3


Note: Floor division rounds the result down towards negative infinity. For example, -7 // 2 gives -4.

9.2 Assignment Operators
Assignment operators assign values to variables or update their values.

Assume x = 10.
Operator	Example	Equivalent operation
=	x = 5	Assigns 5 to x
+=	x += 3	x = x + 3
-=	x -= 3	x = x - 3
*=	x *= 3	x = x * 3
/=	x /= 3	x = x / 3
%=	x %= 3	x = x % 3
//=	x //= 3	x = x // 3
**=	x **= 3	x = x ** 3
&=	x &= 3	Bitwise AND, then assign
`	=`	`x
^=	x ^= 3	Bitwise XOR, then assign
>>=	x >>= 1	Right shift, then assign
<<=	x <<= 1	Left shift, then assign


The assignment expression operator (:=), also called the walrus operator, assigns a value as part of an expression.
if (length := len("Python")) > 5:
    print(length)
9.3 Comparison Operators
Comparison operators compare two values and return True or False.
Operator	Meaning	Example
==	Equal to	5 == 5 → True
!=	Not equal to	5 != 3 → True
>	Greater than	5 > 3 → True
<	Less than	3 < 5 → True
>=	Greater than or equal to	5 >= 5 → True
<=	Less than or equal to	3 <= 5 → True


Chained Comparisons
Python allows multiple comparisons in one expression.
x = 7
print(1 < x < 10)  # True
This is equivalent to 1 < x and x < 10.
9.4 Logical Operators
Logical operators combine conditions or reverse a condition.
Operator	Description
and	True when both conditions are true
or	True when at least one condition is true
not	Reverses the truth value


age = 20
has_id = True

print(age >= 18 and has_id)  # True
print(age < 18 or has_id)    # True
print(not has_id)            # False
Note: In Python, and and or can return one of their operands, not necessarily a Boolean value. In conditions, they are commonly used to combine truth tests.

9.5 Identity Operators
Identity operators check whether two variables refer to the same object, not merely whether their values are equal.
Operator	Description
is	True if both references point to the same object
is not	True if they point to different objects


a = [1, 2, 3]
b = a
c = [1, 2, 3]

print(a is b)  # True
print(a is c)  # False
print(a == c)  # True
Difference Between is and ==
is	==
Checks object identity.	Checks value equality.
Tests whether two references point to the same object.	Tests whether two objects have equal values.


Use == for value comparison. Use is when identity matters, especially for checks such as value is None.
9.6 Membership Operators
Membership operators check whether a value exists in a sequence or collection.
Operator	Description
in	True if the value is present
not in	True if the value is absent


fruits = ["apple", "banana", "mango"]

print("apple" in fruits)      # True
print("orange" not in fruits) # True
For dictionaries, membership checks keys by default.
9.7 Bitwise Operators
Bitwise operators work on the binary representation of integers.
Operator	Name	Description
&	AND	Bit is 1 if both corresponding bits are 1
`	`	OR
^	XOR	Bit is 1 if corresponding bits are different
~	NOT	Inverts the bits
<<	Left shift	Shifts bits to the left
>>	Right shift	Shifts bits to the right


Example:
a = 5  # Binary: 0101
b = 3  # Binary: 0011

print(a & b)  # 1
print(a | b)  # 7
print(a ^ b)  # 6
print(a << 1) # 10
print(a >> 1) # 2
print(~a)     # -6
9.8 Conditional (Ternary) Expression
A conditional expression is a compact, one-line alternative to a simple if-else statement.

Syntax:
value_if_true if condition else value_if_false
Example:
age = 20
status = "Adult" if age >= 18 else "Minor"
print(status)
Output:
Adult
Nested conditional expressions are possible, but regular if-elif-else statements are often easier to read when there are several conditions.
9.9 Operator Precedence
Operator precedence determines the order in which parts of an expression are evaluated.

A simplified order, from higher to lower precedence:
1. Parentheses: ()
2. Exponentiation: **
3. Unary operators: +x, -x, ~x
4. Multiplication, division, floor division, and modulus: *, /, //, %
5. Addition and subtraction: +, -
6. Bitwise shifts: <<, >>
7. Bitwise AND: &
8. Bitwise XOR: ^
9. Bitwise OR: |
10. Comparisons, membership, and identity tests
11. Logical NOT: not
12. Logical AND: and
13. Logical OR: or
14. Conditional expression: if ... else
Important points:
- Parentheses can make the intended order clear.
- Multiplication and division are evaluated before addition and subtraction.
- Most operators at the same precedence level are evaluated from left to right.
- Exponentiation is evaluated from right to left.
- When unsure, use parentheses.
10. Lists
A list is an ordered, mutable collection that stores multiple items in a single variable. Lists are created using square brackets ([]).
Creating Lists
fruits = ["apple", "banana", "cherry"]
numbers = [10, 20, 30, 40]
mixed = ["Alex", 20, True, 5.5]
empty_list = []
List Characteristics
- Ordered: Items retain their insertion order.
- Mutable: Items can be added, changed, or removed.
- Allows duplicates: The same value can appear more than once.
- Indexed: Positive and negative indexing are supported.
- Mixed data types: A list can contain different types of values.
Accessing List Items
Use indexes to access individual elements.
fruits = ["apple", "banana", "cherry"]

print(fruits[0])   # apple
print(fruits[1])   # banana
print(fruits[-1])  # cherry
List Slicing
Use list[start:end:step] to retrieve a range of elements.
numbers = [10, 20, 30, 40, 50]

print(numbers[1:4])  # [20, 30, 40]
print(numbers[:3])   # [10, 20, 30]
print(numbers[2:])   # [30, 40, 50]
print(numbers[::-1]) # [50, 40, 30, 20, 10]
The start index is included and the end index is excluded.
Checking Whether an Item Exists
fruits = ["apple", "banana", "cherry"]

print("banana" in fruits)      # True
print("orange" not in fruits)  # True
Changing List Items
Lists are mutable, so elements can be changed using indexes or slices.
fruits = ["apple", "banana", "cherry"]

fruits[1] = "mango"
print(fruits)
Output:
['apple', 'mango', 'cherry']
A range of items can also be replaced.
numbers = [10, 20, 30, 40]
numbers[1:3] = [25, 35]
print(numbers)  # [10, 25, 35, 40]
Replacing a slice with a different number of elements can change the list length.
Adding Items to a List
Method	Description	Example
append(item)	Adds one item at the end	fruits.append("orange")
insert(index, item)	Adds one item at a specified position	fruits.insert(1, "orange")
extend(iterable)	Adds each item from an iterable	fruits.extend(["kiwi", "grape"])


fruits = ["apple", "banana"]

fruits.append("cherry")
fruits.insert(1, "mango")
fruits.extend(["orange", "grape"])

print(fruits)
Remember: append() adds its argument as one item. extend() adds the elements of the iterable one by one. When a dictionary is passed to extend(), its keys are added.
Removing Items from a List
Method / keyword	Description
remove(value)	Removes the first occurrence of the specified value
pop(index)	Removes and returns the item at the specified index
pop()	Removes and returns the last item
del list[index]	Deletes an item at the specified index
del list	Deletes the list variable
clear()	Removes all items but keeps the empty list


fruits = ["apple", "banana", "cherry", "banana"]

fruits.remove("banana")
last_item = fruits.pop()
del fruits[0]
print(fruits)  # ['cherry']
print(last_item)  # banana
remove() raises a ValueError if the value is not found. pop() raises an IndexError if the requested index does not exist or the list is empty.
Looping Through a List
Using a for Loop
fruits = ["apple", "banana", "cherry"]

for fruit in fruits:
    print(fruit)
Using Index Numbers
fruits = ["apple", "banana", "cherry"]

for index in range(len(fruits)):
    print(fruits[index])
Using a while Loop
fruits = ["apple", "banana", "cherry"]
index = 0

while index < len(fruits):
    print(fruits[index])
    index += 1
List Comprehension
List comprehension is a concise way to create a new list from an iterable. It can transform or filter elements.

Syntax:
new_list = [expression for item in iterable if condition]
The condition is optional.
numbers = [1, 2, 3, 4, 5, 6]

squares = [number ** 2 for number in numbers]
even_numbers = [number for number in numbers if number % 2 == 0]

print(squares)       # [1, 4, 9, 16, 25, 36]
print(even_numbers)  # [2, 4, 6]
A conditional expression can also be used:
labels = ["Even" if number % 2 == 0 else "Odd" for number in numbers]
List comprehension creates a new list and does not modify the original iterable.
Sorting Lists
sort() Method
sort() sorts the original list in place. By default, it sorts in ascending order.
numbers = [40, 10, 30, 20]

numbers.sort()
print(numbers)  # [10, 20, 30, 40]

numbers.sort(reverse=True)
print(numbers)  # [40, 30, 20, 10]
The key parameter allows custom sorting.
names = ["alex", "Zara", "ben"]
names.sort(key=str.lower)
print(names)
sorted() Function
sorted() returns a new sorted list and leaves the original iterable unchanged.
numbers = [30, 10, 20]
new_numbers = sorted(numbers)

print(new_numbers)  # [10, 20, 30]
print(numbers)      # [30, 10, 20]
reverse() Method
reverse() reverses the current order; it does not sort the list.
numbers = [10, 30, 20]
numbers.reverse()
print(numbers)  # [20, 30, 10]
Copying Lists
Direct assignment does not create a new list.
first = [10, 20, 30]
second = first
second[0] = 99

print(first)  # [99, 20, 30]
Both variables refer to the same list.

To create a shallow copy, use:
first = [10, 20, 30]

copy1 = first.copy()
copy2 = list(first)
copy3 = first[:]
A shallow copy creates a new outer list, but nested mutable objects are still shared.
Common List Methods
Method	Description
append()	Adds an item at the end
clear()	Removes all items
copy()	Returns a shallow copy
count(value)	Counts occurrences of a value
extend(iterable)	Adds items from an iterable
index(value)	Returns the index of the first occurrence
insert(index, value)	Inserts an item at a position
pop()	Removes and returns an item
remove(value)	Removes the first matching value
reverse()	Reverses the current order
sort()	Sorts the list in place


Important: Most list methods modify the original list. count() and index() search the list; they do not modify it.
11. Tuples
A tuple is an ordered, immutable collection used to store multiple items in one variable. Tuples are created using parentheses (()), and they allow duplicate values.
Creating Tuples
fruits = ("apple", "banana", "cherry")
numbers = (10, 20, 30)
mixed = ("Alex", 20, True)
empty_tuple = ()

single_item = ("apple",)
A single-item tuple must contain a trailing comma. ("apple") is a string, not a tuple.

Tuples can also be created without parentheses:
colors = "red", "green", "blue"
Tuple Characteristics
- Ordered: Elements retain their order.
- Immutable: Elements cannot be added, removed, or reassigned.
- Allows duplicates: Repeated values are permitted.
- Indexed: Supports positive and negative indexing.
- Mixed data types: Can contain different data types.
Accessing Tuple Items
fruits = ("apple", "banana", "cherry")

print(fruits[0])   # apple
print(fruits[-1])  # cherry
Tuple Slicing
numbers = (10, 20, 30, 40, 50)

print(numbers[1:4])  # (20, 30, 40)
print(numbers[:3])   # (10, 20, 30)
print(numbers[2:])   # (30, 40, 50)
The start index is included and the end index is excluded. Slicing returns a new tuple.
Checking Whether an Item Exists
fruits = ("apple", "banana", "cherry")

print("banana" in fruits)  # True
Updating Tuples
Tuples are immutable, so their elements cannot be changed directly. If a modified tuple is required, create a new tuple or temporarily convert it to a list.
fruits = ("apple", "banana", "cherry")

temporary_list = list(fruits)
temporary_list[1] = "mango"
fruits = tuple(temporary_list)

print(fruits)  # ('apple', 'mango', 'cherry')
Adding an item by creating a new tuple:
fruits = ("apple", "banana")
fruits = fruits + ("cherry",)
print(fruits)
The del statement can delete the entire tuple variable.
Tuple Packing and Unpacking
Packing means combining multiple values into a tuple.
person = ("Alex", 20, "CSE")
Unpacking means assigning tuple elements to separate variables.
name, age, department = person

print(name)        # Alex
print(age)         # 20
print(department)  # CSE
The number of variables should match the number of elements unless starred unpacking is used.
Using the * Operator
The starred variable collects the remaining values into a list.
numbers = (10, 20, 30, 40, 50)

first, *middle, last = numbers

print(first)   # 10
print(middle)  # [20, 30, 40]
print(last)    # 50
Only one starred target is allowed in an unpacking assignment.
Looping Through Tuples
Using a for Loop
fruits = ("apple", "banana", "cherry")

for fruit in fruits:
    print(fruit)
Using Index Numbers
fruits = ("apple", "banana", "cherry")

for index in range(len(fruits)):
    print(fruits[index])
Using a while Loop
fruits = ("apple", "banana", "cherry")
index = 0

while index < len(fruits):
    print(fruits[index])
    index += 1
Joining and Repeating Tuples
Use + to concatenate tuples and * to repeat their elements.
first = (1, 2)
second = (3, 4)

combined = first + second
repeated = first * 2

print(combined)  # (1, 2, 3, 4)
print(repeated)  # (1, 2, 1, 2)
These operations create new tuples; the original tuples remain unchanged.
Tuple Methods
Tuples have two built-in methods.
Method	Description
count(value)	Returns the number of occurrences of a value
index(value)	Returns the index of the first occurrence


numbers = (10, 20, 10, 30)

print(numbers.count(10))  # 2
print(numbers.index(20))  # 1
index() raises a ValueError if the specified value is not found.
12. Sets
A set is a mutable collection used to store unique elements. Sets do not support indexing or slicing, and their iteration order is not guaranteed.
Creating Sets
fruits = {"apple", "banana", "cherry"}
numbers = {10, 20, 30}

# Duplicate values are automatically removed
unique_numbers = {1, 2, 2, 3}

# Empty set
empty_set = set()
{} creates an empty dictionary, not an empty set. Use set() to create an empty set.

A set can also be created from an iterable:
fruits = set(("apple", "banana", "cherry"))
Set Characteristics
- Unique elements: Duplicate values are removed.
- Unordered: Do not rely on a fixed iteration order.
- Not indexed: Items cannot be accessed using indexes or slices.
- Mutable collection: Elements can be added or removed.
- Hashable elements: Each element must be hashable (for example, strings, numbers, and suitable tuples).
Python treats values such as True and 1 as equal in sets; similarly, False and 0.
Accessing Set Items
Sets do not support indexing. Use a for loop to iterate through their elements.
fruits = {"apple", "banana", "cherry"}

for fruit in fruits:
    print(fruit)
Use in and not in to check membership.
print("apple" in fruits)      # True
print("orange" not in fruits) # True
Adding Items to Sets
Method	Description
add(item)	Adds one element
update(iterable)	Adds elements from an iterable


fruits = {"apple", "banana"}

fruits.add("cherry")
fruits.update(["orange", "mango"])

print(fruits)
Duplicate values are ignored. Both methods modify the original set. When a dictionary is passed to update(), its keys are added.
Removing Items from Sets
Method / keyword	Description
remove(value)	Removes an element; raises KeyError if it is absent
discard(value)	Removes an element; does not raise an error if it is absent
pop()	Removes and returns an arbitrary element
clear()	Removes all elements
del	Deletes the set variable


fruits = {"apple", "banana", "cherry"}

fruits.remove("banana")
fruits.discard("orange")
removed_item = fruits.pop()

print(fruits)
print(removed_item)
Because sets are unordered, do not assume which element pop() will remove.
Looping Through Sets
Use a for loop to process each element.
colors = {"red", "green", "blue"}

for color in colors:
    print(color)
The order of output is not guaranteed.
Set Operations
Set operations are useful for combining sets and finding common or different elements.

Let:
A = {1, 2, 3, 4}
B = {3, 4, 5, 6}
Union
The union combines all unique elements from both sets.
print(A.union(B))
print(A | B)
Result: {1, 2, 3, 4, 5, 6}
- union() returns a new set.
- It can accept other iterables such as lists and tuples.
- The | operator requires sets.
Intersection
The intersection returns elements common to both sets.
print(A.intersection(B))
print(A & B)
Result: {3, 4}

intersection() returns a new set. intersection_update() keeps only common elements in the original set.
Difference
The difference returns elements that are in the first set but not in the second.
print(A.difference(B))
print(A - B)
Result: {1, 2}

Difference is directional: A - B and B - A can produce different results. difference_update() modifies the original set.
Symmetric Difference
The symmetric difference returns elements that are in either set, but not in both.
print(A.symmetric_difference(B))
print(A ^ B)
Result: {1, 2, 5, 6}

symmetric_difference() returns a new set. symmetric_difference_update() modifies the original set.
Set Update Methods
Method	Description
update()	Adds elements from another iterable
intersection_update()	Keeps only common elements
difference_update()	Removes elements found in another set
symmetric_difference_update()	Keeps only non-common elements


These methods modify the original set.
Other Useful Set Methods
Method	Description
isdisjoint(other)	Returns True if two sets have no common elements
issubset(other)	Returns True if every element of the set is in other
issuperset(other)	Returns True if the set contains every element of other
copy()	Returns a shallow copy
clear()	Removes all elements


Complete Set Method Reference
Method	Purpose
add()	Add one element
clear()	Remove all elements
copy()	Create a shallow copy
discard()	Remove an element safely
remove()	Remove a required element
pop()	Remove and return an arbitrary element
update()	Add elements from iterables
union()	Combine unique elements
intersection()	Find common elements
difference()	Find elements unique to the first set
symmetric_difference()	Find non-common elements
intersection_update()	Update with common elements
difference_update()	Update by removing common elements
symmetric_difference_update()	Update with non-common elements
isdisjoint()	Check whether sets have no common elements
issubset()	Check subset relationship
issuperset()	Check superset relationship


Methods ending in _update() modify the original set. The non-update set operations return a new set.
13. Frozensets
A frozenset is an immutable version of a set. It stores unique elements and does not support adding or removing elements after creation.
Creating a Frozenset
fruits = frozenset(["apple", "banana", "cherry"])
print(fruits)
Characteristics
- Stores unique elements.
- Does not support indexing.
- Is immutable.
- Can be used as an element of another set or as a dictionary key, provided its elements are hashable.
- Supports non-mutating set operations.
Supported Frozenset Methods
Method	Description
copy()	Returns a shallow copy
union()	Returns all unique elements
intersection()	Returns common elements
difference()	Returns elements not present in another set
symmetric_difference()	Returns non-common elements
isdisjoint()	Checks whether there are no common elements
issubset()	Checks whether it is a subset
issuperset()	Checks whether it is a superset


The corresponding operators include |, &, -, ^, <=, <, >=, and > where applicable.

Frozensets do not support methods such as add(), remove(), discard(), pop(), clear(), or update().
14. Dictionaries
A dictionary is a mutable collection that stores information as key-value pairs. Dictionaries are written using curly brackets ({}).
Creating Dictionaries
student = {
    "name": "Alex",
    "age": 20,
    "department": "CSE"
}

empty_dict = {}
another_empty_dict = dict()
A dictionary can also be created using the dict() constructor:
student = dict(name="Alex", age=20)
Dictionary Characteristics
- Key-value structure: Each item contains a key and its corresponding value.
- Ordered: Dictionaries preserve insertion order (guaranteed in Python 3.7 and later).
- Mutable: Items can be added, updated, or removed.
- Unique keys: Duplicate keys are not stored; a later value replaces an earlier value.
- Hashable keys: Keys must be hashable, such as strings, numbers, or suitable tuples.
- Flexible values: Values can be of any data type, including lists and other dictionaries.
Accessing Dictionary Items
Use square brackets with a key or the get() method.
student = {"name": "Alex", "age": 20}

print(student["name"])       # Alex
print(student.get("age"))    # 20
Difference:
- student["key"] raises a KeyError if the key does not exist.
- student.get("key") returns None by default if the key is missing. A custom default can be supplied.
print(student.get("grade", "Not available"))
Viewing Keys, Values, and Items
Method	Description
keys()	Returns a view of all keys
values()	Returns a view of all values
items()	Returns a view of key-value pairs as tuples


student = {"name": "Alex", "age": 20}

print(student.keys())
print(student.values())
print(student.items())
These are dynamic view objects, not ordinary lists. Changes to the dictionary are reflected in the views.
Checking Whether a Key Exists
The in operator checks dictionary keys by default.
student = {"name": "Alex", "age": 20}

print("name" in student)      # True
print("grade" not in student) # True
Changing Dictionary Values
Assign a new value to an existing key or use update().
student = {"name": "Alex", "age": 20}

student["age"] = 21
student.update({"name": "Alex Morgan"})

print(student)
Adding Dictionary Items
Assign a value to a new key or use update().
student = {"name": "Alex", "age": 20}

student["department"] = "CSE"
student.update({"city": "Visakhapatnam"})

print(student)
If the key already exists, its value is updated instead of creating a duplicate key.
Removing Dictionary Items
Method / keyword	Description
pop(key)	Removes the specified key and returns its value
popitem()	Removes and returns the last inserted key-value pair
del dict[key]	Deletes the item with the specified key
del dict	Deletes the dictionary variable
clear()	Removes all items but keeps the empty dictionary


student = {
    "name": "Alex",
    "age": 20,
    "department": "CSE"
}

removed_age = student.pop("age")
last_item = student.popitem()
del student["name"]

print(student)
print(removed_age)
print(last_item)
pop() raises a KeyError if the key is missing unless a default value is provided.
Looping Through Dictionaries
Loop Through Keys
student = {"name": "Alex", "age": 20}

for key in student:
    print(key)
Loop Through Values
for value in student.values():
    print(value)
Loop Through Key-Value Pairs
for key, value in student.items():
    print(key, value)
A normal for loop over a dictionary iterates through its keys.
Copying Dictionaries
Direct assignment creates another reference to the same dictionary.
first = {"name": "Alex", "age": 20}
second = first

second["age"] = 21
print(first["age"])  # 21
To create a shallow copy, use copy() or dict().
first = {"name": "Alex", "age": 20}

copy1 = first.copy()
copy2 = dict(first)
A shallow copy creates a separate outer dictionary, but nested mutable objects are still shared.
Nested Dictionaries
A nested dictionary is a dictionary that contains other dictionaries as values. It is useful for organizing related information.
students = {
    "student1": {
        "name": "Alex",
        "age": 20
    },
    "student2": {
        "name": "Sam",
        "age": 21
    }
}

print(students["student2"]["name"])  # Sam
Use nested loops to process nested dictionaries.
for student_id, details in students.items():
    print(student_id)

    for key, value in details.items():
        print(key, value)
Useful Dictionary Methods
Method	Description
clear()	Removes all items
copy()	Returns a shallow copy
fromkeys(keys, value)	Creates a dictionary using the given keys and a common value
get(key)	Returns the value for a key, or a default
items()	Returns a view of key-value pairs
keys()	Returns a view of keys
pop(key)	Removes a specified key and returns its value
popitem()	Removes and returns the last inserted pair
setdefault(key, default)	Returns a key's value; inserts the default if the key is absent
update()	Adds or updates key-value pairs
values()	Returns a view of values


Example: setdefault()
student = {"name": "Alex"}

student.setdefault("age", 20)
print(student)  # {'name': 'Alex', 'age': 20}
Example: fromkeys()
keys = ["name", "age", "city"]
student = dict.fromkeys(keys, "Not provided")

print(student)
Note: If a mutable object is used as the common value in fromkeys(), all keys refer to that same object. Use a comprehension when each key needs its own separate mutable value.

15. Quick Comparison of Collections
Python commonly uses four collection types: lists, tuples, sets, and dictionaries.
Feature	List	Tuple	Set	Dictionary
Syntax	[]	()	{}	{key: value}
Ordered	Yes	Yes	No guaranteed order	Yes
Mutable	Yes	No	Yes	Yes
Allows duplicate elements	Yes	Yes	No	Keys must be unique
Access	Index	Index	Iteration / membership	Key
Main use	Changeable sequence	Fixed sequence	Unique elements	Key-value data


Choosing the Right Collection
- Use a list when you need an ordered collection that can be changed.
- Use a tuple when you need an ordered collection that should not be changed.
- Use a set when you need unique elements or mathematical set operations.
- Use a dictionary when you need to associate keys with values.
- Use a frozenset when you need a set that cannot be modified.
Quick Revision
- type() identifies an object's type.
- len() returns the number of items in a collection or characters in a string.
- Strings and tuples are immutable.
- Lists, sets, and dictionaries are mutable.
- List and tuple indexing starts at 0.
- Negative index -1 refers to the last item.
- In slicing, the start is included and the end is excluded.
- append() adds one item; extend() adds items from an iterable.
- remove() removes by value; pop() removes by position (or the last item by default) and returns it.
- sort() changes a list in place; sorted() returns a new sorted list.
- A set stores unique hashable elements and does not support indexing.
- A frozenset is an immutable set.
- A dictionary stores key-value pairs and preserves insertion order.
- In a dictionary, in checks keys by default.
- is checks object identity; == checks value equality.