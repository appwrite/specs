```go
package main

import (
	"fmt"

	"github.com/appwrite/sdk-for-go/v7/appwrite"
	"github.com/appwrite/sdk-for-go/v7/teams"
)

func main() {
	client := appwrite.NewClient(
		appwrite.WithEndpoint("https://<REGION>.cloud.appwrite.io/v1"),
		appwrite.WithProject("<YOUR_PROJECT_ID>"),
		appwrite.WithKey("<YOUR_API_KEY>"),
	)

	service := teams.New(client)

	response, err := service.CreateOidcSsoProvider(
		"<TEAM_ID>",
		"<NAME>",
		[]string{},
		"<CLIENT_ID>",
		"<CLIENT_SECRET>",
		service.WithCreateOidcSsoProviderEnabled(false),
	)
	fmt.Println(response, err)
}
```
