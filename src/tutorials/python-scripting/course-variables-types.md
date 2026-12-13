---
layout: layouts/tutorial.njk
title: "2. Variables, types and operators"
category: Python Scripting
categoryUrl: /tutorials/python-scripting/
permalink: /tutorials/python-scripting/course-variables-types/index.html
---

Variables refer to objects; Python infers types at runtime. Strings hold text, integers and floats hold numbers, booleans represent conditions, and None represents absence. Lists are ordered mutable collections, tuples are immutable sequences, sets remove duplicates, dictionaries map keys to values.

```python
host = 'worker01'
cores = 8
load = 2.5
healthy = True
owner = None
hosts = ['worker01', 'worker02']
ports = (80, 443)
regions = {'east', 'west', 'east'}
server = {'name': host, 'cores': cores}
print(f'{host}: {load / cores:.1%} load per core')
print(server['cores'], len(regions), hosts[0])
```

Expected: worker01: 31.2% load per core (rounding), then 8 2 worker01. Practice: add a memory field and print it. Use `==` for equality, `and`/`or` for combined conditions, and `is None` for missing values.
