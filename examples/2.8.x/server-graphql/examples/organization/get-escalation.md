```graphql
query {
    organizationGetEscalation(
        escalationId: "<ESCALATION_ID>"
    ) {
        _id
        _createdAt
        _updatedAt
        name
        steps {
            delay
            roles
            userIds
        }
        repeat
    }
}
```
