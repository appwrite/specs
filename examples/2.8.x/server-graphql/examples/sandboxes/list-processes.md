```graphql
query {
    sandboxesListProcesses(
        sandboxId: "<SANDBOX_ID>"
    ) {
        total
        processes {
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
}
```
