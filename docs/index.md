# backend-svc

backend-svc of some svc

## Install

```bash
aws codeartifact login --tool pip --domain <domain> --repository <repository>
pip install backend-svc
```

## Usage

```python
from backend_svc import greet

print(greet("Backstage"))
```
