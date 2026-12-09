```http
POST /v1/waf/rules/challenge HTTP/1.1
Host: cloud.appwrite.io
Content-Type: application/json
Accept: application/json
X-Appwrite-Response-Format: 2.8.0
X-Appwrite-Project: <YOUR_PROJECT_ID>

{
  "ruleId": "<RULE_ID>",
  "resourceType": "api",
  "resourceId": "<RESOURCE_ID>",
  "name": "<NAME>",
  "description": "<DESCRIPTION>",
  "challengeType": "compute",
  "priority": -100000,
  "enabled": false,
  "conditions": [],
  "difficulty": 1,
  "ttl": 900,
  "password": "password",
  "attempts": 1,
  "attemptsInterval": 60,
  "schedule": {}
}
```
