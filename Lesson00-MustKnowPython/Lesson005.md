## Python Modules, Packages and Imports

Understanding how Python code is organized is important. In real-world projects, especially FastAPI and RAG applications, we won't write everything in one Python file.


### module

A module is simply a Python file (.py) containing reusable Python code.

For example, a Python file called math_utils.py.

```
def add(a, b):
    return a + b

def subtract(a, b):
    return a - b

PI = 3.14159
```

This file is a Python module.

We can reuse its functions and variables in another Python file.

#### How to use a module?