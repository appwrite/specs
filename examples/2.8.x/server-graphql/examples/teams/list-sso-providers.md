```graphql
query {
    teamsListSSOProviders(
        teamId: "<TEAM_ID>",
        queries: [],
        total: false
    ) {
        total
        providers {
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
}
```
