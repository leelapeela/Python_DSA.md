# Object-Oriented Programming (OOP) in Python

## 1. Introduction to OOP

**OOP (Object-Oriented Programming)** is a programming approach based on the concept of **objects and classes**.

- It helps organize code into reusable components.
- It makes programs easier to maintain and understand.
- It supports code reusability through inheritance.
- It provides data security through encapsulation.

### Four Main Principles of OOP

1. Encapsulation
2. Inheritance
3. Polymorphism
4. Abstraction

---

## 2. Classes and Objects

### 2.1 Class

A **class** is a blueprint or template used to create objects.

It defines the attributes (data) and methods (functions) that its objects can have.

**Syntax:**

```python
class ClassName:
    # Attributes
    # Methods
    pass
```

### 2.2 Object

An **object** is an instance of a class.

Objects are created using the class name followed by parentheses.

**Example:**

```python
class Student:
    name = "Leela"
    age = 20

s1 = Student()

print(s1.name)
print(s1.age)
```

**Output:**

```text
Leela
20
```

Here:
- `Student` is a class.
- `s1` is an object.
- `name` and `age` are attributes.

---

## 3. The __init__() Method (Constructor)

The `__init__()` method is a special method that is automatically called when an object is created.

It is commonly used to initialize object attributes.

**Syntax:**

```python
class ClassName:
    def __init__(self, parameters):
        self.variable = parameters
```

**Example:**

```python
class Student:
    def __init__(self, name, age):
        self.name = name
        self.age = age

s1 = Student("Leela", 20)
s2 = Student("John", 21)

print(s1.name, s1.age)
print(s2.name, s2.age)
```

**Output:**

```text
Leela 20
John 21
```

**Important Points:**

- `__init__()` is automatically called when an object is created.
- It initializes the object's attributes.
- It can accept parameters.
- Python does not require a separate constructor declaration.

---

## 4. The self Keyword

`self` represents the current instance of a class.

It is used to access the attributes and methods belonging to that particular object.

**Example:**

```python
class Student:
    def __init__(self, name):
        self.name = name

    def display(self):
        print("Student Name:", self.name)

s1 = Student("Leela")
s1.display()
```

**Output:**

```text
Student Name: Leela
```

**Important Points:**

- `self` refers to the current object.
- It is the first parameter of regular instance methods.
- It allows each object to maintain its own data.
- `self` is a convention, not a reserved keyword.

---

## 5. Attributes and Methods

### 5.1 Attributes

Attributes are variables associated with a class or an object.

There are two main types:

**1. Instance Attributes**

- Belong to individual objects.
- Each object can have different values.
- Usually defined using `self`.

**Example:**

```python
class Student:
    def __init__(self, name):
        self.name = name

s1 = Student("Leela")
s2 = Student("John")

print(s1.name)
print(s2.name)
```

**Output:**

```text
Leela
John
```

**2. Class Attributes**

- Shared by all objects of a class.
- Defined inside the class but outside methods.

**Example:**

```python
class Student:
    college = "VIIT"

    def __init__(self, name):
        self.name = name

s1 = Student("Leela")
s2 = Student("John")

print(s1.college)
print(s2.college)
```

**Output:**

```text
VIIT
VIIT
```

### 5.2 Methods

Methods are functions defined inside a class.

There are three commonly used types:

**1. Instance Method**

- Works with individual object data.
- Takes `self` as its first parameter.

```python
class Student:
    def display(self):
        print("Hello Student")

s1 = Student()
s1.display()
```

**2. Class Method**

- Works with class-level data.
- Takes `cls` as its first parameter.
- Uses the `@classmethod` decorator.

```python
class Student:
    college = "VIIT"

    @classmethod
    def display(cls):
        print(cls.college)

Student.display()
```

**Output:**

```text
VIIT
```

**3. Static Method**

- Does not automatically receive `self` or `cls`.
- Does not depend on instance or class state.
- Uses the `@staticmethod` decorator.

```python
class Calculator:
    @staticmethod
    def add(a, b):
        return a + b

print(Calculator.add(10, 20))
```

**Output:**

```text
30
```

---

# 6. Four Main Principles of OOP

## 6.1 Encapsulation

**Encapsulation** is the process of combining data (attributes) and methods into a single unit (class).

It also controls how the data is accessed and modified.

### Access Modifiers in Python

Python uses naming conventions to indicate different levels of access.

**1. Public Members**

- Can be accessed from anywhere.
- No special prefix is required.

```python
class Student:
    def __init__(self):
        self.name = "Leela"

s1 = Student()
print(s1.name)
```

**2. Protected Members**

- Written with a single underscore (`_`).
- Intended for internal use and use by subclasses.
- Can still be accessed from outside the class.

```python
class Student:
    def __init__(self):
        self._marks = 90

s1 = Student()
print(s1._marks)
```

**3. Private Members**

- Written with a double underscore (`__`).
- Python applies name mangling to make accidental access harder.
- They are not strictly private.

```python
class Student:
    def __init__(self):
        self.__marks = 90

    def display(self):
        print(self.__marks)

s1 = Student()
s1.display()
```

**Output:**

```text
90
```

### Getters and Setters

Getters and setters are methods used to retrieve and update attribute values.

```python
class Student:
    def __init__(self, marks):
        self.__marks = marks

    def get_marks(self):
        return self.__marks

    def set_marks(self, marks):
        self.__marks = marks

s1 = Student(80)

print(s1.get_marks())

s1.set_marks(95)

print(s1.get_marks())
```

**Output:**

```text
80
95
```

---

## 6.2 Inheritance

**Inheritance** is a mechanism in which one class acquires the properties and methods of another class.

It helps achieve code reusability.

- **Parent Class:** The class whose properties are inherited.
- **Child Class:** The class that inherits properties from another class.

### Types of Inheritance

**1. Single Inheritance**

One child class inherits from one parent class.

```python
class Parent:
    def display(self):
        print("Parent Class")

class Child(Parent):
    def show(self):
        print("Child Class")

obj = Child()
obj.display()
obj.show()
```

**Output:**

```text
Parent Class
Child Class
```

**2. Multiple Inheritance**

One child class inherits from multiple parent classes.

```python
class Father:
    def father(self):
        print("Father Class")

class Mother:
    def mother(self):
        print("Mother Class")

class Child(Father, Mother):
    pass

obj = Child()
obj.father()
obj.mother()
```

**Output:**

```text
Father Class
Mother Class
```

**3. Multilevel Inheritance**

A class inherits from another child class, forming a chain.

```python
class Grandparent:
    def show1(self):
        print("Grandparent")

class Parent(Grandparent):
    def show2(self):
        print("Parent")

class Child(Parent):
    def show3(self):
        print("Child")

obj = Child()

obj.show1()
obj.show2()
obj.show3()
```

**Output:**

```text
Grandparent
Parent
Child
```

**4. Hierarchical Inheritance**

Multiple child classes inherit from a single parent class.

```python
class Parent:
    def display(self):
        print("Parent Class")

class Child1(Parent):
    pass

class Child2(Parent):
    pass

obj1 = Child1()
obj2 = Child2()

obj1.display()
obj2.display()
```

**Output:**

```text
Parent Class
Parent Class
```

**5. Hybrid Inheritance**

A combination of two or more types of inheritance.

```python
class A:
    def show(self):
        print("Class A")

class B(A):
    pass

class C(A):
    pass

class D(B, C):
    pass

obj = D()
obj.show()
```

**Output:**

```text
Class A
```

### super() Function

The `super()` function is used to call methods from the parent class.

It is commonly used to call the parent class constructor.

**Example:**

```python
class Parent:
    def __init__(self):
        print("Parent Constructor")

class Child(Parent):
    def __init__(self):
        super().__init__()
        print("Child Constructor")

obj = Child()
```

**Output:**

```text
Parent Constructor
Child Constructor
```

---

## 6.3 Polymorphism

**Polymorphism** means "many forms".

It allows the same method name or interface to behave differently depending on the object or data.

### 1. Method Overriding

When a child class provides its own implementation of a method already defined in the parent class, it is called method overriding.

```python
class Parent:
    def display(self):
        print("Parent Method")

class Child(Parent):
    def display(self):
        print("Child Method")

obj = Child()
obj.display()
```

**Output:**

```text
Child Method
```

### 2. Polymorphism Through Different Classes

Different classes can have methods with the same name but different implementations.

```python
class Dog:
    def sound(self):
        print("Bark")

class Cat:
    def sound(self):
        print("Meow")

d = Dog()
c = Cat()

d.sound()
c.sound()
```

**Output:**

```text
Bark
Meow
```

### 3. Method Overloading

Method overloading means defining multiple methods with the same name but different parameters.

Python does not support traditional method overloading based on parameter signatures.

However, similar behavior can be achieved using default arguments or variable-length arguments.

**Example using default arguments:**

```python
class Calculator:
    def add(self, a, b=0, c=0):
        return a + b + c

obj = Calculator()

print(obj.add(10))
print(obj.add(10, 20))
print(obj.add(10, 20, 30))
```

**Output:**

```text
10
30
60
```

---

## 6.4 Abstraction

**Abstraction** means hiding implementation details and showing only the essential features to the user.

Python supports abstraction using the `abc` module.

### Abstract Class

An abstract class is a class that contains one or more abstract methods.

An abstract method is declared using the `@abstractmethod` decorator.

**Example:**

```python
from abc import ABC, abstractmethod

class Animal(ABC):

    @abstractmethod
    def sound(self):
        pass

class Dog(Animal):
    def sound(self):
        print("Bark")

obj = Dog()
obj.sound()
```

**Output:**

```text
Bark
```

**Important Points:**

- Abstract classes cannot be instantiated directly.
- Abstract methods must be implemented by concrete subclasses.
- The `ABC` class is used as the base class.
- The `@abstractmethod` decorator declares an abstract method.

---

## 7. Method Overriding vs Method Overloading

| Method Overriding | Method Overloading |
|---|---|
| Occurs in inheritance. | Traditionally uses the same method name with different parameters. |
| Child class redefines a parent method. | Multiple implementations are defined for different parameter lists. |
| Supported in Python. | Not directly supported in the traditional form. |

---

## 8. Important Special Methods (Dunder Methods)

Special methods are methods with double underscores before and after their names.

They are also called **magic methods** or **dunder methods**.

| Method | Description |
|---|---|
| `__init__()` | Initializes an object. |
| `__str__()` | Returns a readable string representation. |
| `__len__()` | Defines behavior for `len()`. |
| `__add__()` | Defines behavior for the `+` operator. |
| `__eq__()` | Defines behavior for the `==` operator. |
| `__del__()` | Called when an object is finalized. |

### Example: __str__()

```python
class Student:
    def __init__(self, name):
        self.name = name

    def __str__(self):
        return self.name

s1 = Student("Leela")

print(s1)
```

**Output:**

```text
Leela
```

---

## 9. Important OOP Terminology

| Term | Meaning |
|---|---|
| Class | Blueprint for creating objects. |
| Object | Instance of a class. |
| Attribute | Variable associated with a class or object. |
| Method | Function defined inside a class. |
| Constructor | Commonly refers to the `__init__()` initializer in Python. |
| self | Reference to the current instance. |
| Inheritance | Acquiring properties and methods from another class. |
| Encapsulation | Bundling data and methods together and controlling access. |
| Polymorphism | Same interface with different behaviors. |
| Abstraction | Hiding implementation details. |
| super() | Accesses methods through the parent class or method resolution order. |

---

## 10. Advantages of OOP

1. **Code Reusability:** Inheritance allows us to reuse existing code.
2. **Modularity:** Programs can be divided into separate classes.
3. **Maintainability:** Code becomes easier to modify and maintain.
4. **Data Protection:** Encapsulation helps control access to data.
5. **Flexibility:** Polymorphism allows different objects to use a common interface.
6. **Simplicity:** Abstraction hides unnecessary implementation details.

---

## 11. Quick Revision – Four Pillars of OOP

| Principle | Main Concept | Python Feature |
|---|---|---|
| Encapsulation | Bundling data and methods | Classes, private attributes |
| Inheritance | Reusing existing code | Parent and child classes |
| Polymorphism | Different behaviors through a common interface | Overriding |
| Abstraction | Hiding implementation details | ABC, abstractmethod |

---

**Remember:**

- Class = Blueprint
- Object = Instance of a class
- `__init__()` = Initializes object attributes
- `self` = Current instance
- Inheritance = Code reusability
- Encapsulation = Data and methods together
- Polymorphism = Many forms
- Abstraction = Hiding implementation details