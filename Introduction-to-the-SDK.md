## Setup process

This example will show you how to setup your first instance.

> You will need to have gotten a TOKEN from MyShare API.  
> Tip: use *MySDK* as a dummy TOKEN for testing.

```python
import mysdk
import os

# get TOKEN from environment
TOKEN = os.environ('TOKEN')

# create instance of MySDK
ms = mysdk.MySDK(TOKEN)
```

> Tip: use [MCP](https://github.com/LeanderGangso/mcp) to help manage local environment variables.

## Whats next?

- Have you already [installed](https://github.com/LeanderGangso/pyMyShareSDK/wiki/installation) the library?

- We recommend you to check out the full [method list](https://github.com/LeanderGangso/pyMyShareSDK/wiki/Method-List), to see all the available methods.