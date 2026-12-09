```graphql
query {
    logsGet(
        logId: "<LOG_ID>",
        resourceType: "functions",
        resourceId: "<RESOURCE_ID>"
    ) {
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
```
