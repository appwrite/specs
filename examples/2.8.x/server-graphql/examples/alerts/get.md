```graphql
query {
    alertsGet(
        alertId: "<ALERT_ID>"
    ) {
        _id
        _createdAt
        _updatedAt
        monitorId
        projectId
        name
        status
        resolvedAt
        acknowledgedAt
        acknowledgedBy
        acknowledgedByName
        escalationId
        escalationStep
        escalationRound
        escalatesAt
        rules
        severity
        metric
        comparator
        threshold
        value
        peak
        type
        resourceType
        resourceId
        notifications
        latency
        result
    }
}
```
