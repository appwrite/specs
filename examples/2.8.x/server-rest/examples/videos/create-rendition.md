```http
POST /v1/videos/{videoId}/renditions HTTP/1.1
Host: cloud.appwrite.io
Content-Type: application/json
Accept: application/json
X-Appwrite-Response-Format: 2.8.0
X-Appwrite-Project: <YOUR_PROJECT_ID>

{
  "profileId": "<PROFILE_ID>",
  "output": "hls"
}
```
