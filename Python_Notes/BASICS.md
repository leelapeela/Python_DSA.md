TO check the version of python:python --version
(in command prompt or terminal)

To run python file in terminal: python file_name.py

file Saving Format: filename.py

>python_ Statements:
1. A computer program is a list of "instructions" to be "exevcuted by a computer.

2. These programming instructions are called statements.

#In python, a statement ends with line ends. we don't need to use a semicolon(;), like many other programming languages.

3. The statements are executed one by one, in same order as they are written.

> Python_Output / Print:
1. Print Text:
 use print() function to display text or output values
e.g.,: print("Hello, Python!")

#Each call prints text on a new line by default

2. Double Quotes:
text in python must ne inside quotes. we can use either " double quotes or ' singlw quotes
e.g.,:
print("Hello")
print('Hi')

3. Print without a new line:

if we want to print multiple words on the same line, we can use the end parameter:
e.g.,: print("Hello", end="")
print("World")
O/p: HelloWorld

4. print Numbers:
.. we can use the print() function to display numbers.
however, unlike test, we don't put numbers inside quotes.
e.g.,: print(3)

.. we  can also do math inside the print function.
e.g.,: print(3+3)

5. Mix text and numbers
we can combine text and nubmers in one output by separating them with a comma(,)
e.g.,: print("I am", 35, "years old.")

> Python Comments
.. Comments can be used to explain python code
.. Commants can be used to make the code more readable
..Comments can be used to prevent execution when testing code.

<Create Comment>
e.g.,: #This is Comment

..comments can be palced at the end of line, and python will ignore the rest of the line.
..It can also be used to prevent python from executing code

<MultiLine Comments>
Since python will ignore string literals that ate not assigned to a variable, we can add a multiline string(triple quotes) in our code and place comment inside it.
e.g.,: """
This is 
a multiline
comment"""

As long as the string is not assigned to a variable, python will read the code, but then ignore it, and we have a multiline comment.
