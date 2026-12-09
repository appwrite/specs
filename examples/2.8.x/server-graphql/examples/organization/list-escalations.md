```graphql
query {
    organizationListEscalations(
        queries: [],
        total: false
    ) {
        total
        escalations {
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
}
```
