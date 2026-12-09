```http
POST /v1/monitors/tcp HTTP/1.1
Host: cloud.appwrite.io
Content-Type: application/json
Accept: application/json
X-Appwrite-Response-Format: 2.8.0
X-Appwrite-Project: <YOUR_PROJECT_ID>

{
  "monitorId": "<MONITOR_ID>",
  "name": "<NAME>",
  "host": "db.example.com",
  "port": 5432,
  "rules": ["{\"method\":\"greaterThan\", \"attribute\":\"latency\", \"values\":[1000]}"],
  "interval": 60,
  "timeout": 10,
  "cooldown": 300,
  "enabled": true,
  "notify": ["owner"],
  "severity": "info",
  "escalationId": "<ESCALATION_ID>"
}
```
