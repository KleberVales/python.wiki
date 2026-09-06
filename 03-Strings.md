# 1. Understand machine representation of characters

## 1.1 Definition
## 1.2 Character Encoding Basics
## 1.3 How Characters Are Stored

# 2. Operate on strings

## 2.1 Definition 
## 2.2 Creating Strings
## 2.3 Indexing
## 2.4 Slicing
## 2.5 Concatenation and Repetition
## 2.6 Membership Testing
## 2.7 Iterating Over a String
## 2.8 Comparison Operators
## 2.9 Length
## 2.10 Strings Are Immutable
## 2.11 Unpacking a String
## 2.12 Quick Practical Example

# 3. Employ built-in string methods

## 3.1 Definition
## 3.2 Commonly Used String Methods

---

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. Understand machine representation of characters

## 1.1 Definition
At the lowest level, computers don’t understand letters or symbols directly — they only process **binary data (0s and 1s)**. To represent characters like `A`, `b`, or `@`, we use **character encoding schemes** that map each symbol to a unique numeric value. This numeric value is then stored in memory as a sequence of bits.

## 1.2 Character Encoding Basics
- **ASCII**: One of the earliest encodings, using 7 bits to represent 128 characters (letters, digits, punctuation, control codes).
  - Example: `A` → 65 in decimal → `01000001` in binary.
- **Unicode**: A universal standard that can represent characters from virtually all writing systems.
  - Implemented through formats like **UTF-8**, **UTF-16**, and **UTF-32**.
  - Example: `😊` (smiling face emoji) → Unicode code point U+1F60A.

## 1.3 How Characters Are Stored
- Each character is mapped to a **code point** (numeric identifier).
- The code point is then encoded into **bytes** depending on the encoding scheme.
- In memory, the bytes are stored as binary sequences, which the computer interprets when displaying text.

For example:
```python
# ASCII representation
print(ord('A'))   # Output: 65

# Unicode representation
print(ord('😊'))  # Output: 128522
```

# 2. Operate on strings

## 2.1 Definition 

A **string** in Python is an immutable sequence of characters. "Operating" on strings means performing actions like indexing, slicing, concatenating, repeating, comparing, and iterating over them — using Python's built-in operators and syntax rather than named methods (methods are covered separately in 3.3). Because strings are **immutable**, none of these operations change the original string — they all produce a new string.

```python
text = "Python"
```

## 2.2 Creating Strings

```python
s1 = 'single quotes'
s2 = "double quotes"
s3 = '''triple quotes -
        can span multiple lines'''
s4 = "It's a \"quoted\" word"     # escape characters
s5 = r"C:\new\path"                # raw string — ignores escape sequences
```

## 2.3 Indexing

Each character has a position (index), starting at `0`. Negative indices count from the end.

```python
word = "Python"

print(word[0])     # 'P'   (first character)
print(word[5])     # 'n'   (last character)
print(word[-1])    # 'n'   (last character, negative indexing)
print(word[-6])    # 'P'   (first character, from the end)
```
Accessing an out-of-range index raises an error:
```python
print(word[10])    # IndexError: string index out of range
```

## 2.4 Slicing

`string[start:stop:step]` extracts a substring. `start` is inclusive, `stop` is exclusive.

```python
word = "Python"

print(word[0:2])     # 'Py'
print(word[2:])       # 'thon'   (to the end)
print(word[:2])       # 'Py'      (from the start)
print(word[:])        # 'Python'  (full copy)
print(word[-4:])      # 'thon'   (last 4 characters)
print(word[::2])      # 'Pto'    (every 2nd character)
print(word[::-1])     # 'nohtyP' (reversed string)
```

## 2.5 Concatenation and Repetition

```python
first = "Py"
second = "thon"

print(first + second)      # 'Python'   (concatenation with +)
print("Py" * 3)              # 'PyPyPy'   (repetition with *)

# Implicit concatenation of adjacent literals
greeting = "Hello, " "World!"
print(greeting)              # 'Hello, World!'
```

Strings can't be concatenated with non-strings directly:
```python
age = 25
print("Age: " + age)         # TypeError
print("Age: " + str(age))    # 'Age: 25'  — must convert first
```

## 2.6 Membership Testing

```python
text = "Python programming"

print("Py" in text)          # True
print("Java" in text)        # False
print("Java" not in text)    # True
```

## 2.7 Iterating Over a String

```python
for char in "abc":
    print(char)
# a
# b
# c

for index, char in enumerate("abc"):
    print(index, char)
# 0 a
# 1 b
# 2 c
```

## 2.8 Comparison Operators

Strings compare **lexicographically** based on Unicode code points (character by character).

```python
print("apple" == "apple")     # True
print("apple" == "Apple")     # False  (case-sensitive)
print("apple" < "banana")      # True   ('a' < 'b')
print("Apple" < "apple")       # True   ('A' is 65, 'a' is 97)
print("app" < "apple")         # True   (shorter prefix is "less than")
```

## 2.9 Length

```python
text = "Python"
print(len(text))    # 6
```

## 2.10 Strings Are Immutable

You cannot change a character in place — this raises an error:

```python
word = "Python"
word[0] = "J"     # TypeError: 'str' object does not support item assignment
```

Instead, you create a **new** string:

```python
word = "Python"
word = "J" + word[1:]
print(word)    # 'Jython'
```

## 2.11 Unpacking a String

Since strings are iterable sequences, they can be unpacked like other sequences:

```python
a, b, c = "xyz"
print(a, b, c)     # x y z

first, *middle, last = "Python"
print(first)        # 'P'
print(middle)        # ['y', 't', 'h', 'o']
print(last)          # 'n'
```

## 2.12 Quick Practical Example

```python
def analyze_string(s):
    print(f"Original:        {s}")
    print(f"Length:           {len(s)}")
    print(f"Reversed:         {s[::-1]}")
    print(f"First 3 chars:    {s[:3]}")
    print(f"Last 3 chars:     {s[-3:]}")
    print(f"Repeated x2:      {s * 2}")
    print(f"Contains 'Py':    {'Py' in s}")
    print(f"Palindrome?:      {s == s[::-1]}")

analyze_string("Python")
print("-" * 40)
analyze_string("level")
```
Output:
```
Original:        Python
Length:           6
Reversed:         nohtyP
First 3 chars:    Pyt
Last 3 chars:     hon
Repeated x2:      PythonPython
Contains 'Py':    True
Palindrome?:      False
----------------------------------------
Original:        level
Length:           5
Reversed:         level
First 3 chars:    lev
Last 3 chars:     vel
Repeated x2:      levellevel
Contains 'Py':    False
Palindrome?:      True
```

# 3. Employ built-in string methods

## 3.1 Definition

Built-in string methods are **predefined functions attached to Python’s `str` class** that allow developers to manipulate and analyze text efficiently. These methods simplify common tasks such as changing case, trimming whitespace, searching substrings, and formatting output.

## 3.2 Commonly Used String Methods

- **Changing case**  
  ```python
  text = "Copilot"
  print(text.upper())   # Output: COPILOT
  print(text.lower())   # Output: copilot
  print(text.title())   # Output: Copilot
  ```

- **Trimming whitespace**  
  ```python
  text = "   hello   "
  print(text.strip())   # Output: hello
  print(text.lstrip())  # Output: "hello   "
  print(text.rstrip())  # Output: "   hello"
  ```

- **Searching and finding**  
  ```python
  text = "Python programming"
  print(text.find("gram"))   # Output: 10
  print(text.startswith("Py"))  # Output: True
  print(text.endswith("ing"))   # Output: True
  ```

- **Replacing substrings**  
  ```python
  text = "I love Java"
  print(text.replace("Java", "Python"))  # Output: I love Python
  ```

- **Splitting and joining**  
  ```python
  text = "apple,banana,cherry"
  fruits = text.split(",")
  print(fruits)  # Output: ['apple', 'banana', 'cherry']

  joined = "-".join(fruits)
  print(joined)  # Output: apple-banana-cherry
  ```

- **Checking content type**  
  ```python
  text = "12345"
  print(text.isdigit())   # Output: True
  print(text.isalpha())   # Output: False
  print("Hello".isalpha()) # Output: True
  ```
