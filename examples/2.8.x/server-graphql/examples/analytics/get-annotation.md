```graphql
query {
    analyticsGetAnnotation(
        propertyId: "<PROPERTY_ID>",
        annotationId: "<ANNOTATION_ID>"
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
