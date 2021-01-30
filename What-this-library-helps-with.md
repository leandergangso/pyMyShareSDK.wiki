## What this library helps with

Here you will see two code blocks. The first one is what you would have had to type if you used the API dirrectly, while the second is what you need to write with the MySDK library.

With pure API:
```python
import requests
import os, json

# get TOKEN
TOKEN = os.environ("TOKEN")

# setup url's
base_url = "https://api.myshare.today"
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