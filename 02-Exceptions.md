# 1. Handle errors using Python-defined exceptions

# 2. Extend the Python exceptions hierarchy with self-defined

---

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. Handle errors using Python-defined exceptions

## Definition

An **exception** is an event that occurs during program execution that disrupts the normal flow of instructions — usually caused by an error (dividing by zero, accessing an invalid index, converting bad data, etc.). Python provides a set of **built-in exception classes** (like `ZeroDivisionError`, `ValueError`, `TypeError`) organized in a class hierarchy, all descending from the base class `BaseException`. **Exception handling** is the mechanism of catching these errors using `try`/`except` blocks so the program can respond gracefully instead of crashing.

---

## Basic `try` / `except`
```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("You can't divide by zero!")
```
Output:
```
You can't divide by zero!
```

Without the `try/except`, this would crash the program with a traceback.

---

## Common Built-in Exceptions

| Exception | Triggered when... |
|---|---|
| `ZeroDivisionError` | dividing by zero |
| `ValueError` | invalid value for an operation, e.g. `int("abc")` |
| `TypeError` | wrong type used, e.g. `"2" + 2` |
| `IndexError` | list/sequence index out of range |
| `KeyError` | dictionary key not found |
| `FileNotFoundError` | file doesn't exist |
| `AttributeError` | attribute/method doesn't exist on object |
| `NameError` | variable not defined |
| `ImportError` / `ModuleNotFoundError` | module can't be imported |
| `ZeroDivisionError` | division/modulo by zero |
| `TypeError` | wrong type used in an operation |

```python
try:
    numbers = [1, 2, 3]
    print(numbers[10])
except IndexError:
    print("Index out of range!")

try:
    int("hello")
except ValueError:
    print("Invalid conversion!")
```

---

## Catching Multiple Exceptions

**Separate blocks:**
```python
try:
    value = int(input("Enter a number: "))
    result = 10 / value
except ValueError:
    print("That's not a valid number.")
except ZeroDivisionError:
    print("Can't divide by zero.")
```

**Grouped in one block (tuple):**
```python
try:
    value = int(input("Enter a number: "))
    result = 10 / value
except (ValueError, ZeroDivisionError) as e:
    print(f"Error occurred: {e}")
```

---

## Accessing Exception Details
```python
try:
    result = 10 / 0
except ZeroDivisionError as e:
    print(f"Error type: {type(e).__name__}")
    print(f"Error message: {e}")
```
Output:
```
Error type: ZeroDivisionError
Error message: division by zero
```

---

## Catching Any Exception (use sparingly)
```python
try:
    risky_operation()
except Exception as e:
    print(f"Something went wrong: {e}")
```
Note: `Exception` catches almost everything except system-exiting exceptions (`SystemExit`, `KeyboardInterrupt`) — those inherit directly from `BaseException`, not `Exception`. Avoid bare `except:` (no exception class) since it also silently catches those system-level signals.

```python
# Bad practice — catches everything, hides real bugs
try:
    risky_operation()
except:
    print("Something failed")
```

---

## `else` Clause — Runs if No Exception Occurred
```python
try:
    result = 10 / 2
except ZeroDivisionError:
    print("Division failed.")
else:
    print(f"Success! Result is {result}")   # only runs if try succeeded
```

## `finally` Clause — Always Runs (cleanup)
```python
try:
    file = open("data.txt", "r")
    content = file.read()
except FileNotFoundError:
    print("File not found.")
finally:
    print("This always runs, error or not.")
    # commonly used to close files, release resources, etc.
```

## Full Structure Together
```python
try:
    num = int(input("Enter a number: "))
    result = 100 / num
except ValueError:
    print("Invalid input — must be a number.")
except ZeroDivisionError:
    print("Cannot divide by zero.")
else:
    print(f"Result: {result}")
finally:
    print("Execution complete.")
```

---

## Raising Exceptions Manually
```python
def set_age(age):
    if age < 0:
        raise ValueError("Age cannot be negative")
    return age

try:
    set_age(-5)
except ValueError as e:
    print(f"Caught error: {e}")
```

## Re-raising an Exception
```python
try:
    result = 10 / 0
except ZeroDivisionError:
    print("Logging error before re-raising...")
    raise   # re-raises the same exception, preserving the traceback
```

---

## Quick Practical Example
```python
def safe_divide(a, b):
    try:
        result = a / b
    except ZeroDivisionError:
        print("Error: division by zero.")
        return None
    except TypeError:
        print("Error: both inputs must be numbers.")
        return None
    else:
        return result
    finally:
        print(f"Attempted to divide {a} by {b}")

print(safe_divide(10, 2))    # 5.0
print(safe_divide(10, 0))    # None (handled)
print(safe_divide(10, "a"))  # None (handled)
```

---

# 2. Extend the Python exceptions hierarchy with self-defined




