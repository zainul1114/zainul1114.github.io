---
layout: layouts/tutorial.njk
title: "4. Functions, methods and modules"
category: Python Scripting
categoryUrl: /tutorials/python-scripting/
permalink: /tutorials/python-scripting/course-functions-modules/index.html
---

A function is reusable behavior; a method belongs to an object. A module is an importable Python file; a package groups modules. Save this as `health.py`:

```python
def classify(cpu: float, threshold: float = 80) -> str:
    return 'warning' if cpu >= threshold else 'ok'

if __name__ == '__main__':
    print(classify(85))
```

In another file in the same directory:

```python
from health import classify
print(classify(40))
print('  RUNNING  '.strip().lower())
```

Expected: ok, running. Type hints document expected types but do not enforce them at runtime.
