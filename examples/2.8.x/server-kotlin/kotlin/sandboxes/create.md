```kotlin
import io.appwrite.Client
import io.appwrite.coroutines.CoroutineCallback
import io.appwrite.services.Sandboxes
import io.appwrite.enums.SandboxImage

val client = Client()
    .setEndpoint("https://<REGION>.cloud.appwrite.io/v1") // Your API Endpoint
    .setProject("<YOUR_PROJECT_ID>") // Your project ID
    .setKey("<YOUR_API_KEY>") // Your secret API key

val sandboxes = Sandboxes(client)

val response = sandboxes.create(
    sandboxId = "<SANDBOX_ID>",
    image = SandboxImage.NODE_22,
    specification = "s-0.5vcpu-512mb", // optional
    timeout = 0, // optional
    idleTimeout = 60, // optional
    variables = mapOf( "a" to "b" ) // optional
)
```
