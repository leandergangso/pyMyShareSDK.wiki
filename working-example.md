## Use case

This program will look for all your jobs on MyShare and print a list of users for each job who has signed on for that job.

```python
import mysdk
import os

# init instance
TOKEN = os.environ('TOKEN')
ms = mysdk.MySDK(TOKEN)

# create user obj
user = ms.user_login("EMAIL", "PASSWORD")

# get user's jobs
job_list = ms.get_jobs(user)

# print user list's
for job in job_list:
    print(ms.get_users(job.id))

# output: 
["firstname lastname", "name2"]
["firstname lastname", "name2"]
```

