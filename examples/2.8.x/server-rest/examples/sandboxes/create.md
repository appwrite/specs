```http
POST /v1/sandboxes HTTP/1.1
Host: cloud.appwrite.io
Content-Type: application/json
Accept: application/json
X-Appwrite-Response-Format: 2.8.0
X-Appwrite-Project: <YOUR_PROJECT_ID>

{
  "sandboxId": "<SANDBOX_ID>",
  "image": "node-22",
  "specification": "s-0.5vcpu-512mb",
  "timeout": 0,
  "idleTimeout": 60,
  "variables": {}
}
```
