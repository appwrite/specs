```python
from appwrite_console.client import Client
from appwrite_console.services.sandboxes import Sandboxes
from appwrite_console.models import SandboxProcess

client = Client()
client.set_endpoint('https://<REGION>.cloud.appwrite.io/v1') # Your API Endpoint
client.set_project('<YOUR_PROJECT_ID>') # Your project ID

sandboxes = Sandboxes(client)

result: SandboxProcess = sandboxes.update_process_size(
    sandbox_id = '<SANDBOX_ID>',
    process_id = '<PROCESS_ID>',
    cols = 1,
    rows = 1
)

print(result.model_dump())
```
