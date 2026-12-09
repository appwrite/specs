```graphql
mutation {
    teamsCreateSSODomain(
        teamId: "<TEAM_ID>",
        domain: "example.com"
    ) {
        _id
        _createdAt
        _updatedAt
        teamId
        domain
        status
        recordName
        recordValue
    }
}
```
