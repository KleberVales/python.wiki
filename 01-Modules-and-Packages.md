# 1. Import and use modules and packages

# 2. Perform evaluations using the math module

# 3. Generate random values using the random module

# 4. Discover host platform properties using the platform module

# 5. Create and use user-defined modules and packages



---

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
</br>
||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. Import and use modules and packages

## Definition

A **module** in Python is simply a file containing Python code (variables, functions, classes) that can be reused in other programs. A **package** is a collection of related modules grouped together in a directory (which contains a special `__init__.py` file, though this is optional since Python 3.3). Importing lets you bring the code from a module or package into your current program so you can use it without rewriting it.

Python organizes reusable code this way to promote modularity, avoid duplication, and keep large projects manageable.

---

## Ways to Import

**1. Import the whole module**
```python
import math

print(math.sqrt(16))   # 4.0
print(math.pi)          # 3.141592653589793
```
You must prefix everything with the module name (`math.`).

**2. Import specific names from a module**
```python
from math import sqrt, pi

print(sqrt(16))   # 4.0
print(pi)          # 3.141592653589793
```
No prefix needed — but be careful of naming collisions with your own variables.

**3. Import with an alias**
```python
import math as m

print(m.sqrt(25))  # 5.0
```
Common convention for long module names (e.g., `import numpy as np`, `import pandas as pd`).

**4. Import everything (generally discouraged)**
```python
from math import *

print(sqrt(9))  # 3.0
```
This pollutes your namespace and makes it unclear where names came from — avoid in real projects.

**5. Import from a package**
```python
# If you have a package structure like:
# mypackage/
#     __init__.py
#     shapes.py

from mypackage import shapes
from mypackage.shapes import Circle
```
Dot notation (`package.module`) is used to reach modules nested inside a package.

---

## Checking What's Inside a Module
```python
import math

print(dir(math))     # lists all names defined in the module
help(math.sqrt)       # shows documentation for a specific function
```

---

## Quick Example: Using a Built-in Module
```python
import statistics

data = [10, 20, 30, 40, 50]

print(statistics.mean(data))     # 30
print(statistics.median(data))   # 30
print(statistics.stdev(data))    # 15.811388300841896
```

---

# 2. Perform evaluations using the math module

## Definition

The `math` module is a built-in Python module that provides access to mathematical functions defined by the C standard library — things like trigonometry, logarithms, powers, roots, and rounding — that go beyond Python's basic arithmetic operators (`+`, `-`, `*`, `/`). It works only with `int` and `float` values (not complex numbers — use the `cmath` module for those).

```python
import math
```

---

## Constants

```python
print(math.pi)    # 3.141592653589793
print(math.e)      # 2.718281828459045
print(math.inf)    # infinity
print(math.nan)    # "not a number"
```

---

## Power and Roots

```python
print(math.pow(2, 3))     # 8.0  (always returns a float)
print(math.sqrt(16))       # 4.0
print(math.cbrt(27))       # 3.0  (cube root, Python 3.11+)
print(math.isqrt(17))      # 4   (integer square root, floor)
```

## Logarithms and Exponentials

```python
print(math.log(math.e))     # 1.0   (natural log, base e)
print(math.log(8, 2))        # 3.0   (log base 2 of 8)
print(math.log10(1000))      # 3.0
print(math.log2(8))          # 3.0
print(math.exp(1))           # 2.718281828459045  (e^1)
```

## Rounding and Number Handling

```python
print(math.ceil(4.2))    # 5   (round up)
print(math.floor(4.8))   # 4   (round down)
print(math.trunc(4.9))   # 4   (chop decimal, toward zero)
print(math.fabs(-5.5))   # 5.5  (absolute value as float)
```

## Trigonometry

```python
print(math.sin(math.pi / 2))   # 1.0
print(math.cos(0))              # 1.0
print(math.tan(math.pi / 4))    # ~1.0
print(math.degrees(math.pi))    # 180.0
print(math.radians(180))        # 3.141592653589793
```

## Factorials and Combinatorics

```python
print(math.factorial(5))       # 120
print(math.comb(5, 2))          # 10   (combinations: 5 choose 2)
print(math.perm(5, 2))          # 20   (permutations)
```

## GCD and LCM

```python
print(math.gcd(12, 18))    # 6
print(math.lcm(4, 6))       # 12
```

## Checking Special Values

```python
print(math.isnan(math.nan))    # True
print(math.isinf(math.inf))    # True
print(math.isfinite(10))        # True
```

---

## Quick Practical Example

```python
import math

def circle_area(radius):
    return math.pi * math.pow(radius, 2)

def hypotenuse(a, b):
    return math.sqrt(a**2 + b**2)

print(circle_area(5))       # 78.53981633974483
print(hypotenuse(3, 4))     # 5.0
```

---

# 3. Generate random values using the random module

## Definition

The `random` module is a built-in Python module that generates pseudo-random numbers and performs random operations on sequences (like choosing, shuffling, or sampling). It's called *pseudo*-random because the numbers are generated using a deterministic algorithm (the Mersenne Twister) seeded by a starting value — given the same seed, it produces the same sequence every time. It's suitable for simulations, games, and testing, but **not** for security/cryptography purposes (use the `secrets` module for that).

```python
import random
```

---

## Random Floats

```python
print(random.random())          # random float in [0.0, 1.0)
print(random.uniform(1, 10))    # random float in [1, 10], inclusive
```

## Random Integers

```python
print(random.randint(1, 6))     # random int in [1, 6], inclusive both ends
print(random.randrange(0, 10))  # random int in [0, 10), exclusive end
print(random.randrange(0, 10, 2))  # random EVEN int in [0, 10) → step of 2
```

## Choosing From a Sequence

```python
colors = ["red", "green", "blue", "yellow"]

print(random.choice(colors))        # single random element, e.g. "blue"
print(random.choices(colors, k=3))  # 3 elements, WITH replacement (duplicates possible)
print(random.sample(colors, k=2))   # 2 elements, WITHOUT replacement (unique)
```

**Difference between `choices` and `sample`:**
| Function | Replacement | Duplicates possible? |
|---|---|---|
| `random.choices()` | Yes | Yes |
| `random.sample()` | No | No |

## Weighted Choices

```python
outcomes = ["win", "lose", "draw"]
weights = [10, 80, 10]   # "lose" is far more likely

print(random.choices(outcomes, weights=weights, k=5))
# e.g. ['lose', 'lose', 'win', 'lose', 'draw']
```

## Shuffling a List (in place)

```python
deck = [1, 2, 3, 4, 5]
random.shuffle(deck)
print(deck)   # e.g. [3, 1, 5, 2, 4]
```
Note: `shuffle()` modifies the list directly and returns `None`.

## Seeding (for reproducibility)

```python
random.seed(42)
print(random.randint(1, 100))   # always the same value when seed=42

random.seed(42)
print(random.randint(1, 100))   # same result again — reproducible
```
Useful for testing/debugging when you need consistent, repeatable "random" results.

---

## Quick Practical Example

```python
import random

def roll_dice():
    return random.randint(1, 6)

def draw_card():
    suits = ["Hearts", "Diamonds", "Clubs", "Spades"]
    ranks = ["A", "2", "3", "4", "5", "6", "7", "8", "9", "10", "J", "Q", "K"]
    return f"{random.choice(ranks)} of {random.choice(suits)}"

print(roll_dice())     # e.g. 4
print(draw_card())     # e.g. "Q of Hearts"

# Simulate shuffling and dealing a deck
deck = [f"{r} of {s}" for s in ["Hearts", "Diamonds", "Clubs", "Spades"]
                        for r in ["A", "2", "3", "4", "5", "6", "7", "8", "9", "10", "J", "Q", "K"]]
random.shuffle(deck)
hand = deck[:5]
print(hand)
```

---

# 4. Discover host platform properties using the platform module

## Definition

The `platform` module is a built-in Python module that lets a program inspect the underlying system it's running on — the operating system, hardware architecture, Python implementation/version, and hostname. It's useful for writing cross-platform code that needs to behave differently depending on the environment (e.g., Windows vs. Linux vs. macOS), or for diagnostic/logging purposes.

```python
import platform
```

---

## Operating System Info
```python
print(platform.system())    # 'Windows', 'Linux', 'Darwin' (macOS)
print(platform.release())   # OS release, e.g. '10' (Windows) or '5.15.0' (Linux)
print(platform.version())   # detailed OS version string
print(platform.platform())  # full descriptive string, e.g.
                              # 'Windows-10-10.0.19045-SP0'
```

## Machine and Architecture
```python
print(platform.machine())     # 'AMD64', 'x86_64', 'arm64'
print(platform.processor())   # processor name, e.g. 'Intel64 Family 6...'
print(platform.architecture())  # ('64bit', 'WindowsPE') — tuple: (bits, linkage)
```

## Network / Node Info
```python
print(platform.node())    # computer's network hostname, e.g. 'DESKTOP-AB12CD'
```

## Python Implementation Info
```python
print(platform.python_version())        # '3.12.1'
print(platform.python_version_tuple())   # ('3', '12', '1')
print(platform.python_implementation())  # 'CPython', 'PyPy', 'Jython'
print(platform.python_compiler())        # compiler used to build Python
print(platform.python_build())           # (build number, build date)
```

## Uname — All-in-One Summary
```python
info = platform.uname()
print(info)
# uname_result(system='Linux', node='myhost', release='5.15.0',
#               version='#1 SMP ...', machine='x86_64', processor='x86_64')

print(info.system)    # access individual fields
print(info.machine)
```

---

## Quick Practical Example
```python
import platform

def system_report():
    print(f"OS:              {platform.system()} {platform.release()}")
    print(f"Full platform:   {platform.platform()}")
    print(f"Architecture:    {platform.machine()}")
    print(f"Hostname:        {platform.node()}")
    print(f"Python version:  {platform.python_version()}")
    print(f"Implementation:  {platform.python_implementation()}")

system_report()
```

**Example output (on Linux):**
```
OS:              Linux 5.15.0
Full platform:   Linux-5.15.0-x86_64-with-glibc2.35
Architecture:    x86_64
Hostname:        myhost
Python version:  3.12.1
Implementation:  CPython
```

## Practical Use Case: Cross-Platform Behavior
```python
import platform

def get_config_path():
    system = platform.system()
    if system == "Windows":
        return "C:\\Users\\config.ini"
    elif system == "Darwin":
        return "/Users/config.ini"
    else:  # Linux and others
        return "/home/config.ini"

print(get_config_path())
```

---

# 5. Create and use user-defined modules and packages

## Definition:

A **user-defined module** is simply a `.py` file you create yourself containing functions, classes, or variables, which you can then import into other Python files. A **user-defined package** is a directory containing multiple related modules, organized together and marked as a package with an `__init__.py` file (optional but conventional since Python 3.3, which supports "namespace packages" without it). This lets you break large programs into reusable, organized, maintainable pieces instead of one giant file.

---

## Creating a Simple Module

**File: `mymath.py`**
```python
# mymath.py

PI = 3.14159

def add(a, b):
    return a + b

def square(x):
    return x * x
```

**File: `main.py`** (in the same directory)
```python
import mymath

print(mymath.PI)          # 3.14159
print(mymath.add(2, 3))   # 5
print(mymath.square(4))   # 16
```

You can also use the other import styles covered in 1.1:
```python
from mymath import add, PI
from mymath import square as sq

print(add(1, 1))   # 2
print(sq(5))         # 25
```

---

## The `if __name__ == "__main__"` Guard

Every module has a built-in `__name__` variable. When a file is run directly, `__name__` equals `"__main__"`. When it's imported, `__name__` equals the module's filename instead. This lets you add test code that only runs when the file is executed directly — not when imported.

```python
# mymath.py

def add(a, b):
    return a + b

if __name__ == "__main__":
    # Only runs if you execute: python mymath.py
    print("Testing mymath module...")
    print(add(2, 2))
```
```python
# main.py
import mymath   # the test print does NOT run here
print(mymath.add(3, 3))
```

---

## Creating a Package

A package is a folder with an `__init__.py` file inside it.

```
myproject/
│
├── main.py
└── shapes/               ← this is the package
    ├── __init__.py
    ├── circle.py
    └── square.py
```

**File: `shapes/circle.py`**
```python
import math

def area(radius):
    return math.pi * radius ** 2
```

**File: `shapes/square.py`**
```python
def area(side):
    return side ** 2
```

**File: `shapes/__init__.py`**
```python
# Can be left empty, or used to control what's exposed
from .circle import area as circle_area
from .square import area as square_area
```

**File: `main.py`**
```python
# Option 1: import specific modules from the package
from shapes import circle, square
print(circle.area(5))    # 78.53981633974483
print(square.area(4))    # 16

# Option 2: using what __init__.py exposed
from shapes import circle_area, square_area
print(circle_area(5))
print(square_area(4))
```

---

## Controlling Import with `__all__`

You can restrict what `from module import *` exposes:

```python
# mymath.py
__all__ = ["add", "square"]   # only these are exported with *

PI = 3.14159   # NOT exported by *

def add(a, b):
    return a + b

def square(x):
    return x * x
```
```python
from mymath import *
print(add(1, 2))   # works
print(PI)           # NameError — not in __all__
```

---

## Finding Where Python Looks for Modules

```python
import sys
print(sys.path)   # list of directories Python searches for modules
```
If your module isn't in one of these directories, you'll get a `ModuleNotFoundError` — you can fix this by adding the path manually:
```python
import sys
sys.path.append("/path/to/my/modules")
```

---

## Quick Practical Example: Full Mini Package
```
calculator/
├── main.py
└── ops/
    ├── __init__.py
    ├── basic.py
    └── advanced.py
```

**`ops/basic.py`**
```python
def add(a, b): return a + b
def subtract(a, b): return a - b
```

**`ops/advanced.py`**
```python
import math
def power(a, b): return math.pow(a, b)
def sqrt(a): return math.sqrt(a)
```

**`ops/__init__.py`**
```python
from .basic import add, subtract
from .advanced import power, sqrt
```

**`main.py`**
```python
from ops import add, power

print(add(2, 3))       # 5
print(power(2, 10))    # 1024.0
```

---


