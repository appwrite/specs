```python
from appwrite_console.client import Client
from appwrite_console.services.sandboxes import Sandboxes
from appwrite_console.models import Sandbox
from appwrite_console.enums.sandbox_image import SandboxImage

client = Client()
client.set_endpoint('https://<REGION>.cloud.appwrite.io/v1') # Your API Endpoint
client.set_project('<YOUR_PROJECT_ID>') # Your project ID

sandboxes = Sandboxes(client)

result: Sandbox = sandboxes.create(
    sandbox_id = '<SANDBOX_ID>',
    image = SandboxImage.NODE_22,
    specification = 's-0.5vcpu-512mb', # optional
    timeout = 0, # optional
    idle_timeout = 60, # optional
    variables = {} # optional
)

print(result.model_dump())
```
