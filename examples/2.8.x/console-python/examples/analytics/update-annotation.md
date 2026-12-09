```python
from appwrite_console.client import Client
from appwrite_console.services.analytics import Analytics
from appwrite_console.models import AnalyticsAnnotation

client = Client()
client.set_endpoint('https://<REGION>.cloud.appwrite.io/v1') # Your API Endpoint
client.set_project('<YOUR_PROJECT_ID>') # Your project ID

analytics = Analytics(client)

result: AnalyticsAnnotation = analytics.update_annotation(
    property_id = '<PROPERTY_ID>',
    annotation_id = '<ANNOTATION_ID>',
    date = '2020-10-15T06:38:00.000+00:00', # optional
    content = '<CONTENT>' # optional
)

print(result.model_dump())
```
