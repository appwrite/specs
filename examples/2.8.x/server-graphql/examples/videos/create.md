```graphql
mutation {
    videosCreate(
        videoId: "<VIDEO_ID>",
        bucketId: "<BUCKET_ID>",
        fileId: "<FILE_ID>",
        name: "<NAME>",
        permissions: ["read(\"any\")"]
    ) {
        _id
        _createdAt
        _updatedAt
        _permissions
        bucketId
        fileId
        name
        size
        format
        duration
        width
        height
        aspectRatio
        videoCodec
        videoFormat
        videoFormatProfile
        videoBitRate
        videoFrameRate
        videoFrameRateMode
        audioCodec
        audioFormat
        audioBitRate
        audioSampleRate
        timelineStatus
        timelineError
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
