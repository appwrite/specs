```http
PATCH /v1/videos/{videoId}/captions/{captionId} HTTP/1.1
Host: cloud.appwrite.io
Content-Type: application/json
Accept: application/json
X-Appwrite-Response-Format: 2.8.0
X-Appwrite-Project: <YOUR_PROJECT_ID>

{
  "bucketId": "<BUCKET_ID>",
  "fileId": "<FILE_ID>",
  "name": "<NAME>",
  "language": "aar",
  "default": false
}
```
