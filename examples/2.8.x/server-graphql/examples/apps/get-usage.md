```graphql
query {
    appsGetUsage(
        appId: "<APP_ID>",
        range: "24h"
    ) {
        range
        installationsTotal
        usersTotal
        installations {
            value
            date
        }
        users {
            value
            date
        }
    }
}
```
