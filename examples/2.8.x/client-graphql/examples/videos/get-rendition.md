```graphql
query {
    videosGetRendition(
        videoId: "<VIDEO_ID>",
        renditionId: "<RENDITION_ID>"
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
