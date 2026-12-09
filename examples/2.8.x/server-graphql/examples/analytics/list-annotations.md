```graphql
query {
    analyticsListAnnotations(
        propertyId: "<PROPERTY_ID>",
        queries: [],
        total: false
    ) {
        total
        annotations {
            _id
            _createdAt
            _updatedAt
            propertyId
            date
            content
            userId
        }
    }
}
```
