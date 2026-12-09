```graphql
mutation {
    teamsUpdateSSODomainStatus(
        teamId: "<TEAM_ID>",
        domainId: "<DOMAIN_ID>"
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
