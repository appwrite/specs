```graphql
mutation {
    wafCreateChallengeRule(
        ruleId: "<RULE_ID>",
        resourceType: "api",
        name: "<NAME>",
        resourceId: "<RESOURCE_ID>",
        description: "<DESCRIPTION>",
        challengeType: "compute",
        priority: -100000,
        enabled: false,
        conditions: [],
        difficulty: 1,
        ttl: 900,
        password: "password",
        attempts: 1,
        attemptsInterval: 60,
        schedule: "{}"
    ) {
        _id
        _createdAt
        _updatedAt
        name
        description
        teamId
        projectId
        resourceType
        resourceId
        action
        priority
        enabled
        conditions
        config
        schedule
        challengeType
        difficulty
        ttl
    }
}
```
