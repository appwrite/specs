```graphql
mutation {
    projectCreateVideoProfile(
        profileId: "<PROFILE_ID>",
        name: "<NAME>",
        videoBitRate: 32000,
        audioBitRate: 32000,
        width: 16,
        height: 16,
        codec: "h264"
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
