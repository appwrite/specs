```http
POST /v1/videos HTTP/1.1
Host: cloud.appwrite.io
Content-Type: application/json
Accept: application/json
X-Appwrite-Response-Format: 2.8.0
X-Appwrite-Project: <YOUR_PROJECT_ID>

{
  "videoId": "<VIDEO_ID>",
  "bucketId": "<BUCKET_ID>",
  "fileId": "<FILE_ID>",
  "name": "<NAME>",
  "permissions": ["read(\"any\")"]
}
```
