# [Pattern] Form

## Description

A form is a pattern used to separate business logic from the controller. It typically includes logic for
creating multiple objects and validations for those objects.

### Location

  * `app/models/hearings/forms`

## Best Practices

  * Includes `ActiveModel::Model` for validations
  * Usually includes a single public method

## Tradeoffs

The Form pattern is only really appropriate if your controller route is responsible for manging multiple models,
or there is some complex business logic that shouldn't live in the controller or the model.

## Resources

### Examples in Caseflow

  * [PR to refactor hearings controller update logic to form](https://github.com/department-of-veterans-affairs/caseflow/pull/12488)

### Additional Reading

  * https://thoughtbot.com/blog/activemodel-form-objects
  * https://forum.upcase.com/t/form-objects/2267

### Related Patterns

| Pattern | Description |
|---------|-------------|
