```graphql
query {
    videosGetThumbnail(
        videoId: "<VIDEO_ID>",
        thumbnailId: "<THUMBNAIL_ID>",
        width: 0,
        height: 0,
        output: "jpg"
    ) {
        status
    }
}
```
