```http
PATCH /v1/proxy/rules/{ruleId}/function HTTP/1.1
Host: cloud.appwrite.io
Content-Type: application/json
Accept: application/json
X-Appwrite-Response-Format: 2.8.0
X-Appwrite-Project: <YOUR_PROJECT_ID>

{
  "functionId": "<FUNCTION_ID>",
  "branch": "<BRANCH>"
}
```
