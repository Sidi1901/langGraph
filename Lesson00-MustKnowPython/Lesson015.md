Object Oriented Programming

OOP stands for Object-Oriented Programming.

It's a programming approach where we organize code around objects rather than just functions.

## Topics Covered

- Class and Object
- __init__() and self
- Instance Variables vs Class Variables
- Instance Methods vs Class Methods vs Static Methods
- Inheritance
- Polymorphism
- Encapsulation
- Abstraction


## Class and Object

### Class

A class is a blueprint for creating objects.

```
class Employee:
    pass
```

class is the Python keyword.
Employee is the class name.

### Object 

An object is an instance of a class.

```
class Employee:
    pass


employee1 = Employee()
employee2 = Employee()
```

employee1 is an object.
employee2 is another object.

### Attributes

We can assign properties to objects.

```
class Employee:
    pass


employee1 = Employee()

employee1.name = "John"
employee1.department = "Engineering"

employee2 = Employee()

employee2.name = "Sarah"
employee2.department = "HR"

print(employee1.name)
print(employee2.name)
```

### Method

A method is a function defined inside a class.

```
class Employee:

    def display_details(self):
        print("Employee details")


employee1 = Employee()

employee1.display_details()
```
display_details() is a method

**Now let's understand two important concepts: __init__() and self.**
 
## __init__() and self

### __init__()

__init__() is a special method in Python classes.
It is automatically called when a new object is initialized.


Consider this example:

```
class Employee:
    pass

employee1 = Employee()
employee1.name = "John"
employee1.department = "Engineering"

employee2 = Employee()
employee2.name = "Sarah"
employee2.department = "HR"
```

Every time we create an employee, we manually assign their attributes.

Wouldn't it be better if we could pass the employee details when creating the object?

hat's exactly what __init__() helps us do.

Here,

```
class Employee:

    def __init__(self, name, department):
        self.name = name
        self.department = department


employee1 = Employee("John", "Engineering")
employee2 = Employee("Sarah", "HR")

print(employee1.name)
print(employee2.name)
```

__init__ is the initialization method.
self refers to the current object.
name and department are parameters.

**What exactly is self?**

### self

self refers to the current instance (object) of the class.

The same __init__() method is used, but self refers to a different object each time.

In this example,

```
class Employee:

    def __init__(self, name):
        name = name


employee1 = Employee("John")
```
This doesn't create an instance attribute.

Self is needed

```
self.name = name
```

Do we always need to write self?
Yes, for normal instance methods, Python expects the instance as the first parameter.

```
class Employee:

    def __init__(self, name):
        self.name = name

    def display(self):
        print(self.name)


employee1 = Employee("John")

employee1.display()
```

Python automatically passes employee1 as the first argument.

### __init__() vs constructor

Technically, Python separates object creation and initialization:

Python uses two special methods:

- __new__() creates the object.
- __init__() initializes the already-created object.

__new__() is automatically called when you instantiate a class.

## Instance Variables vs Class Variables

### Instance Variables

Instance variables belong to individual objects.
self.name is an instance variable.

### Class Variables

Class variables belong to the class itself and are shared by its instances.

```
class Employee:

    company = "OpenAI"  # Class variable

    def __init__(self, name):
        self.name = name


employee1 = Employee("John")
employee2 = Employee("Sarah")

print(employee1.company)
print(employee2.company)
```

It's declared directly inside the class, outside __init__().
What happens when we change a class variable?
We changed the class variable, so all objects see the updated value.We changed the class variable, so both objects see the updated value.

### Attribute shadowing

when an attribute at a more specific or inner scope—such as an instance—has the same name as an attribute at a broader or outer scope—such as a class—and hides it during attribute lookup.

When you access obj.attr, Python generally checks obj.__dict__ before looking up type(obj).__dict__ and parent classes along the MRO. Assigning obj.attr = value writes to the instance rather than mutating the class attribute.

```
class Service:
    retries = 3  # Class attribute

s1 = Service()
s2 = Service()

s1.retries = 1  # Shadows Service.retries on s1 only

print(s1.retries)       # 1  (from s1.__dict__)
print(s2.retries)       # 3  (falls back to Service.retries)
print(Service.retries)  # 3  (unchanged)

del s1.retries          # Removes s1's own 'retries' entry
print(s1.retries)       # 3  (falls back to Service.retries again)
```

Note : Mutating a shared mutable class attribute in place (like self.tags.append("x") on a class list tags = []) modifies the shared object on the class itself rather than shadowing it on the instance.


## Instance Methods vs Class Methods vs Static Methods

### Instance Methods

An instance method operates on an individual object.
It takes self as its first parameter.

### Class Methods

A class method operates on the class itself rather than an individual object.
It takes cls as its first parameter. cls refers to the class itself.
We use the @classmethod decorator.

You can call class methods using either the class or an instance, but calling them through the class is generally clearer.

```
class Employee:

    company = "OpenAI"

    @classmethod
    def change_company(cls, new_company):
        cls.company = new_company


Employee.change_company("Google")

print(Employee.company)
```

One common use case is creating alternative ways to initialize objects.

```
class Employee:

    def __init__(self, name, salary):
        self.name = name
        self.salary = salary

    @classmethod
    def from_string(cls, employee_data):
        name, salary = employee_data.split(",")
        return cls(name, int(salary))


employee = Employee.from_string("John,50000")

print(employee.name)
print(employee.salary)
```

### Static Methods

A static method belongs to a class's namespace, but it doesn't automatically receive either the object (self) or the class (cls).

We use the @staticmethod decorator.

```
class Employee:

    @staticmethod
    def is_valid_salary(salary):
        return salary > 0


print(Employee.is_valid_salary(50000))
print(Employee.is_valid_salary(-100))
```

When a function is logically related to a class but doesn't need access to its object or class state.

Three questions help you decide which method to use:
1. Does the method need individual object data? → Instance method.
2. Does the method need class-level data or need to construct instances? → Class method.
3. Does the method need neither? → Static method (if logically related to the class).

## Inheritance

Inheritance is one of the four fundamental principles of Object-Oriented Programming.
Inheritance allows one class to reuse the properties and methods of another class.

Parent class: The class whose properties and methods are inherited.
Child class: The class that inherits from the parent.

Main benefit: Code reusability and maintainability.

Inheritance doesn't mean child classes can only use parent functionality. They can also define their own attributes and methods.



### Basic Inheritance

```
class Employee:
    def __init__(self, name, employee_id):
        self.name = name
        self.employee_id = employee_id

    def display_details(self):
        print(self.name)
        print(self.employee_id)

class Developer(Employee):
    pass

dev = Developer("John", 101)
dev.display_details()
```

### Method Overriding

Method overriding means a child class provides its own implementation of a method already defined in the parent class.

The child implementation takes precedence when you call the method on a child object. This is called method overriding.

```
class Employee:

    def work(self):
        print("Employee is working")


class Developer(Employee):

    def work(self):
        print("Developer is writing code")


class Tester(Employee):

    def work(self):
        print("Tester is testing software")


dev = Developer()
tester = Tester()

dev.work()
tester.work()
```

### super()

```
class Employee:

    def __init__(self, name, employee_id):
        self.name = name
        self.employee_id = employee_id


class Developer(Employee):

    def __init__(self, name, employee_id, programming_language):

        super().__init__(name, employee_id)

        self.programming_language = programming_language


dev = Developer("John", 101, "Python")

print(dev.name)
print(dev.employee_id)
print(dev.programming_language)
```

calls the next implementation of __init__() in the **method resolution order (MRO)**.

### Types of Inheritance in Python

Single Inheritance
Multiple Inheritance
Multilevel Inheritance
Hierarchical Inheritance
Hybrid Inheritance


Note : Inheritance represents an is-a relationship. Composition represents a has-a relationship.

## Polymorphism

Polymorphism means "many forms."

```
class Employee:

    def work(self):
        print("Employee is working")


class Developer(Employee):

    def work(self):
        print("Developer is writing code")


class Tester(Employee):

    def work(self):
        print("Tester is testing software")


employees = [
    Developer(),
    Tester(),
    Employee()
]

for employee in employees:
    employee.work() 

# Developer is writing code
# Tester is testing software
# Employee is working
```

Python calls the appropriate work() implementation depending on the actual object.

Polymorphism without inheritance - Python doesn't always require inheritance to achieve polymorphism. This is related to a Python concept ***called Duck Typing.***

"If it walks like a duck and quacks like a duck, treat it like a duck." Python cares about what an object can do rather than strictly what type it belongs to.

### Operator Overloading

Python also supports polymorphic behaviour through operators.


```
class Document:

    def __init__(self, pages):
        self.pages = pages

    def __add__(self, other):
        return self.pages + other.pages


doc1 = Document(10)
doc2 = Document(20)

print(doc1 + doc2)
```
Here, __add__() defines what happens when we use + between two Document objects.

This is called operator overloading.

### dunder

A special method (also called a dunder method, short for double underscore—like __init__, __new__, __str__, or __len__) is a built-in method in Python with leading and trailing double underscores that lets your custom classes hook into Python's language syntax and built-in operations.

Python's data model maps operations and built-in functions to specific special method names. When you define a special method on a class, your objects behave like native Python types.

```
class Cart:
    def __init__(self, items):
        self.items = list(items)

    def __len__(self):
        return len(self.items)

    def __str__(self):
        return f"Cart with {len(self)} item(s)"

    def __add__(self, other):
        return Cart(self.items + other.items)


c1 = Cart(["book"])
c2 = Cart(["pen", "notebook"])

print(len(c1))       # 1        -> calls c1.__len__()
print(str(c1))       # Cart with 1 item(s) -> calls c1.__str__()
combined = c1 + c2
print(len(combined)) # 3        -> calls c1.__add__(c2)
```

## Encapsulation

Encapsulation means combining data and the methods that operate on that data inside a class, while controlling how that data is accessed or modified.

### Access Modifiers

Python handles these differently. It primarily uses naming conventions and name mangling rather than strict access restrictions.

#### Public attributes
Public attributes can be accessed from anywhere.

```
class Employee:

    def __init__(self, name):
        self.name = name


employee = Employee("John")

print(employee.name) # John

employee.name = "Sarah"

print(employee.name) # Sarah
```
Here, name is public.

#### Protected attributes (_variable)

A single underscore indicates that an attribute is intended for internal use.

```
class Employee:

    def __init__(self, name, salary):
        self.name = name
        self._salary = salary


employee = Employee("John", 50000)

print(employee._salary) # 50000
```

This still works! Python does not prevent you from accessing _salary. The underscore is a convention telling developers: "Please treat this as an internal implementation detail."

#### rivate attributes (__variable)

A double underscore triggers a mechanism called name mangling.

```
class Employee:

    def __init__(self, name, salary):
        self.name = name
        self.__salary = salary


employee = Employee("John", 50000)

print(employee.__salary) # AttributeError
```

Python internally changes the attribute name to something similar to: _Employee__salary

You can technically still access it:

```
print(employee._Employee__salary) # 50000
```

But you generally shouldn't

Double underscore does not provide true security or strict privacy. It mainly prevents accidental access and naming conflicts.

### Getters and Setters
In traditional OOP, getters and setters are methods used to read and modify private attributes.

But Python provides a more elegant way to implement this 
@property

### @property
@property allows you to access a method like an attribute.

```
class Employee:

    def __init__(self, salary):
        self.__salary = salary

    @property
    def salary(self):
        return self.__salary


employee = Employee(50000)

print(employee.salary)
```

Adding a setter

```
class Employee:

    def __init__(self, salary):
        self.__salary = salary

    @property
    def salary(self):
        return self.__salary

    @salary.setter
    def salary(self, value):

        if value <= 0:
            raise ValueError("Salary must be positive")

        self.__salary = value


employee = Employee(50000) # 50000

print(employee.salary)

employee.salary = 60000

print(employee.salary)  60000
```

Notice how natural the syntax looks. But internally, Python calls the setter method.

## Abstraction

Abstraction means hiding implementation details and exposing only the essential functionality.

Imagine you're driving a car. ou don't need to understand the internal engine combustion process to drive the car.

Python provides the abc module to implement abstraction. ABC stands for Abstract Base Class.

```
from abc import ABC, abstractmethod


class Payment(ABC):

    @abstractmethod
    def pay(self, amount):
        pass


class CreditCardPayment(Payment):

    def pay(self, amount):
        print(f"Paid {amount} using Credit Card")


class UpiPayment(Payment):

    def pay(self, amount):
        print(f"Paid {amount} using UPI")


class PaypalPayment(Payment):

    def pay(self, amount):
        print(f"Paid {amount} using PayPal")
```

ABC: Base class for defining abstract classes.
@abstractmethod: Marks a method that subclasses must implement.

** Note : You cannot instantiate an abstract class and he child classes must implement all inherited abstract methods before they can be instantiated. **

```
payment = Payment() # TypeError: Can't instantiate abstract class Payment
```
