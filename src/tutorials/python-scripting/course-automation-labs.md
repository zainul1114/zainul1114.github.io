---
layout: layouts/tutorial.njk
title: "9. Infrastructure automation labs"
category: Python Scripting
categoryUrl: /tutorials/python-scripting/
permalink: /tutorials/python-scripting/course-automation-labs/index.html
---

### Database CRUD and ETL
```python
import sqlite3
with sqlite3.connect(':memory:') as db:
    db.execute('CREATE TABLE hosts (name TEXT PRIMARY KEY, cpu INTEGER)')
    db.execute('INSERT INTO hosts VALUES (?, ?)', ('web', 50))
    db.execute('UPDATE hosts SET cpu=? WHERE name=?', (90, 'web'))
    print(db.execute('SELECT * FROM hosts WHERE cpu > ?', (80,)).fetchall())
    db.execute('DELETE FROM hosts WHERE name=?', ('web',))
```
Expected [('web', 90)]. Parameter binding prevents SQL injection. ETL means extract, transform, load; validate types and reject malformed rows before inserting.

### Backup and certificate checks
```python
from pathlib import Path
import shutil
Path('lab-data').mkdir(exist_ok=True)
Path('lab-data/status.txt').write_text('ok')
print(shutil.make_archive('lab-backup', 'zip', 'lab-data'))
```
Test restoration separately. For certificate expiry:
```python
import ssl, socket
with socket.create_connection(('example.com', 443), timeout=5) as sock:
    with ssl.create_default_context().wrap_socket(sock, server_hostname='example.com') as tls:
        print(tls.getpeercert()['notAfter'])
```

### Cloud inventory
```python
import boto3
s3 = boto3.client('s3')
for bucket in s3.list_buckets().get('Buckets', []):
    print(bucket['Name'])
```
Use authorized read-only credentials. EC2 inventory uses describe_instances with pagination; Auto Scaling inventory uses describe_auto_scaling_groups. CDK defines infrastructure as code and synthesizes templates for review. Secrets Manager and Parameter Store should supply values directly to authorized workloads, not logs. Scheduled shutdown automation needs explicit resource tags, dry-run review, and owner approval.

### Kubernetes inventory
Install `kubernetes` with pip. Use an authorized kubeconfig with list permission only.
```python
from kubernetes import client, config
config.load_kube_config()
for pod in client.CoreV1Api().list_namespaced_pod('default').items:
    print(pod.metadata.name, pod.status.phase)
```
Inside a pod use load_incluster_config and a scoped service account. Services can be accessed by DNS; init containers can generate configuration in shared volumes. Admission webhooks validate or mutate requests; operators reconcile desired state using frameworks such as Kopf. Test these in a disposable cluster before deployment.

### Monitoring and CI/CD
```python
import requests
r = requests.get('http://localhost:9090/api/v1/query', params={'query':'up'}, timeout=5)
r.raise_for_status()
for item in r.json()['data']['result']:
    print(item['metric'].get('job'), item['value'][1])
```
Requires local Prometheus. CI should run tests and fail on nonzero exit status. Splunk queries and Kafka administration use authorized SDKs; review topic settings and alert queries before applying changes. Ansible custom modules should return structured results and support check mode.

### MLOps and LLMOps
Use Airflow for scheduled data workflows, MLflow for experiment tracking and model aliases (prefer aliases over legacy stages), and drift checks for comparing reference and current data. Serve only trusted model artifacts; never deserialize unknown pickle files. FastAPI example (install fastapi and uvicorn):
```python
from fastapi import FastAPI
app = FastAPI()
@app.get('/health')
def health():
    return {'status': 'ok'}
```
Save as app.py; run `uvicorn app:app --host 127.0.0.1`. RAG ingestion splits authorized documents, embeds them and stores vectors; LiteLLM usage records can feed cost dashboards. AI incident assistants should propose diagnoses from read-only metrics and logs, with human review before changes. MCP tools should expose narrow permissions; generated CI files and agent-proposed fixes need review and tests.
