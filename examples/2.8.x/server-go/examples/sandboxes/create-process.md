```go
package main

import (
	"fmt"

	"github.com/appwrite/sdk-for-go/v7/appwrite"
	"github.com/appwrite/sdk-for-go/v7/sandboxes"
)

func main() {
	client := appwrite.NewClient(
		appwrite.WithEndpoint("https://<REGION>.cloud.appwrite.io/v1"),
		appwrite.WithProject("<YOUR_PROJECT_ID>"),
		appwrite.WithKey("<YOUR_API_KEY>"),
	)

	service := sandboxes.New(client)

	response, err := service.CreateProcess(
		"<SANDBOX_ID>",
		service.WithCreateProcessCommand("<COMMAND>"),
		service.WithCreateProcessPty(false),
		service.WithCreateProcessCols(1),
		service.WithCreateProcessRows(1),
	)
	fmt.Println(response, err)
}
```
