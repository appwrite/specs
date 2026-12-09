```python
from appwrite_console.client import Client
from appwrite_console.services.account import Account
from appwrite_console.models import Credit

client = Client()
client.set_endpoint('https://<REGION>.cloud.appwrite.io/v1') # Your API Endpoint
client.set_project('<YOUR_PROJECT_ID>') # Your project ID

account = Account(client)

result: Credit = account.create_reward(
    reward_id = 'github',
    organization_id = '<ORGANIZATION_ID>'
)

print(result.model_dump())
```
