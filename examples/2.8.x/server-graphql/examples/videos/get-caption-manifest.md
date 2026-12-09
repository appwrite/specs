```graphql
query {
    videosGetCaptionManifest(
        videoId: "<VIDEO_ID>",
        output: "hls",
        captionId: "<CAPTION_ID>"
    ) {
        status
    }
}
```
