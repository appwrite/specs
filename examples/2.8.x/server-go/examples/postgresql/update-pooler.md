```go
package main

import (
	"fmt"

	"github.com/appwrite/sdk-for-go/v7/appwrite"
	"github.com/appwrite/sdk-for-go/v7/postgresql"
)

func main() {
	client := appwrite.NewClient(
		appwrite.WithEndpoint("https://<REGION>.cloud.appwrite.io/v1"),
		appwrite.WithProject("<YOUR_PROJECT_ID>"),
		appwrite.WithKey("<YOUR_API_KEY>"),
	)

	service := postgresql.New(client)

	response, err := service.UpdatePooler(
		"<DATABASE_ID>",
		service.WithUpdatePoolerMode("transaction"),
		service.WithUpdatePoolerMaxConnections(10),
		service.WithUpdatePoolerDefaultPoolSize(1),
		service.WithUpdatePoolerReadWriteSplitting(false),
	)
	fmt.Println(response, err)
}
```
