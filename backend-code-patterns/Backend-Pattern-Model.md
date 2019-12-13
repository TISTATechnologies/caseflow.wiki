# [Pattern] Model

## Description

A model contains the attributes and properties that belongs to an object, and methods to help get/set data from the object.

### Location

  * `app/models`

## Best Practices

### Skinny Model

Move functionality outside of the models, and keep them lightweight for 
readability. <sup>[1](#footnote-1)</sup>

> Models tend to easily get fat, some of the workflows grow extensively. Anytime 
> our model gets really big it should be a red light that indicates that we're 
> probably doing something wrong. Keep it slim! <sup>[2](#footnote-2)</sup>

> Model would have to know about many things it shouldn't be concerned about.
> We could, for one, want to notify the user via email that his application was
> accepted/rejected. Maybe some of the events can be omitted only by admin user?
> Sure, we could do all of this in the same class but there's a better way 
> to do this. <sup>[2](#footnote-2)</sup>

## Resources

### Examples in Caseflow

  * [PR to Add Virtual Hearing Model](https://github.com/department-of-veterans-affairs/caseflow/pull/12417)

### Additional Reading

  * <a name="footnote-1">1</a>: https://medium.com/marmolabs/skinny-models-skinny-controllers-fat-services-e04cfe2d6ae
  * <a name="footnote-2">2</a>: https://www.monterail.com/blog/2017/decoupling-models-workflow
  * https://medium.com/marmolabs/skinny-models-skinny-controllers-fat-services-e04cfe2d6ae

### Related Patterns

| Pattern | Description |
|---------|-------------|
| [Concern](./Backend-Pattern-Concern)       | Sharing code between models          |
| [Decorator](./Backend-Pattern-Decorator)   | Separating display logic             |
| [Delegation](./Backend-Pattern-Delegation) | Calling code for related objects     |
| [Factory](./Backend-Pattern-Factory)       | Faking models for tests              |
| [Generator](./Backend-Pattern-Generator)   | Faking models for tests              |
| [Migration](./Backend-Pattern-Migration)   | Related database schema change       |
| [Repository](./Backend-Pattern-Repository) | Interactions between multiple models |
| [Serializer](./Backend-Pattern-Serializer) | Formatting data for the frontend     |
| [Service](./Backend-Pattern-Service)       | Grouping related business logic      |
| [Workflow](./Backend-Pattern-Workflow)     | Grouping related business logic      |
