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

# 4. Discover host platform properties using the platform module

# 5. Create and use user-defined modules and packages