# [Pattern] Job

## Description

Jobs are responsible for doing asynchronous work in Caseflow.

### Location

  * `app/jobs`

Also, jobs that are triggered on an interval should be declared in:

https://github.com/department-of-veterans-affairs/appeals-lambdas/blob/master/async-jobs-trigger/serverless.yml

## Best Practices

Checklist:

- Inherit from `ApplicationJob`
- Ensure `application_attr` and `queue_with_priority` are set. These are needed for the async job trigger to start your job, and are also used to tag Datadog metrics
- Define a `perform` method
- Ensure you set the `RequestStore[:current_user]` if parts of your job depend on that being set
- Ensure that you are handling errors and retry if necessary
- For jobs triggered on an interval:
  - Add job to [`serverless.yml`](https://github.com/department-of-veterans-affairs/appeals-lambdas/blob/master/async-jobs-trigger/serverless.yml) for jobs triggered on an interval. **Note: You have to add to the end of the list here otherwise the job won't be detected**
  - Add job to [`SUPPORTED_JOBS` in `jobs_controller.rb`](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/controllers/api/v1/jobs_controller.rb#L5)

## Tradeoffs

Jobs are good for things that take a long time to do or for when we need to interact with an unreliable external service ([Asyncable models can help with this problem](https://github.com/department-of-veterans-affairs/caseflow/wiki/Asyncable-Models)). There is some overhead to setting them up, so don't rely on them too much to do really simple tasks.

## Resources

### Examples in Caseflow

- [PR to add job to send hearing reminder emails](https://github.com/department-of-veterans-affairs/caseflow/pull/15581)

### Additional Reading

  * [How to setup a Caseflow Cron Job](https://github.com/department-of-veterans-affairs/appeals-deployment/wiki/How-to-Create-a-Caseflow-cron-job)
  * [Asyncable Models for Tracking Job Status](https://github.com/department-of-veterans-affairs/caseflow/wiki/Asyncable-Models)

### Related Patterns
