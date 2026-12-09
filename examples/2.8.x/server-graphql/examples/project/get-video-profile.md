```graphql
query {
    projectGetVideoProfile(
        profileId: "<PROFILE_ID>"
    ) {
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
```
