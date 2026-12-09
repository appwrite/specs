```graphql
mutation {
    monitorsUpdateHttpMonitor(
        monitorId: "<MONITOR_ID>",
        name: "<NAME>",
        url: "https://api.example.com/health",
        method: "GET",
        headers: "{\"Authorization\":\"Bearer <TOKEN>\"}",
        body: "<BODY>",
        rules: ["{\"method\":\"or\", \"values\":[{\"method\":\"notBetween\", \"attribute\":\"statusCode\", \"values\":[200, 299]}, {\"method\":\"greaterThan\", \"attribute\":\"latency\", \"values\":[2000]}]}"],
        interval: 60,
        timeout: 10,
        cooldown: 300,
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
