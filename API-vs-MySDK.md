## Comparing workflow

With pure API:
```python
import requests
import os, json

# get TOKEN
TOKEN = os.environ("TOKEN")

# setup url's
base_url = f"https://api.myshare.today/key={TOKEN}"
user_login_url = "/userLogin"

# create data obj
data = {
    "username": "EMAIL",
    "pass": "PASSWORD"
}

# do request
res = requests.post(base_url+user_login_url, json=data)

# get retured json
user = res.json()
```

With MySDK:
```python
import mysdk
import os

# init instance
TOKEN = os.environ('TOKEN')
ms = mysdk.MySDK(TOKEN)

# create user obj
user = ms.user_login("EMAIL", "PASSWORD")
```