```http
POST /v1/monitors/usage HTTP/1.1
Host: cloud.appwrite.io
Content-Type: application/json
Accept: application/json
X-Appwrite-Response-Format: 2.8.0
X-Appwrite-Project: <YOUR_PROJECT_ID>

{
  "monitorId": "<MONITOR_ID>",
  "name": "<NAME>",
  "rules": ["{\"method\":\"greaterThan\", \"attribute\":\"network.outbound\", \"values\":[5000000000]}"],
  "window": 3600,
  "cooldown": 1800,
  "enabled": true,
  "notify": ["owner"],
  "severity": "info",
  "escalationId": "<ESCALATION_ID>"
}
```
