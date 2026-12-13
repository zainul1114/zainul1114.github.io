---
layout: layouts/tutorial.njk
title: "6. Regular expressions (re)"
category: Python Scripting
categoryUrl: /tutorials/python-scripting/
permalink: /tutorials/python-scripting/course-regex/index.html
---

```python
import re
line = '2026-01-01 ERROR service=api status=503'
match = re.search(r'status=(\d{3})\b', line)
if match:
    print(int(match.group(1)))
```

Expected: 503. `search` finds a match anywhere; `fullmatch` validates an entire string; `findall` returns matches. Use raw strings for patterns.
