```graphql
mutation {
    postgresqlUpdatePooler(
        databaseId: "<DATABASE_ID>",
        mode: "transaction",
        maxConnections: 10,
        defaultPoolSize: 1,
        readWriteSplitting: false
    ) {
        enabled
        mode
        maxConnections
        defaultPoolSize
        port
        readWriteSplitting
    }
}
```
