---
layout: layouts/tutorial.njk
title: "11. Capstone: platform health CLI"
category: Python Scripting
categoryUrl: /tutorials/python-scripting/
permalink: /tutorials/python-scripting/course-capstone/index.html
---

Save as platformctl.py. Install psutil. Run `python platformctl.py --threshold 90`.
```python
import argparse, json, logging, sys
import psutil

def collect():
    return {'cpu': psutil.cpu_percent(interval=1),
            'memory': psutil.virtual_memory().percent,
            'disk': psutil.disk_usage('/').percent}

def main():
    parser = argparse.ArgumentParser()
    parser.add_argument('--threshold', type=float, default=90)
    args = parser.parse_args()
    if not 0 <= args.threshold <= 100:
        parser.error('threshold must be between 0 and 100')
    logging.basicConfig(level=logging.INFO)
    metrics = collect()
    print(json.dumps(metrics, indent=2))
    unhealthy = any(v >= args.threshold for v in metrics.values())
    logging.info('Health check finished')
    return int(unhealthy)

if __name__ == '__main__':
    sys.exit(main())
```

Exercise: add unit tests with mocked metrics, a YAML threshold configuration and a read-only Prometheus query. Validate exit codes for both healthy and unhealthy cases. No infrastructure changes are required.

## References

- [Python documentation](https://docs.python.org/3/)
- [Python Packaging User Guide](https://packaging.python.org/)
- [Boto3 documentation](https://boto3.amazonaws.com/v1/documentation/api/latest/index.html)
- [Kubernetes Python client](https://github.com/kubernetes-client/python)
- [DevOpsCube topic reference](https://devopscube.com/python-for-devops/)
