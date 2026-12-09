```graphql
query {
    analyticsListMetrics(
        propertyId: "<PROPERTY_ID>",
        queries: [],
        interval: "1h",
        dimensions: [],
        propKey: "<PROP_KEY>",
        goalId: "<GOAL_ID>",
        dateRange: "<DATE_RANGE>",
        startAt: "2020-10-15T06:38:00.000+00:00",
        endAt: "2020-10-15T06:38:00.000+00:00",
        limit: 1,
        total: false
    ) {
        total
        metrics {
            value
            date
            visitors
            sessions
            pageviews
            events
            users
            firstSeen
            lastSeen
            visits
            bounceRate
            visitDuration
            viewsPerVisit
            scrollDepth
            engagementTime
            goalId
            conversions
            conversionEvents
            conversionRate
        }
        startAt
        endAt
    }
}
```
