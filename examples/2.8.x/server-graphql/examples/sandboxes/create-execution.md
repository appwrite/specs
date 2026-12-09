```graphql
mutation {
    sandboxesCreateExecution(
        sandboxId: "<SANDBOX_ID>",
        command: "<COMMAND>",
        timeout: 1
    ) {
        exitCode
        stdout
        stderr
        truncated
        duration
    }
}
```
