## Functions

Functions are one of the most important concepts in Python. Almost every Python application, including FastAPI, LangChain, RAG pipelines and AI agents, relies heavily on functions.


index


Python uses the def keyword to define a function.

```
def greet():
    print("Hello, AI Engineer!")

# Calling the function
greet()  # Hello, AI Engineer!
```

### Parameters and arguments

A parameter is a variable defined in the function declaration.
An argument is the actual value passed when calling the function.

```
def process_document(document_name):
    print(f"Processing {document_name}")

process_document("employee.pdf")
process_document("policy.pdf")
```

- document_name is the parameter.
- "employee.pdf" is an argument.


### Return values
This is particularly important.
A function can return a result using return.

```
def calculate_embeddings(text):
    embedding = [0.12, 0.45, 0.78]
    return embedding

vector = calculate_embeddings("What is RAG?")

print(vector)
```

### Default arguments

```
def split_document(text, chunk_size=500):
    print(f"Splitting document into chunks of {chunk_size}")

split_document("Some document text") # Splitting document into chunks of 500
split_document("Some document text", 1000) # Splitting document into chunks of 1000
```

Important: Parameters with default values should generally come after parameters without defaults.

```
# Correct
def process_document(name, chunk_size=500):
    pass

# Incorrect
def process_document(chunk_size=500, name):
     pass  

```

#### Keyword arguments

You can pass arguments using parameter names.
Why is this useful?

Because you don't have to remember the exact order of arguments when calling the function.


python
```

def configure_model(model, temperature, max_tokens):
    print(model)
    print(temperature)
    print(max_tokens)

configure_model(
    model="gemini-3.8-flash",
    temperature=0.2,
    max_tokens=1000
)
```


### *args — Variable positional arguments

The * operator collects multiple positional arguments into a tuple.

```python
def calculate_total(*args):
    total = 0

    for number in args:
        total += number

    return total

print(calculate_total(10, 20, 30))
```

### **kwargs — Variable keyword arguments

**kwargs collects multiple keyword arguments into a dictionary.

Example:

```
def create_document(**kwargs):
    print(kwargs)

create_document(
    name="employee.pdf",
    chunk_size=500,
    status="processed"
)
```

Another example,

```
def initialize_llm(model, **kwargs):
    print("Model:", model)
    print("Configuration:", kwargs)

initialize_llm(
    "gemini-3.8-flash",
    temperature=0.2,
    max_tokens=1000,
    timeout=30
)
```

### Scope — Local vs Global variables

#### Local variable
A variable created inside a function.

```
def process():
    status = "completed"
    print(status)

process()

# print(status)  # NameError
```

#### Global variable

A variable declared outside a function.

```
model_name = "gemini-3.8-flash"

def get_model():
    print(model_name)

get_model()
```

You can modify a global variable using global, but avoid relying on this pattern in larger applications. Passing values through function parameters is usually cleaner.

### Lambda functions

A lambda is a small anonymous function.

Lambda functions are useful for short operations, particularly with functions such as sorted(), map() and filter().

lambda arguments: expression

```
# Simple arithmetic
square = lambda x: x ** 2
print(square(5))  # 25

# Multiple arguments
add = lambda a, b: a + b
print(add(3, 7))  # 10

# Conditional expression (ternary)
parity = lambda n: "even" if n % 2 == 0 else "odd"
print(parity(4))  # "even"
```

Another example

```
documents = [
    {"name": "doc1.pdf", "score": 0.75},
    {"name": "doc2.pdf", "score": 0.95},
    {"name": "doc3.pdf", "score": 0.85}
]

sorted_docs = sorted(
    documents,
    key=lambda doc: doc["score"],
    reverse=True
)

print(sorted_docs)
```

### Important: Functions are first-class objects

This is a slightly more advanced concept.

In Python, functions can be:
- Assigned to variables.
- Passed as arguments to other functions.
- Returned from other functions.

Exmaple:

```
def to_mp3(bitrate: int) -> str:
    return f"mp3:{bitrate}kbps"


def to_aac(bitrate: int) -> str:
    return f"aac:{bitrate}kbps"


# 1. Assigned to variables
encoder = to_mp3
print(encoder(320))  # "mp3:320kbps"


# 2. Passed as arguments to other functions
def run_job(job_fn, bitrate: int) -> str:
    return f"encoded -> {job_fn(bitrate)}"


print(run_job(to_aac, 192))  # "encoded -> aac:192kbps"


# 3. Returned from other functions (closure / factory)
def make_formatter(prefix: str):
    def format_name(name: str) -> str:
        return f"{prefix}_{name}"

    return format_name


tagger = make_formatter("track")
print(tagger("intro"))  # "track_intro"
```

Notice no parentheses when assigning, passing, or returning the function itself (to_mp3, not to_mp3()). Calling it with () executes it immediately.

Returning a function from another function is the foundation for closures and decorators (@app.get(...), middleware, retry wrappers).