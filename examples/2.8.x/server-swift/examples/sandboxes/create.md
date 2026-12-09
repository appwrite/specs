```swift
import Appwrite
import AppwriteEnums

let client = Client()
    .setEndpoint("https://<REGION>.cloud.appwrite.io/v1") // Your API Endpoint
    .setProject("<YOUR_PROJECT_ID>") // Your project ID
    .setKey("<YOUR_API_KEY>") // Your secret API key

let sandboxes = Sandboxes(client)

let sandbox = try await sandboxes.create(
    sandboxId: "<SANDBOX_ID>",
    image: .node22,
    specification: "s-0.5vcpu-512mb", // optional
    timeout: 0, // optional
    idleTimeout: 60, // optional
    variables: [:] // optional
)

```
