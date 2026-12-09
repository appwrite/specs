```graphql
query {
    teamsGetSSOProvider(
        teamId: "<TEAM_ID>",
        providerId: "<PROVIDER_ID>"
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
