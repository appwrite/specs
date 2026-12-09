```graphql
mutation {
    sandboxesCreateProcess(
        sandboxId: "<SANDBOX_ID>",
        command: "<COMMAND>",
        pty: false,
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
