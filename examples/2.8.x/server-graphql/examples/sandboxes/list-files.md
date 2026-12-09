```graphql
query {
    sandboxesListFiles(
        sandboxId: "<SANDBOX_ID>",
        path: "<PATH>"
    ) {
        total
        files {
            name
            type
            size
        }
    }
}
```
