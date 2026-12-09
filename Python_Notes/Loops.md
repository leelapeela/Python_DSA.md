Python Loops — Complete Notes
Beginner-friendly reference notes covering loop basics, syntax, examples, control statements, nested loops, iteration tools, common patterns, complexity, mistakes, and practice questions.
1. What Is a Loop?
A loop is a control structure that repeatedly executes a block of code. It reduces repetitive statements and helps process collections of data.

Without a loop:
print("Hello")
print("Hello")
print("Hello")
Using a loop:
for i in range(3):
    print("Hello")
Why use loops?
- Repeat instructions efficiently.
- Process items in a collection.
- Perform calculations.
- Search, count, filter, and transform data.
- Automate repetitive tasks.
2. Types of Loops in Python
Python has two main loops:
Loop	Purpose
for	Iterates over items in an iterable.
while	Repeats while a condition is True.


A nested loop is a loop inside another loop.
3. The for Loop
A for loop executes once for each item in an iterable, such as a string, list, tuple, set, dictionary, or range.
Syntax
for variable in iterable:
    statements
- for: starts the loop.
- variable: receives each item.
- in: connects the variable and iterable.
- iterable: object that supplies items.
- Indented statements: loop body.
Examples
List
fruits = ["apple", "banana", "cherry"]
for fruit in fruits:
    print(fruit)
Output:
apple
banana
cherry
String
for character in "Python":
    print(character)
Tuple
numbers = (10, 20, 30)
for number in numbers:
    print(number)
Set
colors = {"red", "green", "blue"}
for color in colors:
    print(color)
Note: Sets are unordered; do not rely on a particular iteration order.

Dictionary
student = {"name": "Leela", "age": 20, "course": "CSE"}

for key in student:
    print(key)              # Iterates over keys by default

for value in student.values():
    print(value)            # Iterates over values

for key, value in student.items():
    print(key, value)       # Iterates over key-value pairs
4. The range() Function
range() represents an immutable sequence of integers. It is commonly used to control how many times a for loop runs.
Three forms
A. range(stop) — starts at 0 and stops before stop.
for i in range(5):
    print(i)
Output: 0 1 2 3 4

B. range(start, stop) — starts at start, stops before stop.
for i in range(2, 7):
    print(i)
Output: 2 3 4 5 6

C. range(start, stop, step) — increments or decrements by step.
for i in range(1, 10, 2):
    print(i)
Output: 1 3 5 7 9
Counting backwards
for i in range(5, 0, -1):
    print(i)
Output: 5 4 3 2 1
Important points
- start is included; stop is excluded.
- Default start is 0.
- Default step is 1.
- step cannot be 0.
- A negative step counts backwards.
- range() does not create a list of all values in advance.
- Convert it to a list using list(range(...)) if needed.
print(list(range(1, 6)))
# [1, 2, 3, 4, 5]
5. Common for Loop Programs
Print 1 to 10
for i in range(1, 11):
    print(i)
Even numbers from 1 to 20
for i in range(2, 21, 2):
    print(i)
Odd numbers from 1 to 20
for i in range(1, 21, 2):
    print(i)
Sum of first n natural numbers
n = 5
total = 0

for i in range(1, n + 1):
    total += i

print(total)       # 15
Factorial
n = 5
factorial = 1

for i in range(1, n + 1):
    factorial *= i

print(factorial)   # 120
6. The while Loop
A while loop repeatedly executes its body as long as its condition evaluates to True. It is useful when the number of repetitions depends on a condition and is not known beforehand.
Syntax
while condition:
    statements
How it works
1. Python checks the condition.
2. If it is True, the loop body executes.
3. The condition is checked again.
4. The loop continues while the condition is True.
5. When it becomes False, the loop ends.
Examples
Print 1 to 5
i = 1
while i <= 5:
    print(i)
    i += 1
Print 5 to 1
i = 5
while i >= 1:
    print(i)
    i -= 1
Sum of first n natural numbers
n = 5
i = 1
total = 0

while i <= n:
    total += i
    i += 1

print(total)       # 15
Count digits
number = 12345
count = 0

while number > 0:
    count += 1
    number //= 10

print(count)       # 5
For zero and negative integers, handle the special case:
number = -12345
number = abs(number)

if number == 0:
    count = 1
else:
    count = 0
    while number > 0:
        count += 1
        number //= 10

print(count)
7. for vs while
for loop	while loop
Iterates over an iterable.	Repeats while a condition is true.
Common for collections and known sequences.	Common when repetition depends on a condition.
Iteration advances to the next item automatically.	The programmer usually updates variables used in the condition.
Often concise for sequence traversal.	Requires careful condition and update logic.


Both can perform the same task:
# for
for i in range(1, 6):
    print(i)

# while
i = 1
while i <= 5:
    print(i)
    i += 1
8. Loop Control Statements
Python has three commonly used loop control statements: break, continue, and pass.
A. break
Immediately terminates the nearest enclosing loop. Execution continues after that loop.
for i in range(1, 6):
    if i == 4:
        break
    print(i)
Output: 1 2 3

It also works in a while loop:
i = 1
while i <= 5:
    if i == 4:
        break
    print(i)
    i += 1
B. continue
Skips the remaining statements in the current iteration and proceeds to the next iteration.
for i in range(1, 6):
    if i == 3:
        continue
    print(i)
Output: 1 2 4 5

Print only odd numbers:
for i in range(1, 11):
    if i % 2 == 0:
        continue
    print(i)
C. pass
Does nothing. It is a placeholder when Python syntax requires a statement but no action is needed yet.
for i in range(5):
    pass

print("Loop completed")
Difference
Statement	Meaning
break	Exits the nearest enclosing loop.
continue	Skips the rest of the current iteration.
pass	Does nothing; acts as a placeholder.


9. The else Clause in Loops
Both for and while loops can have an else clause. The else block executes when the loop finishes normally, not when it is terminated by break.

With for:
for i in range(1, 4):
    print(i)
else:
    print("Loop completed")
With while:
i = 1
while i <= 3:
    print(i)
    i += 1
else:
    print("Loop completed")
When break occurs, else is skipped:
for i in range(1, 6):
    if i == 3:
        break
    print(i)
else:
    print("Loop completed")
Useful example: search
numbers = [10, 20, 30, 40]
target = 30

for number in numbers:
    if number == target:
        print("Element found")
        break
else:
    print("Element not found")
The else block runs only if the loop completes without executing break.
10. Nested Loops
A nested loop is a loop placed inside another loop. The inner loop completes all its iterations for each iteration of the outer loop.
Syntax
for outer in outer_iterable:
    for inner in inner_iterable:
        statements
Example
for i in range(1, 4):
    for j in range(1, 3):
        print(i, j)
Output:
1 1
1 2
2 1
2 2
3 1
3 2
Nested while loops
i = 1
while i <= 3:
    j = 1
    while j <= 2:
        print(i, j)
        j += 1
    i += 1
Star pattern
for i in range(1, 5):
    for j in range(i):
        print("*", end=" ")
    print()
Output:
*
* *
* * *
* * * *
Number pattern
for i in range(1, 5):
    for j in range(1, i + 1):
        print(j, end=" ")
    print()
Output:
1
1 2
1 2 3
1 2 3 4
If an outer loop runs m times and an inner loop runs n times for every outer iteration, the inner body runs m × n times.
11. enumerate()
enumerate() provides both the index and value while iterating.

Syntax: enumerate(iterable, start=0)
fruits = ["apple", "banana", "cherry"]

for index, fruit in enumerate(fruits):
    print(index, fruit)
Output:
0 apple
1 banana
2 cherry
Start indexing from 1:
for index, fruit in enumerate(fruits, start=1):
    print(index, fruit)
Use enumerate() instead of manually maintaining a counter when both index and value are needed.
12. zip()
zip() combines corresponding items from two or more iterables.
names = ["Leela", "Anu", "Ravi"]
marks = [90, 85, 88]

for name, mark in zip(names, marks):
    print(name, mark)
By default, zip() stops when the shortest iterable is exhausted.
13. Reverse Iteration
reversed() returns an iterator that visits items in reverse order for supported sequences. It does not modify the original sequence.
numbers = [10, 20, 30, 40]

for number in reversed(numbers):
    print(number)
A range() can also count backwards:
for i in range(5, 0, -1):
    print(i)
14. Iterating with Indexes
Use range(len(list)) when you need to access items by index.
numbers = [10, 20, 30, 40]

for i in range(len(numbers)):
    print(numbers[i])
For simply reading values, direct iteration is usually clearer:
for number in numbers:
    print(number)
15. Iterables, Iterators, iter() and next()
- Iterable: An object that can provide an iterator, such as a list, tuple, string, or range.
- Iterator: An object that produces values one at a time.
- iter(): obtains an iterator from an iterable.
- next(): obtains the next value from an iterator.
numbers = [10, 20, 30]
iterator = iter(numbers)

print(next(iterator))   # 10
print(next(iterator))   # 20
print(next(iterator))   # 30
When no values remain, next() raises StopIteration. A default value can be supplied:
iterator = iter([10])
print(next(iterator, "No more items"))  # 10
print(next(iterator, "No more items"))  # No more items
A for loop uses the iterator protocol internally and stops automatically when the iterator is exhausted.
16. while True and Infinite Loops
while True creates a loop that continues until it is explicitly terminated, commonly with break.
while True:
    command = input("Enter a command: ")
    if command == "quit":
        break
    print("You entered:", command)
An infinite loop never reaches a terminating condition.

Accidental infinite loop:
i = 1
while i <= 5:
    print(i)       # i is never updated
Correct:
i = 1
while i <= 5:
    print(i)
    i += 1
Avoid accidental infinite loops by checking initialization, condition, and updates. Ensure exit conditions in loops that use while True.
17. Comprehensions and Generator Expressions
Comprehensions provide concise ways to create collections by iterating over an iterable.

List comprehension
squares = [x * x for x in range(1, 6)]
print(squares)     # [1, 4, 9, 16, 25]
List comprehension with condition
evens = [x for x in range(1, 11) if x % 2 == 0]
print(evens)       # [2, 4, 6, 8, 10]
Set comprehension
squares = {x * x for x in range(1, 6)}
Dictionary comprehension
squares = {x: x * x for x in range(1, 6)}
Generator expression
squares = (x * x for x in range(1, 6))
for value in squares:
    print(value)
A generator expression produces values lazily, one at a time, instead of building the entire collection immediately.
18. map() and filter()
These built-in functions are alternatives to some loop-based transformations and filtering tasks.

map() applies a function to each item and returns an iterator.
numbers = [1, 2, 3, 4]
squares = map(lambda x: x * x, numbers)
print(list(squares))     # [1, 4, 9, 16]
filter() keeps items for which the function returns True.
numbers = [1, 2, 3, 4, 5, 6]
evens = filter(lambda x: x % 2 == 0, numbers)
print(list(evens))       # [2, 4, 6]
Ordinary for loops are often easier for beginners to read and debug.
19. Common Loop Patterns
A. Counting
count = 0
for item in [10, 20, 30, 40]:
    count += 1
print(count)             # 4
B. Accumulation / sum
numbers = [10, 20, 30, 40]
total = 0
for number in numbers:
    total += number
print(total)             # 100
C. Maximum
numbers = [12, 45, 7, 89, 23]
maximum = numbers[0]
for number in numbers:
    if number > maximum:
        maximum = number
print(maximum)           # 89
D. Minimum
numbers = [12, 45, 7, 89, 23]
minimum = numbers[0]
for number in numbers:
    if number < minimum:
        minimum = number
print(minimum)           # 7
These maximum/minimum examples assume the list is non-empty.

E. Search
numbers = [10, 20, 30, 40]
target = 30
found = False

for number in numbers:
    if number == target:
        found = True
        break

print(found)             # True
F. Count even and odd values
numbers = [1, 2, 3, 4, 5, 6]
even_count = 0
odd_count = 0

for number in numbers:
    if number % 2 == 0:
        even_count += 1
    else:
        odd_count += 1

print("Even:", even_count)
print("Odd:", odd_count)
G. Reverse a number
number = 1234
reverse = 0

while number > 0:
    digit = number % 10
    reverse = reverse * 10 + digit
    number //= 10

print(reverse)           # 4321
20. Two-Dimensional Lists
Nested loops can visit each item in a matrix (a list of lists).
matrix = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
]

for row in matrix:
    for element in row:
        print(element, end=" ")
    print()
Output:
1 2 3
4 5 6
7 8 9
Using indexes:
for i in range(len(matrix)):
    for j in range(len(matrix[i])):
        print(matrix[i][j], end=" ")
    print()
21. Loop Time Complexity
Time complexity describes how the number of operations grows with input size.
Pattern	Typical complexity
One loop over n items	O(n)
Two nested loops, each over n items	O(n²)
Three nested loops, each over n items	O(n³)
Repeatedly doubling or halving a value	Often O(log n)
Two separate loops over n items	O(n) + O(n) = O(n)


Single loop — O(n)
for i in range(n):
    print(i)
Nested loop — O(n²)
for i in range(n):
    for j in range(n):
        print(i, j)
Logarithmic loop — O(log n)
i = 1
while i < n:
    print(i)
    i *= 2
These are typical patterns; actual complexity depends on loop bounds and the work inside the loop.
22. Common Mistakes
1. Forgetting to update a while loop variable
Incorrect:
i = 1
while i <= 5:
    print(i)
Correct:
i = 1
while i <= 5:
    print(i)
    i += 1
2. Forgetting that range() excludes the stop value
for i in range(1, 5):    # 1, 2, 3, 4
    print(i)

for i in range(1, 6):    # 1, 2, 3, 4, 5
    print(i)
3. Incorrect indentation
The loop body must be indented consistently.
for i in range(3):
    print(i)
4. Using continue before updating a while variable
Problem:
i = 1
while i <= 5:
    if i == 3:
        continue
    print(i)
    i += 1
When i is 3, the update is skipped and the loop never progresses. Correct:
i = 1
while i <= 5:
    if i == 3:
        i += 1
        continue
    print(i)
    i += 1
5. Modifying a list while iterating over it
Changing a list's size during iteration can skip items. Iterate over a copy or build a new list:
numbers = [1, 2, 3, 4, 5]
numbers = [number for number in numbers if number % 2 != 0]
print(numbers)           # [1, 3, 5]