```csharp
using Appwrite;
using Appwrite.Enums;
using Appwrite.Models;
using Appwrite.Services;

Client client = new Client()
    .SetEndpoint("https://<REGION>.cloud.appwrite.io/v1") // Your API Endpoint
    .SetProject("<YOUR_PROJECT_ID>") // Your project ID
    .SetKey("<YOUR_API_KEY>"); // Your secret API key

Sandboxes sandboxes = new Sandboxes(client);

Appwrite.Models.Sandbox result = await sandboxes.Create(
    sandboxId: "<SANDBOX_ID>",
    image: SandboxImage.Node22,
    specification: "s-0.5vcpu-512mb", // optional
    timeout: 0, // optional
    idleTimeout: 60, // optional
    variables: [object] // optional
);

```
