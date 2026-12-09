```graphql
mutation {
    sandboxesCreate(
        sandboxId: "<SANDBOX_ID>",
        image: "node-22",
        specification: "s-0.5vcpu-512mb",
        timeout: 0,
        idleTimeout: 60,
        variables: "{}"
    ) {
        _id
        _createdAt
        _updatedAt
        image
        specification
        status
        url
        timeout
        idleTimeout
    }
}
```
