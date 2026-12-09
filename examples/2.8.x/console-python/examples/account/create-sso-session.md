```python
from appwrite_console.client import Client
from appwrite_console.services.account import Account

client = Client()
client.set_endpoint('https://<REGION>.cloud.appwrite.io/v1') # Your API Endpoint
client.set_project('<YOUR_PROJECT_ID>') # Your project ID

account = Account(client)

result: str = account.create_sso_session(
    provider_id = '<PROVIDER_ID>',
    success = 'https://example.com', # optional
    failure = 'https://example.com', # optional
    state = '<STATE>' # optional
)
```
