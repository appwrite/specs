```graphql
mutation {
    messagingCreateBirdSMSProvider(
        providerId: "<PROVIDER_ID>",
        name: "<NAME>",
        from: "<FROM>",
        apiKey: "<API_KEY>",
        enabled: false
    ) {
        _id
        _createdAt
        _updatedAt
        name
        provider
        enabled
        type
        credentials
        options
    }
}
```
