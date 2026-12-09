```graphql
mutation {
    proxyUpdateRuleStatus(
        ruleId: "<RULE_ID>"
    ) {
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
```
