```graphql
mutation {
    videosCreateRendition(
        videoId: "<VIDEO_ID>",
        profileId: "<PROFILE_ID>",
        output: "hls"
    ) {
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
```
