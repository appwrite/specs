```graphql
query {
    sandboxesGet(
        sandboxId: "<SANDBOX_ID>"
    ) {
        _id
        _createdAt
        _updatedAt
        image
        specification
        status
        url
        timeout
        idleTimeout
    }
}
```
