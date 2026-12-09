```python
from appwrite_console.client import Client
from appwrite_console.services.sandboxes import Sandboxes

client = Client()
client.set_endpoint('https://<REGION>.cloud.appwrite.io/v1') # Your API Endpoint
client.set_project('<YOUR_PROJECT_ID>') # Your project ID

sandboxes = Sandboxes(client)

result = sandboxes.create_process_input(
    sandbox_id = '<SANDBOX_ID>',
    process_id = '<PROCESS_ID>',
    data = '<DATA>'
)
```
