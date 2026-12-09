```graphql
mutation {
    organizationUpdateEscalation(
        escalationId: "<ESCALATION_ID>",
        name: "<NAME>",
        steps: [
	    {
	        "delay": 0,
	        "roles": [
	            "owner"
	        ]
	    },
	    {
	        "delay": 900,
	        "roles": [
	            "developer"
	        ],
	        "userIds": [
	            "<USER_ID>"
	        ]
	    }
	],
        repeat: 1
    ) {
        _id
        _createdAt
        _updatedAt
        name
        steps {
            delay
            roles
            userIds
        }
        repeat
    }
}
```
