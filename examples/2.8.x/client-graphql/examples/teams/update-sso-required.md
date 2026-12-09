```graphql
mutation {
    teamsUpdateSSORequired(
        teamId: "<TEAM_ID>",
        required: false
    ) {
        _id
        _createdAt
        _updatedAt
        name
        total
        prefs {
            data
        }
        ssoRequired
    }
}
```
