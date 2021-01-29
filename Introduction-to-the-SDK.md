## Setup process

This example will show you how to setup your first instance.

> You will need to have gotten a TOKEN from MyShare API in order to use this library.

```python
import pyMyShareSDK
import os

# get TOKEN from environment
TOKEN = os.environ('TOKEN')

# create instance of MSDK
msdk = pyMyShareSDK.MSDK(TOKEN, ...)

# make a call to the API
msdk.METHOD_NAME(parameter, ...)

# get last call result
result = msdk.last_result()
```

> Tip: use [MCP](https://github.com/LeanderGangso/mcp) to help manage local environment variables.

## Whats next?

Have you already [installed](https://github.com/LeanderGangso/pyMyShareSDK/wiki/installation) the library?

You can go ahead and check out any of these pages:

- ...