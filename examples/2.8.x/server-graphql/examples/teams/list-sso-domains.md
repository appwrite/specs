```graphql
query {
    teamsListSSODomains(
        teamId: "<TEAM_ID>",
        queries: [],
        total: false
    ) {
        total
        domains {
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
}
```
