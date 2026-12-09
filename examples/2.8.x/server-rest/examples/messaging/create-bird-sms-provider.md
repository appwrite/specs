```http
POST /v1/messaging/providers/bird-sms HTTP/1.1
Host: cloud.appwrite.io
Content-Type: application/json
Accept: application/json
X-Appwrite-Response-Format: 2.8.0
X-Appwrite-Project: <YOUR_PROJECT_ID>

{
  "providerId": "<PROVIDER_ID>",
  "name": "<NAME>",
  "from": "<FROM>",
  "apiKey": "<API_KEY>",
  "enabled": false
}
```
