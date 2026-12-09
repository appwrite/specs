```python
from appwrite_console.client import Client
from appwrite_console.services.apps import Apps
from appwrite_console.models import UsageApp
from appwrite_console.enums.usage_range import UsageRange

client = Client()
client.set_endpoint('https://<REGION>.cloud.appwrite.io/v1') # Your API Endpoint
client.set_project('<YOUR_PROJECT_ID>') # Your project ID

apps = Apps(client)

result: UsageApp = apps.get_usage(
    app_id = '<APP_ID>',
    range = UsageRange.TWENTY_FOUR_HOURS # optional
)

print(result.model_dump())
```
