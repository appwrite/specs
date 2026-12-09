```python
from appwrite_console.client import Client
from appwrite_console.services.teams import Teams
from appwrite_console.models import SsoDomain

client = Client()
client.set_endpoint('https://<REGION>.cloud.appwrite.io/v1') # Your API Endpoint
client.set_project('<YOUR_PROJECT_ID>') # Your project ID

teams = Teams(client)

result: SsoDomain = teams.update_sso_domain_status(
    team_id = '<TEAM_ID>',
    domain_id = '<DOMAIN_ID>'
)

print(result.model_dump())
```
