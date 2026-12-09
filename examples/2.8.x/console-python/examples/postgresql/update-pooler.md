```python
from appwrite_console.client import Client
from appwrite_console.services.postgresql import Postgresql
from appwrite_console.models import DedicatedDatabasePooler

client = Client()
client.set_endpoint('https://<REGION>.cloud.appwrite.io/v1') # Your API Endpoint
client.set_project('<YOUR_PROJECT_ID>') # Your project ID

postgresql = Postgresql(client)

result: DedicatedDatabasePooler = postgresql.update_pooler(
    database_id = '<DATABASE_ID>',
    mode = 'transaction', # optional
    max_connections = 10, # optional
    default_pool_size = 1, # optional
    read_write_splitting = False # optional
)

print(result.model_dump())
```
