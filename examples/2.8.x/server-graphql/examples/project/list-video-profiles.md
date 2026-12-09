```graphql
query {
    projectListVideoProfiles(
        queries: [],
        total: false
    ) {
        total
        profiles {
            _id
            _createdAt
            _updatedAt
            name
            codec
            videoBitRate
            audioBitRate
            width
            height
        }
    }
}
```
