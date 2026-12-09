```http
POST /v1/analytics/properties/{propertyId}/goals HTTP/1.1
Host: cloud.appwrite.io
Content-Type: application/json
Accept: application/json
X-Appwrite-Response-Format: 2.8.0
X-Appwrite-Project: <YOUR_PROJECT_ID>

{
  "goalId": "<GOAL_ID>",
  "name": "<NAME>",
  "type": "event",
  "eventName": "<EVENT_NAME>",
  "pagePath": "<PAGE_PATH>",
  "queries": []
}
```
