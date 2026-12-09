```python
from appwrite_console.client import Client
from appwrite_console.services.analytics import Analytics
from appwrite_console.models import AnalyticsGoal

client = Client()
client.set_endpoint('https://<REGION>.cloud.appwrite.io/v1') # Your API Endpoint
client.set_project('<YOUR_PROJECT_ID>') # Your project ID

analytics = Analytics(client)

result: AnalyticsGoal = analytics.get_goal(
    property_id = '<PROPERTY_ID>',
    goal_id = '<GOAL_ID>'
)

print(result.model_dump())
```
