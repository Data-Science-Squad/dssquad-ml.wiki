This sample Python script uses environment variables to prevent sensitive information from being exposed in code. This is recommended for local development and is required for production deployments.

```
import os
import mysql.connector

os.environ["CASKEY5_USERNAME"] = "my_database_username"
os.environ["CASKEY5_PASSWORD"] = "my_database_password"
os.environ["CASKEY5_HOST"] = "host_ip"

db_uid = os.getenv('CASKEY5_USERNAME')
db_pwd = os.getenv('CASKEY5_PASSWORD')
db_host = os.getenv('CASKEY5_HOST')

cnx = mysql.connector.connect(user=db_uid, password=db_pwd, host=db_host, database='caskey5_buffaloCrime')

cnx.close()
```