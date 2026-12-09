```graphql
query {
    analyticsListGoals(
        propertyId: "<PROPERTY_ID>",
        queries: [],
        search: "<SEARCH>",
        total: false
    ) {
        total
        goals {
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
}
```
