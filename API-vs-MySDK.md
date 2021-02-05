# Comparing workflow

With API:

```python
import os
import requests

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

# make request
res = requests.post(base_url+create_job_url, json=data)

# get retured json
result = res.json()
```

With MySDK:

```python
import mysdk
import os

# get TOKEN
TOKEN = os.environ('TOKEN')

# init instance
ms = mysdk.MySDK(TOKEN)

# create job
result = ms.create_job("NAME", "DATE")
```
