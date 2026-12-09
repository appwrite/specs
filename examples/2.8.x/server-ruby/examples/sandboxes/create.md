```ruby
require 'appwrite'

include Appwrite
include Appwrite::Enums

client = Client.new
    .set_endpoint('https://<REGION>.cloud.appwrite.io/v1') # Your API Endpoint
    .set_project('<YOUR_PROJECT_ID>') # Your project ID
    .set_key('<YOUR_API_KEY>') # Your secret API key

sandboxes = Sandboxes.new(client)

result = sandboxes.create(
    sandbox_id: '<SANDBOX_ID>',
    image: SandboxImage::NODE_22,
    specification: 's-0.5vcpu-512mb', # optional
    timeout: 0, # optional
    idle_timeout: 60, # optional
    variables: {} # optional
)
```
