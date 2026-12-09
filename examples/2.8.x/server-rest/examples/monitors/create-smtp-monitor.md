```http
POST /v1/monitors/smtp HTTP/1.1
Host: cloud.appwrite.io
Content-Type: application/json
Accept: application/json
X-Appwrite-Response-Format: 2.8.0
X-Appwrite-Project: <YOUR_PROJECT_ID>

{
  "monitorId": "<MONITOR_ID>",
  "name": "<NAME>",
  "host": "smtp.example.com",
  "port": 587,
  "tlsMode": "none",
  "rules": ["{\"method\":\"or\", \"values\":[{\"method\":\"lessThan\", \"attribute\":\"certificateDays\", \"values\":[14]}, {\"method\":\"greaterThan\", \"attribute\":\"latency\", \"values\":[2000]}]}"],
  "interval": 60,
  "timeout": 10,
  "cooldown": 300,
  "enabled": true,
  "notify": ["owner"],
  "severity": "info",
  "escalationId": "<ESCALATION_ID>"
}
```
