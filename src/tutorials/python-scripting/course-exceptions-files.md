---
layout: layouts/tutorial.njk
title: "5. Exceptions and files"
category: Python Scripting
categoryUrl: /tutorials/python-scripting/
permalink: /tutorials/python-scripting/course-exceptions-files/index.html
---

```python
from pathlib import Path
path = Path('lab-status.txt')
path.write_text('ready\n', encoding='utf-8')
try:
    print(path.read_text(encoding='utf-8').strip())
except OSError as exc:
    print(f'Cannot read status: {exc}')
```

Catch specific exceptions. Use `with` for files and connections that require cleanup. Never silently swallow failures in CI.
