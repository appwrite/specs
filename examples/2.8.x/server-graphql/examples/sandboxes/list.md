```graphql
query {
    sandboxesList(
        queries: [],
        total: false
    ) {
        total
        sandboxes {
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
}
```
