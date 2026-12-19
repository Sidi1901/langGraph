# Lesson 1 — Python Fundamentals

This lesson covers the fundamentals of Python and builds the foundation for AI Engineering.

## Topics Covered

1. Variables
2. Data Types
3. Input, Output, and Type Conversion
4. Operators
5. Control Flow
6. Loops
7. Functions

---

## 1. Variables

Variables are used to store data in Python.

```python
name = "Sid"
age = 25
salary = 50000.50
is_active = True
```

### Multiple Assignment

```python
x, y, z = 10, 20, 30
```

### Dynamic Typing

Python is dynamically typed. A variable can hold values of different data types.

```python
x = 10
x = "hello"
```

---

## 2. Data Types

| Data Type | Example |
|---|---|
| `int` | `10` |
| `float` | `10.5` |
| `str` | `"Hello"` |
| `bool` | `True`, `False` |
| `NoneType` | `None` |

### Example

```python
name = "Sid"
age = 25
salary = 50000.50
is_active = True
```

### Checking Data Types

Use the `type()` function to check the data type of a variable.

```python
print(type(age))  # <class 'int'>
print(type(name)) # <class 'str'>
```

---

## 3. Input, Output, and Type Conversion

### 3.1 Output — `print()`

Used to display data on the screen.

```python
print("Hello World")
```

### 3.2 Input — `input()`

Used to take input from the user.

```python
name = input("Enter your name: ")
print(name)
```

**Important:** The `input()` function always returns a string (`str`).

```python
num = input("Increment by 1 |  your number: ")
print(num + 1) # Error - num is of type string.
```

### 3.3 Type Conversion

**String → Integer**

```python
age = int(input("Enter age: "))
```

**String → Float**

```python
salary = float(input("Enter salary: "))
```

**Integer → String**

```python
age = 25
text = str(age)
```

---

## 4. Operators

### 4.1 Arithmetic Operators

```python
a = 10
b = 3

print(a + b)   # 13 - Addition
print(a - b)   # 7 - Subtraction
print(a * b)   # 30 - Multiplication
print(a / b)   # 3.333... - Division
print(a // b)  # 3 - Floor Division
print(a % b)   # 1 - Modulo (remainder)
print(a ** b)  # 1000 - Exponentiation
```

### 4.2 Comparison Operators

Comparison operators return either `True` or `False`.

```python
a = 10
b = 20

print(a == b)  # Equal to
print(a != b)  # Not equal to
print(a > b)   # Greater than
print(a < b)   # Less than
print(a >= b)  # Greater than or equal to
print(a <= b)  # Less than or equal to
```

### 4.3 Logical Operators

**`and`** — Both conditions must be `True`.

```python
age = 25
print(age > 18 and age < 60)
```

**`or`** — At least one condition must be `True`.

```python
print(10 > 5 or 10 < 3)
```

**`not`** — Reverses the Boolean result.

```python
is_admin = True
print(not is_admin)  # False
```

### 4.4 Membership Operators

**`in`** — Checks whether a value exists in a collection.

```python
servers = ["rhel8", "rhel9", "ubuntu"]
print("rhel9" in servers)  # True
```

**`not in`** — Checks whether a value does not exist in a collection.

```python
servers = ["rhel8", "rhel9"]
print("windows" not in servers)  # True
```

---

## 5. Control Flow

### 5.1 `if`

Executes code only when a condition is `True`.

```python
age = 20

if age >= 18:
    print("Adult")
```

### 5.2 `if-else`

```python
age = 15

if age >= 18:
    print("Adult")
else:
    print("Minor")
```

### 5.3 `if-elif-else`

```python
score = 85

if score >= 90:
    print("Grade A")
elif score >= 80:
    print("Grade B")
elif score >= 70:
    print("Grade C")
else:
    print("Grade D")
```

### 5.4 Ternary Operator (One-Line If-Else)

```python
age = 20
result = "Adult" if age >= 18 else "Minor"
```

---

## 6. Loops

### 6.1 `for` Loop

Used to iterate over a collection such as a list.

```python
servers = ["rhel8", "rhel9", "ubuntu"]

for server in servers:
    print(server)
```

### 6.2 `range()`

The `range()` function generates a sequence of numbers.

```python
for i in range(5):
    print(i)
```

Output: `0, 1, 2, 3, 4`

**`range(start, stop)`** — Stop value is excluded.

```python
range(2, 6)  # 2, 3, 4, 5
```

**`range(start, stop, step)`** — Step defines the increment.

```python
for i in range(0, 10, 2):
    print(i)  # 0, 2, 4, 6, 8
```

### 6.3 `while` Loop

Executes while a condition remains `True`.

```python
count = 1

while count <= 5:
    print(count)
    count += 1
```

### 6.4 `break`

Immediately terminates the loop.

```python
for i in range(10):
    if i == 5:
        break
    print(i)
```

### 6.5 `continue`

Skips the current iteration.

```python
for i in range(5):
    if i == 2:
        continue
    print(i)
```

### 6.6 `pass`

A placeholder statement that does nothing.

```python
for i in range(5):
    if i == 2:
        pass
    print(i)
```

---

## 7. Functions

Functions are reusable blocks of code designed to perform specific tasks.

### 7.1 Defining a Function

```python
def greet():
    print("Hello")

greet()
```

### 7.2 Functions with Arguments and Return Values

```python
def add(a, b):
    return a + b

result = add(10, 20)
print(result)  # 30
```

### 7.3 Default Arguments

```python
def greet(name="Guest"):
    print(f"Hello {name}")

greet()       # Hello Guest
greet("Sid")  # Hello Sid
```

### 7.4 `*args`

Accepts multiple positional arguments. Arguments are collected into a tuple.

Note : Tuples, List, Dictionary and Set will be covered later.

```python
def add(*args):
    print(args)

add(10, 20, 30)
# Output: (10, 20, 30)
```

### 7.5 `**kwargs`

Accepts multiple keyword arguments. Arguments are collected into a dictionary.

```python
def create_user(**kwargs):
    print(kwargs)

create_user(name="Sid", age=25)
# Output: {'name': 'Sid', 'age': 25}
```

### 7.6 Type Hints (Important for AI Engineering)

Type hints specify expected data types for function arguments and return values.

```python
def add(a: int, b: int) -> int:
    return a + b
```

This tells developers, editors, and static analysis tools:

- `a` is expected to be an integer.
- `b` is expected to be an integer.
- The function is expected to return an integer.

**Note:** Python does not automatically enforce type hints at runtime. They provide guidance and support static type checking.

---

## End of Lesson 1

**Next step:** Practice these fundamentals with small Python coding exercises before moving to the next lesson.