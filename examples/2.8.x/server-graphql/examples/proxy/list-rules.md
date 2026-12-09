```graphql
query {
    proxyListRules(
        queries: [],
        total: false
    ) {
        total
        rules {
            _id
            _createdAt
            _updatedAt
            domain
            type
            trigger
            redirectUrl
            redirectStatusCode
            deploymentId
            deploymentResourceType
            deploymentResourceId
            deploymentVcsProviderBranch
            status
            logs
            renewAt
            expireAt
            certificateStatus
            records {
                _id
                _createdAt
                _updatedAt
                type
                name
                expected
                current
                regions {
                    id
                    name
                    status
                    current
                }
                status
                message
                required
            }
            protocol
        }
    }
}
```
