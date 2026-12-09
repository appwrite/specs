```graphql
query {
    videosListCaptions(
        videoId: "<VIDEO_ID>",
        queries: [],
        total: false
    ) {
        total
        captions {
            _id
            _createdAt
            _updatedAt
            videoId
            bucketId
            fileId
            name
            language
            default
            embedded
            targetDuration
            status
            error
            size
        }
    }
}
```
