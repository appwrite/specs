```graphql
mutation {
    analyticsCreateProperty(
        propertyId: "<PROPERTY_ID>",
        name: "<NAME>",
        domain: "<DOMAIN>",
        enabled: false,
        allowedOrigins: [],
        identifyUsers: false,
        type: "web"
    ) {
        _id
        _createdAt
        _updatedAt
        name
        domain
        enabled
        allowedOrigins
        type
        identifyUsers
        accessedAt
        firstAccessedAt
    }
}
```
