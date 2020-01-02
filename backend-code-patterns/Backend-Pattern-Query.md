# [Pattern] Query

## Description

Query objects store complex SQL queries, data aggregation, and filtering methods. <sup>[1](#footnote-1)</sup>

### Location

  * `app/queries`

## Best Practices

  * The Query object should take a relation as it's argument, that should enable the caller to control the scope
    of the query.
  * Query objects should be composable. <sup>[2](#footnote-2)</sup>
  * Should return an `ActiveRecord::Relation`. <sup>[2](#footnote-2)</sup>

Note: In practice, it's difficult to achieve some of these desired qualities because Caseflow's data spans multiple databases.

## Tradeoffs

Use the [Service](./Backend-Pattern-Service) pattern if you are encapsulating complex logic that requires a read.

## Resources

### Examples in Caseflow

### Additional Reading

  * <a name="footnote-1">1</a>: https://github.com/infinum/rails-handbook/blob/master/Design%20Patterns/Query%20Objects.md
  * <a name="footnote-2">2</a>: https://medium.flatstack.com/query-object-in-ruby-on-rails-56ea434365f0

### Related Patterns

| Pattern | Description |
|---------|-------------|
| [Service](./Backend-Pattern-Service) | Alternative for database logic that requires writes |
