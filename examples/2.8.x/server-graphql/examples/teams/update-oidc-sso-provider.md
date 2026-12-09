```graphql
mutation {
    teamsUpdateOidcSsoProvider(
        teamId: "<TEAM_ID>",
        providerId: "<PROVIDER_ID>",
        name: "<NAME>",
        roles: [],
        clientId: "<CLIENT_ID>",
        clientSecret: "<CLIENT_SECRET>",
        enabled: false
    ) {
        _id
        _createdAt
        _updatedAt
        teamId
        type
        name
        roles
        enabled
        oidcClientId
        oidcClientSecretSet
        oidcWellKnownURL
        oidcAuthorizationURL
        oidcTokenURL
        oidcUserInfoURL
    }
}
```
