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

**Definition:** A **module** in Python is simply a file containing Python code (variables, functions, classes) that can be reused in other programs. A **package** is a collection of related modules grouped together in a directory (which contains a special `__init__.py` file, though this is optional since Python 3.3). Importing lets you bring the code from a module or package into your current program so you can use it without rewriting it.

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

# 3. Generate random values using the random module

# 4. Discover host platform properties using the platform module

# 5. Create and use user-defined modules and packages