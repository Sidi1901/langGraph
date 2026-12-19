# Lesson 2 — Python Collection Types

Python has four important built-in collection types:

1. List
2. Tuple
3. Set
4. Dictionary

---

## 1. Lists

A list is an **ordered, mutable collection** that allows duplicate values.

### Key Characteristics

- **Ordered:** Maintains insertion order.
- **Mutable:** Elements can be modified after creation.
- **Duplicates allowed:** Multiple elements can have the same value.
- **Supports indexing:** Elements can be accessed using their index.

### Example

```python
documents = ["employee.pdf", "policy.pdf", "employee.pdf"]

# Add an element at the end
documents.append("guide.pdf")

# Insert an element at a specific index
documents.insert(1, "new.pdf")

# Remove the first matching element
documents.remove("policy.pdf")

# Remove and return the last element
documents.pop()

# Sort the list
documents.sort()

print(documents[0])  # employee.pdf
print(len(documents))  # 3
```

### Useful List Methods

| Method | Description |
|---|---|
| `append()` | Adds an element at the end |
| `insert()` | Inserts an element at a specific index |
| `remove()` | Removes the first matching element |
| `pop()` | Removes and returns an element |
| `sort()` | Sorts the list in place |
| `reverse()` | Reverses the list in place |
| `index()` | Returns the index of an element |
| `count()` | Counts occurrences of an element |
| `clear()` | Removes all elements |

---

## 2. Tuples

A tuple is an **ordered, immutable collection**.

### Key Characteristics

- **Ordered:** Maintains insertion order.
- **Immutable:** Elements cannot be modified after creation.
- **Duplicates allowed:** Multiple elements can have the same value.
- **Supports indexing:** Elements can be accessed using their index.

### Example

```python
embedding_config = (
    "gemini-embedding-2",
    768,
    "cosine"
)

print(embedding_config[0])  # gemini-embedding-2
print(embedding_config[1])  # 768
print(embedding_config[2])  # cosine
```

Unlike lists, tuple elements cannot be modified after creation.

### Modifying a Tuple

The following operation will raise a `TypeError`:

```python
embedding_config[1] = 384
```

### When to Use Tuples?

Use tuples when you want to store a collection of values that should not be modified.

Examples:
- Configuration values
- Fixed coordinates
- Database connection settings
- Model configuration

---

## 3. Sets

A set is an **unordered collection of unique elements**.

### Key Characteristics

- **Unordered:** Does not support positional indexing.
- **Mutable:** Elements can be added or removed.
- **Unique elements:** Duplicate values are automatically removed.
- **No indexing:** Elements cannot be accessed using an index.

### Example

```python
document_types = {
    "pdf",
    "docx",
    "txt",
    "pdf"
}

print(document_types)
# {'pdf', 'docx', 'txt'}
```

Output contains only unique values because sets automatically remove duplicates.

### Set Operations

One of the most useful features of sets is their support for mathematical set operations.

```python
python_topics = {"variables", "loops", "functions"}
ai_topics = {"loops", "embeddings", "RAG"}

# Common elements between both sets
print(python_topics.intersection(ai_topics))
# {'loops'}

# All unique elements from both sets
print(python_topics.union(ai_topics))
# {'variables', 'loops', 'functions', 'embeddings', 'RAG'}

# Elements present in python_topics but not in ai_topics
print(python_topics.difference(ai_topics))
# {'variables', 'functions'}
```

### Useful Set Methods

| Method | Description |
|---|---|
| `add()` | Adds an element |
| `update()` | Adds multiple elements |
| `remove()` | Removes an element (raises KeyError if missing) |
| `discard()` | Removes an element without raising an error if missing |
| `pop()` | Removes and returns an arbitrary element |
| `clear()` | Removes all elements |
| `intersection()` | Returns common elements |
| `union()` | Returns all unique elements |
| `difference()` | Returns elements present in one set but not the other |

---

## 4. Dictionaries

A dictionary stores information in **key-value pairs**.

### Key Characteristics

- **Ordered:** Maintains insertion order (Python 3.7+).
- **Mutable:** Values can be modified after creation.
- **Unique keys:** Duplicate keys are not allowed; assigning an existing key replaces its value.
- **Access by key:** Values are accessed using their corresponding keys.

### Example

```python
document = {
    "id": 101,
    "source": "employee.pdf",
    "chunk_count": 50,
    "metadata": {
        "department": "HR",
        "year": 2026
    }
}

# Access values
print(document["source"])  # employee.pdf

# Access nested dictionary values
print(document["metadata"]["department"])  # HR
```

### Adding New Values

```python
document["status"] = "processed"
```

### Modifying Existing Values

```python
document["chunk_count"] = 100
```

### Useful Dictionary Methods

```python
# Returns all keys
document.keys()

# Returns all values
document.values()

# Returns all key-value pairs
document.items()

# Returns the value associated with a key
document.get("source")

# Returns a default value if the key does not exist
document.get("author", "Unknown")
```

### Difference Between `[]` and `get()`

**Using square brackets:**

```python
document["author"]
```

Raises a `KeyError` if the key does not exist.

**Using `get()`:**

```python
document.get("author")
```

Returns `None` if the key does not exist.

You can also provide a default value:

```python
document.get("author", "Unknown")
```

Returns `"Unknown"` if the key does not exist.

---

## 5. Comparing All Four Collection Types

| Feature | List | Tuple | Set | Dictionary |
|---|---|---|---|---|
| Ordered | Yes | Yes | No* | Yes |
| Mutable | Yes | No | Yes | Yes |
| Duplicates | Yes | Yes | No | Keys: No |
| Indexing | Yes | Yes | No | By key |
| Syntax | `[]` | `()` | `{}` | `{key: value}` |

*Sets do not guarantee positional order and do not support indexing.*

---


## 6. Traversing collections

## 6. When to Use Which Collection?

| Collection | When to Use | Example |
|---|---|---|
| List | When you need an ordered, modifiable collection | List of documents |
| Tuple | When you need a fixed collection of values | Embedding configuration |
| Set | When you need unique elements or set operations | Unique document types |
| Dictionary | When you need key-value structured data | Document metadata |

---

## 7. AI Engineering Connection

These four collection types are frequently used in AI engineering:

- **Lists:** Storing retrieved RAG chunks, documents, and search results.
- **Tuples:** Representing fixed configuration values.
- **Sets:** Removing duplicate IDs or document references.
- **Dictionaries:** Representing JSON data, API responses, document metadata, and LLM outputs.

Understanding these collections is essential before moving into Python's advanced data structures, JSON handling, APIs, and RAG implementation.

---

## End of Lesson 2

**Next step:** Practice these fundamentals with small Python coding exercises before moving to the next lesson.