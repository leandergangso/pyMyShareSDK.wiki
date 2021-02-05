# Use case

This program will create a job based on inputs.

```python
import os
import mysdk

# get TOKEN
TOKEN = os.environ('TOKEN')

# init instance
ms = mysdk.MySDK(TOKEN)

# create job
job = ms.create_job(leader='Someones name',
                    name='My new job',
                    date='2021.01.29',
                    location='google map',
                    participant_limit=10, 
                    hide=False, 
                )
```
