```python
from appwrite_console.client import Client
from appwrite_console.services.tables_db import TablesDB
from appwrite_console.models import RowList
from appwrite_console.query import Query

client = Client()
client.set_endpoint('https://<REGION>.cloud.appwrite.io/v1') # Your API Endpoint
client.set_project('<YOUR_PROJECT_ID>') # Your project ID

tables_db = TablesDB(client)

result: RowList = tables_db.delete_rows(
    database_id = '<DATABASE_ID>',
    table_id = '<TABLE_ID>',
    queries = [
        Query.equal('$id', '<ROW_ID>')
    ], # optional
    transaction_id = '<TRANSACTION_ID>' # optional
)

print(result.model_dump())
```
