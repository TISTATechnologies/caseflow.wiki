# [Pattern] Policy

## Description

Policy objects are plain old Ruby classes that encapsulate complex read operations.

The most common case of using policy objects is for authorization when you need to check a combination of rules before allowing the user to execute some action. Sometimes those rules are complex, and it is better to extract this logic in its own class, rather than put it in controllers.

### Location

  * `app/policies`

## Best Practices

N/A

## Tradeoffs

One definition says that policy objects are similar to [service](./Backend-Pattern-Service)
objects, but the difference is that service objects are used for write operations and policy objects for reads.

Also, they are different from [query](./Backend-Pattern-Query) objects because
query objects focus on SQL reads, while policy objects operate on data already
loaded in memory.

## Resources

### Examples in Caseflow

### Additional Reading

  * https://github.com/infinum/rails-handbook/blob/master/Design%20Patterns/Policies.md
  * https://blog.eq8.eu/article/policy-object.html

### Related Patterns


| Pattern | Description |
|---------|-------------|
| [Service](./Backend-Pattern-Service) | Similar pattern, but for writes |
| [Query](./Backend-Pattern-Query)     | Similar pattern, but wraps SQL  |

