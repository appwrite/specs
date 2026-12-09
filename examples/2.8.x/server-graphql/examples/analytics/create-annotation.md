```graphql
mutation {
    analyticsCreateAnnotation(
        propertyId: "<PROPERTY_ID>",
        annotationId: "<ANNOTATION_ID>",
        date: "2020-10-15T06:38:00.000+00:00",
        content: "<CONTENT>"
    ) {
        _id
        _createdAt
        _updatedAt
        propertyId
        date
        content
        userId
    }
}
```
