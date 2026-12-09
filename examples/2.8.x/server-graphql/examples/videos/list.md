```graphql
query {
    videosList(
        queries: [],
        total: false
    ) {
        total
        videos {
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
}
```
