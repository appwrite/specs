```graphql
query {
    analyticsGetGoal(
        propertyId: "<PROPERTY_ID>",
        goalId: "<GOAL_ID>"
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
