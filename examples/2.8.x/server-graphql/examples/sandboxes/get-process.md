```graphql
query {
    sandboxesGetProcess(
        sandboxId: "<SANDBOX_ID>",
        processId: "<PROCESS_ID>"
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
