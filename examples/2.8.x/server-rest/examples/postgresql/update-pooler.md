```http
PATCH /v1/postgresql/{databaseId}/pooler HTTP/1.1
Host: cloud.appwrite.io
Content-Type: application/json
Accept: application/json
X-Appwrite-Response-Format: 2.8.0
X-Appwrite-Project: <YOUR_PROJECT_ID>

{
  "mode": "transaction",
  "maxConnections": 10,
  "defaultPoolSize": 1,
  "readWriteSplitting": false
}
```
