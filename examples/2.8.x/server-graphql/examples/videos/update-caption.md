```graphql
mutation {
    videosUpdateCaption(
        videoId: "<VIDEO_ID>",
        captionId: "<CAPTION_ID>",
        bucketId: "<BUCKET_ID>",
        fileId: "<FILE_ID>",
        name: "<NAME>",
        language: "aar",
        default: false
    ) {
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
```
