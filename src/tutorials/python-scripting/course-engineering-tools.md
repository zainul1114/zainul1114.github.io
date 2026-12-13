---
layout: layouts/tutorial.njk
title: "8. Additional engineering tools"
category: Python Scripting
categoryUrl: /tutorials/python-scripting/
permalink: /tutorials/python-scripting/course-engineering-tools/index.html
---

### argparse and pathlib — CLI and paths
```python
import argparse
from pathlib import Path
parser = argparse.ArgumentParser()
parser.add_argument('--path', default='.')
args = parser.parse_args()
print(Path(args.path).resolve())
```
Run `python script.py --path .`.

### pytest — automated tests
```python
from health import classify

def test_threshold():
    assert classify(80) == 'warning'
    assert classify(79) == 'ok'
```
Save as test_health.py and run `python -m pytest -q` alongside health.py.
