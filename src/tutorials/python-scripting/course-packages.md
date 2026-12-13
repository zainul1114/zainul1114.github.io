---
layout: layouts/tutorial.njk
title: "7. Operating system and runtime packages"
category: Python Scripting
categoryUrl: /tutorials/python-scripting/
permalink: /tutorials/python-scripting/course-packages/index.html
---

### os — environment and process context (built in)
```python
import os
print(os.getcwd())
print(os.getenv('APP_ENV', 'dev'))
```
Do not print all environment variables because they may contain credentials.

### platform — host information (built in)
```python
import platform
print(platform.system(), platform.machine(), platform.python_version())
```
Use this to select compatible binaries.

### subprocess — execute commands (built in)
```python
import subprocess
result = subprocess.run(['df', '-h'], capture_output=True, text=True, check=True, timeout=10)
print(result.stdout)
```
Pass arguments as a list, avoid shell=True with external input, and handle CalledProcessError and TimeoutExpired.

### sys — interpreter and exit status (built in)
```python
import sys
print(sys.version_info.major)
sys.exit(0)
```
Nonzero exit codes signal failures to CI.

### psutil — resource monitoring
```python
import psutil
print(psutil.cpu_percent(interval=1))
print(psutil.virtual_memory().percent)
print(psutil.disk_usage('/').percent)
```
Values vary by host. Install with `python -m pip install psutil`.

### python-crontab — scheduled job definitions
```python
from crontab import CronTab
cron = CronTab(tab='')
job = cron.new(command='/usr/bin/true', comment='training')
job.setall('0 9 * * 1-5')
print(cron.render())
```
This renders an in-memory schedule only; it does not install a job. Use an absolute executable path and review schedules before deployment.

### Scapy — packet representation
```python
from scapy.all import IP, TCP
packet = IP(src='192.0.2.1', dst='192.0.2.2') / TCP(dport=443)
print(packet.summary())
```
This constructs a sample packet in memory; no network traffic is sent. Useful for learning protocol fields and analyzing authorized captures.

### requests and urllib3 — HTTP APIs
```python
import requests
response = requests.get('https://example.com', timeout=10)
response.raise_for_status()
print(response.status_code)
```
```python
import urllib3
http = urllib3.PoolManager(timeout=urllib3.Timeout(connect=3, read=5))
response = http.request('GET', 'https://example.com', retries=False)
print(response.status)
```
Expected 200 when reachable. Keep TLS verification enabled and use bounded timeouts.

### logging — operational logs (built in)
```python
import logging
logging.basicConfig(level=logging.INFO, format='%(levelname)s %(message)s')
logging.info('Health check completed')
```
Expected INFO Health check completed. Use logging rather than print for operational events; redact credentials.

### getpass — hidden interactive input (built in)
```python
from getpass import getpass
value = getpass('Enter a dummy lab value: ')
print('Input supplied:', bool(value))
```
Input is not echoed in a normal terminal. For unattended jobs use approved secret injection.

### boto3 — AWS SDK
```python
import boto3
sts = boto3.client('sts')
print(sts.get_caller_identity()['Account'])
```
Requires an authorized AWS credential profile. Use temporary credentials; do not hardcode keys. This is a read-only identity check.

### paramiko — SSH client
```python
import paramiko
client = paramiko.SSHClient()
client.load_system_host_keys()
client.set_missing_host_key_policy(paramiko.RejectPolicy())
# Replace lab-host with an authorized host already in known_hosts.
try:
    client.connect('lab-host', username='labuser', timeout=5)
    _, stdout, stderr = client.exec_command('hostname', timeout=5)
    print(stdout.read().decode().strip())
finally:
    client.close()
```
Requires lab SSH access and verified host keys. Never disable host verification to resolve connection errors.

### json — structured data (built in)
```python
import json
payload = json.dumps({'service': 'api', 'healthy': True})
print(json.loads(payload)['service'])
```
Expected api. Use json.load/dump for file objects.

### PyYAML — configuration
```python
import yaml
config = yaml.safe_load('service: api\nreplicas: 2\n')
print(config['replicas'])
```
Expected 2. Use safe_load for untrusted YAML and validate required fields.

### pandas — tabular automation
```python
import pandas as pd
from io import StringIO
frame = pd.read_csv(StringIO('host,cpu\nweb,25\ndb,92\n'))
print(frame.loc[frame.cpu >= 80, 'host'].tolist())
```
Expected ['db']. Useful for inventory and reporting.

### smtplib — email notifications (built in)
```python
from email.message import EmailMessage
msg = EmailMessage()
msg['From'] = 'monitor@example.invalid'
msg['To'] = 'ops@example.invalid'
msg['Subject'] = 'Lab alert'
msg.set_content('CPU threshold exceeded')
print(msg.as_string())
```
Constructs a message without sending. For approved SMTP delivery use smtplib.SMTP_SSL with a verified TLS context and configured credentials.
