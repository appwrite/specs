```go
package main

import (
	"fmt"

	"github.com/appwrite/sdk-for-go/v7/appwrite"
	"github.com/appwrite/sdk-for-go/v7/documentsdb"
	"github.com/appwrite/sdk-for-go/v7/query"
)

func main() {
	client := appwrite.NewClient(
		appwrite.WithEndpoint("https://<REGION>.cloud.appwrite.io/v1"),
		appwrite.WithProject("<YOUR_PROJECT_ID>"),
		appwrite.WithKey("<YOUR_API_KEY>"),
	)

	service := documentsdb.New(client)

	response, err := service.DeleteDocuments(
		"<DATABASE_ID>",
		"<COLLECTION_ID>",
		service.WithDeleteDocumentsQueries([]string{
			query.Equal("$id", "<DOCUMENT_ID>"),
		}),
		service.WithDeleteDocumentsTransactionId("<TRANSACTION_ID>"),
	)
	fmt.Println(response, err)
}
```
