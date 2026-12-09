```python
from appwrite_console.client import Client
from appwrite_console.services.sandboxes import Sandboxes
from appwrite_console.input_file import InputFile
from appwrite_console.models import SandboxFile

client = Client()
client.set_endpoint('https://<REGION>.cloud.appwrite.io/v1') # Your API Endpoint
client.set_project('<YOUR_PROJECT_ID>') # Your project ID

sandboxes = Sandboxes(client)

result: SandboxFile = sandboxes.create_file(
    sandbox_id = '<SANDBOX_ID>',
    path = '<PATH>',
    file = InputFile.from_path('file.png')
)

print(result.model_dump())
```
