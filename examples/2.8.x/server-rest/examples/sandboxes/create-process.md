```http
POST /v1/sandboxes/{sandboxId}/processes HTTP/1.1
Host: cloud.appwrite.io
Content-Type: application/json
Accept: application/json
X-Appwrite-Response-Format: 2.8.0
X-Appwrite-Project: <YOUR_PROJECT_ID>

{
  "command": "<COMMAND>",
  "pty": false,
  "cols": 1,
  "rows": 1
}
```
