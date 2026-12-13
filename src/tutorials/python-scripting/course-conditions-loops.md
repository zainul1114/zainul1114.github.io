---
layout: layouts/tutorial.njk
title: "3. Conditions and loops"
category: Python Scripting
categoryUrl: /tutorials/python-scripting/
permalink: /tutorials/python-scripting/course-conditions-loops/index.html
---

```python
for name, cpu in {'web': 35, 'db': 92, 'cache': 70}.items():
    if cpu >= 90:
        status = 'critical'
    elif cpu >= 70:
        status = 'warning'
    else:
        status = 'ok'
    print(name, status)
attempt = 0
while attempt < 3:
    attempt += 1
    print('Attempt', attempt)
```

Expected: web ok, db critical, cache warning, followed by attempts 1–3. Use `break` to exit a loop and `continue` to skip an item. Always bound retry loops.
