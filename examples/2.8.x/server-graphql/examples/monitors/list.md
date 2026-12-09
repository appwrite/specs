```graphql
query {
    monitorsList(
        queries: [],
        total: false
    ) {
        total
        monitors {
            _id
            _createdAt
            _updatedAt
            name
            projectId
            rules
            type
            resourceType
            resourceId
            window
            cooldown
            enabled
            notify
            escalationId
            severity
            status
            value
            evaluatedAt
            alertId
            triggeredAt
            interval
            timeout
            url
            method
            headers
            body
            domain
            record
            resolver
            host
            port
            tlsMode
            result
            latency
            code
            certificateExpiresAt
        }
    }
}
```
