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


## Definition
In Python, exceptions are objects that represent errors or unexpected events during program execution. While Python provides a rich set of built-in exceptions (like `ValueError`, `TypeError`, `IndexError`), developers often need to create **custom exceptions** to handle domain-specific errors more clearly. Extending the exception hierarchy means defining new exception classes that inherit from Python’s built-in `Exception` class (or one of its subclasses).

---

## How to Define a Custom Exception
A custom exception is simply a class that:
- Inherits from `Exception` (or a subclass like `RuntimeError`).
- Optionally defines its own attributes or methods.
- Can include a custom error message for clarity.

```python
# Example: Defining a custom exception
class InvalidAgeError(Exception):
    def __init__(self, age, message="Age must be between 0 and 120"):
        self.age = age
        self.message = message
        super().__init__(self.message)

# Using the custom exception
def register_user(age):
    if age < 0 or age > 120:
        raise InvalidAgeError(age)
    print("User registered successfully!")

try:
    register_user(150)
except InvalidAgeError as e:
    print(f"Error: {e.message} (Invalid age: {e.age})")
```

---

## Creating a Basic Custom Exception

```python
class InsufficientFundsError(Exception):
    """Raised when a withdrawal exceeds the available balance."""
    pass

def withdraw(balance, amount):
    if amount > balance:
        raise InsufficientFundsError("Not enough funds for this withdrawal")
    return balance - amount

try:
    withdraw(100, 150)
except InsufficientFundsError as e:
    print(f"Transaction failed: {e}")
```
Output:
```
Transaction failed: Not enough funds for this withdrawal
```

**Key rule:** always inherit from `Exception` (directly or indirectly) — never from `BaseException` directly, since that's reserved for system-exiting exceptions like `SystemExit` and `KeyboardInterrupt`.

---

## Adding Custom Attributes and Behavior

You can override `__init__` to store extra data on the exception:

```python
class InsufficientFundsError(Exception):
    def __init__(self, balance, amount):
        self.balance = balance
        self.amount = amount
        self.deficit = amount - balance
        message = f"Tried to withdraw {amount}, but balance is only {balance}"
        super().__init__(message)   # sets the standard exception message

try:
    raise InsufficientFundsError(balance=100, amount=150)
except InsufficientFundsError as e:
    print(e)               # Tried to withdraw 150, but balance is only 100
    print(e.deficit)        # 50
```

---

## Building an Exception Hierarchy

Just like Python's built-in exceptions form a tree (e.g., `IndexError` and `KeyError` both descend from `LookupError`), you can design your own hierarchy with a common base class:

```python
class AppError(Exception):
    """Base class for all custom exceptions in this application."""
    pass

class InsufficientFundsError(AppError):
    """Raised when a withdrawal exceeds available balance."""
    pass

class InvalidAccountError(AppError):
    """Raised when an account ID doesn't exist."""
    pass

class NegativeAmountError(AppError):
    """Raised when a transaction amount is negative."""
    pass
```

This lets you catch broadly or narrowly, depending on need:

```python
def process_transaction(account_exists, balance, amount):
    if not account_exists:
        raise InvalidAccountError("Account does not exist")
    if amount < 0:
        raise NegativeAmountError("Amount cannot be negative")
    if amount > balance:
        raise InsufficientFundsError(f"Balance {balance} is less than {amount}")
    return balance - amount

try:
    process_transaction(account_exists=True, balance=100, amount=150)
except InsufficientFundsError as e:
    print(f"Funds issue: {e}")
except AppError as e:
    # catches InvalidAccountError, NegativeAmountError, or any other AppError
    print(f"General app error: {e}")
```

---

## Catching Specific vs. Base Custom Exceptions

```python
try:
    raise NegativeAmountError("Amount is -50")
except InsufficientFundsError:
    print("Funds problem")        # skipped — wrong type
except AppError:
    print("Caught by base class")  # this runs — NegativeAmountError IS an AppError
```
Order matters: put more **specific** exceptions first, more **general** ones last — Python checks `except` clauses top to bottom and stops at the first match.

---

## Custom Exception Modules (tying back to 1.5)

In real projects, custom exceptions are often defined in their own module for reuse:

**File: `exceptions.py`**
```python
class AppError(Exception):
    pass

class InsufficientFundsError(AppError):
    pass

class InvalidAccountError(AppError):
    pass
```

**File: `main.py`**
```python
from exceptions import InsufficientFundsError, AppError

try:
    raise InsufficientFundsError("Low balance")
except AppError as e:
    print(f"Handled: {e}")
```

---
