```graphql
mutation {
    analyticsUpdateGoal(
        propertyId: "<PROPERTY_ID>",
        goalId: "<GOAL_ID>",
        name: "<NAME>",
        type: "event",
        eventName: "<EVENT_NAME>",
        pagePath: "<PAGE_PATH>",
        queries: []
    ) {
        _id
        _createdAt
        _updatedAt
        propertyId
        name
        type
        eventName
        pagePath
        queries
    }
}
```
