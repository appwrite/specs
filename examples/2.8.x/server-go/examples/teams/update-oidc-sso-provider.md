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

	response, err := service.UpdateOidcSsoProvider(
		"<TEAM_ID>",
		"<PROVIDER_ID>",
		"<NAME>",
		[]string{},
		"<CLIENT_ID>",
		service.WithUpdateOidcSsoProviderClientSecret("<CLIENT_SECRET>"),
		service.WithUpdateOidcSsoProviderEnabled(false),
	)
	fmt.Println(response, err)
}
```
