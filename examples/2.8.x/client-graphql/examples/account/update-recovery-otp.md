```graphql
mutation {
    accountUpdateRecoveryOTP(
        tokenId: "<TOKEN_ID>",
        secret: "<SECRET>",
        password: "password"
    ) {
        _id
        _createdAt
        userId
        secret
        expire
        phrase
    }
}
```
