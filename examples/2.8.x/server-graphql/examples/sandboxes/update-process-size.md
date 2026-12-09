```graphql
mutation {
    sandboxesUpdateProcessSize(
        sandboxId: "<SANDBOX_ID>",
        processId: "<PROCESS_ID>",
        cols: 1,
        rows: 1
    ) {
        _id
        command
        pty
        running
        exitCode
        cols
        rows
        startedAt
        endedAt
    }
}
```
