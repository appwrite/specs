```http
PUT /v1/account/recovery/otp HTTP/1.1
Host: cloud.appwrite.io
Content-Type: application/json
Accept: application/json
X-Appwrite-Response-Format: 2.8.0
X-Appwrite-Project: <YOUR_PROJECT_ID>

{
  "tokenId": "<TOKEN_ID>",
  "secret": "<SECRET>",
  "password": "password"
}
```
