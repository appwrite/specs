```graphql
query {
    sandboxesGetProcessOutput(
        sandboxId: "<SANDBOX_ID>",
        processId: "<PROCESS_ID>",
        offset: 0,
        wait: 0
    ) {
        data
        offset
        nextOffset
        running
        exitCode
    }
}
```
