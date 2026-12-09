```python
from appwrite_console.client import Client
from appwrite_console.services.sandboxes import Sandboxes
from appwrite_console.models import SandboxProcess

client = Client()
client.set_endpoint('https://<REGION>.cloud.appwrite.io/v1') # Your API Endpoint
client.set_project('<YOUR_PROJECT_ID>') # Your project ID

sandboxes = Sandboxes(client)

result: SandboxProcess = sandboxes.create_process(
    sandbox_id = '<SANDBOX_ID>',
    command = '<COMMAND>', # optional
    pty = False, # optional
    cols = 1, # optional
    rows = 1 # optional
)

print(result.model_dump())
```
