---
layout: layouts/tutorial.njk
title: "1. Environment and first program"
category: Python Scripting
categoryUrl: /tutorials/python-scripting/
permalink: /tutorials/python-scripting/course-environment/index.html
---

```bash
python3 --version
python3 -m venv .venv
source .venv/bin/activate
python -m pip install requests urllib3 psutil python-crontab scapy boto3 paramiko pyyaml pandas pytest
```

Save as `hello.py` and run `python hello.py`. Indentation defines blocks; comments begin with `#`.

```python
print('Infrastructure automation ready')
```
