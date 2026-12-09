```graphql
mutation {
    proxyCreateRedirectRule(
        domain: "example.com",
        url: "https://example.com",
        statusCode: "301",
        resourceId: "<RESOURCE_ID>",
        resourceType: "site"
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
