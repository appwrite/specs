```graphql
query {
    logsList(
        resourceType: "functions",
        resourceId: "<RESOURCE_ID>",
        queries: [],
        total: false
    ) {
        total
        logs {
            _id
            resourceType
            resourceId
            resourceInternalId
            deploymentId
            region
            timestamp
            stream
            message
        }
    }
}
```
