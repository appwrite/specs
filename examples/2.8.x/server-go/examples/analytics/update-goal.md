```go
package main

import (
	"fmt"

	"github.com/appwrite/sdk-for-go/v7/analytics"
	"github.com/appwrite/sdk-for-go/v7/appwrite"
)

func main() {
	client := appwrite.NewClient(
		appwrite.WithEndpoint("https://<REGION>.cloud.appwrite.io/v1"),
		appwrite.WithProject("<YOUR_PROJECT_ID>"),
		appwrite.WithKey("<YOUR_API_KEY>"),
	)

	service := analytics.New(client)

	response, err := service.UpdateGoal(
		"<PROPERTY_ID>",
		"<GOAL_ID>",
		service.WithUpdateGoalName("<NAME>"),
		service.WithUpdateGoalType("event"),
		service.WithUpdateGoalEventName("<EVENT_NAME>"),
		service.WithUpdateGoalPagePath("<PAGE_PATH>"),
		service.WithUpdateGoalQueries([]string{}),
	)
	fmt.Println(response, err)
}
```
