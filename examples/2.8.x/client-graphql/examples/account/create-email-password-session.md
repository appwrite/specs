```graphql
mutation {
    accountCreateEmailPasswordSession(
        email: "email@example.com",
        password: "password",
        duration: 60
    ) {
        _id
        _createdAt
        _updatedAt
        userId
        userName
        expire
        provider
        providerUid
        providerAccessToken
        providerAccessTokenExpiry
        providerRefreshToken
        ip
        osCode
        osName
        osVersion
        clientType
        clientCode
        clientName
        clientVersion
        clientEngine
        clientEngineVersion
        deviceName
        deviceBrand
        deviceModel
        countryCode
        countryName
        current
        factors
        secret
        mfaUpdatedAt
        city
        timeZone
        postalCode
        latitude
        longitude
        continentCode
        weatherCode
        autonomousSystemNumber
        autonomousSystemOrganization
        connectionType
        connectionUsageType
        connectionOrganization
        isp
    }
}
```
