```graphql
query {
    videosListRenditions(
        videoId: "<VIDEO_ID>",
        queries: [],
        total: false
    ) {
        total
        renditions {
            _id
            _createdAt
            _updatedAt
            videoId
            profileId
            name
            startedAt
            endedAt
            width
            height
            videoBitRate
            audioBitRate
            targetDuration
            status
            error
            progress
            output
            codec
            size
        }
    }
}
```
