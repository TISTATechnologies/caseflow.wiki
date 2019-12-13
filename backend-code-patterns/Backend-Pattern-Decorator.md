# [Pattern] Decorator

## Description

A decorator allows you to add functionality to a class without changing the
behavior of all instances of that class. <sup>[1](#footnote-1)</sup>

A decorator is especially good for separating presentation logic from a
[model](./Backend-Pattern-Model).

### Location

  * `app/decorators`

## Best Practices

N/A

## Tradeoffs

A decorator should primarily be used to separate presentation logic from a
model. A [concern](./Backend-Pattern-Concern) can also be used to encapsulate,
shared business logic, but could pollute the namespace of methods for the model
(e.g. a `full_name` method on the concern could clash with one already on the
model).

## Resources

### Examples in Caseflow

  * [PR to move appeal status code logic from model to decorator](https://github.com/department-of-veterans-affairs/caseflow/pull/12819)

### Additional Reading

  * <a name="footnote-1">1</a>: https://www.thegreatcodeadventure.com/rails-refactoring-part-iii-the-decorator-pattern/
  * https://thoughtbot.com/blog/tidy-views-and-beyond-with-decorators

### Related Patterns

| Pattern | Description |
|---------|-------------|
| [Model](./Backend-Pattern-Model) | Typically used to present a model |

