```http
PATCH /v1/project/videos/profiles/{profileId} HTTP/1.1
Host: cloud.appwrite.io
Content-Type: application/json
Accept: application/json
X-Appwrite-Response-Format: 2.8.0
X-Appwrite-Project: <YOUR_PROJECT_ID>

{
  "name": "<NAME>",
  "videoBitRate": 32000,
  "audioBitRate": 32000,
  "width": 16,
  "height": 16
}
```
