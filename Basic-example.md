## Use case

This program will take a user and get all their jobs, then get a list of users for each job.

```python
import mysdk
import os

# init instance
TOKEN = os.environ('TOKEN')
ms = mysdk.MySDK(TOKEN)

# create user obj
user = ms.user_login("EMAIL", "PASSWORD")

# get user jobs
job_list = ms.get_jobs(user)

# print user list for each job
for job in job_list:
    print(ms.get_users(job.id))

# output: 
["name1", "name6"] # job.1
["name4", "name2"] # job.2
```

