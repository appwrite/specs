```graphql
mutation {
    projectUpdateOAuth2Clerk(
        clientId: "<CLIENT_ID>",
        clientSecret: "<CLIENT_SECRET>",
        endpoint: "<ENDPOINT>",
        enabled: false
    ) {
        _id
        enabled
        clientId
        clientSecret
        endpoint
    }
}
```
