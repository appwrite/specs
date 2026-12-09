```graphql
mutation {
    monitorsUpdateUsageMonitor(
        monitorId: "<MONITOR_ID>",
        name: "<NAME>",
        rules: ["{\"method\":\"greaterThan\", \"attribute\":\"network.outbound\", \"values\":[5000000000]}"],
        window: 3600,
        cooldown: 1800,
        enabled: true,
        notify: ["owner"],
        severity: "info",
        escalationId: "<ESCALATION_ID>"
    ) {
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
```
