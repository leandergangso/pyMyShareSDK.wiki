## Comparing workflow

With pure API:
```python
import requests
import os, json

# get TOKEN
TOKEN = os.environ("TOKEN")

# setup url's
base_url = f"https://api.myshare.today/key={TOKEN}"
create_job_url = "/createJob"

# create data obj
data = {
    "name": "VALUE",
    "date": "DATETIME"
}

# do request
res = requests.post(base_url+create_job_url, json=data)

# get retured json
status = res.json()
```

With MySDK:
```python
import mysdk
import os

# init instance
TOKEN = os.environ('TOKEN')
ms = mysdk.MySDK(TOKEN)

# create user obj
status = ms.create_job("EMAIL", "PASSWORD")
```