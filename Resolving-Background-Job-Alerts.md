This page provides instruction to address problems reported by background jobs in the #appeals-job-alerts Slack channel.

Also note that there are some jobs that report to the sprint team's Slack channel, (such as `StuckVirtualHearingsChecker` to #appeals-tango and `ReviewsWithDuplicateEpErrorChecker` in #appeals-foxtrot).

## StuckAppealsChecker

### AppealsWithNoTasksOrAllTasksOnHoldQuery

Examine each appeal's task tree and assess if the appeal would be stuck, i.e., there are no active tasks.
Historically, these problems result from Bat Team support tickets, so find the ticket and gather some understanding on what the intended state of the appeal should be. If unsure, ask for help -- don't assume.

```ruby
appeals=AppealsWithNoTasksOrAllTasksOnHoldQuery.new.call
appeals.count  # this should match with the number reported in the Slack message

appeals[0].uuid
=> "749d17f5-c885-44f9-bc92-fb76918b4abb"
# Search for a URL with this UUID in #appeals-batteam; the associate Bat Team ticket provides useful context

# Examine the task tree and determine what needs to be fixed based on the intended state of the appeal
appeals[0].treee
```

One possible solution is to make the `on_hold` task to be `assigned`: `Task.find(task_id).assigned!`

Another solution may be to cancel the task.

Prior fixes:
* https://dsva.slack.com/archives/CN3FQR4A1/p1624876324034000
* https://dsva.slack.com/archives/CN3FQR4A1/p1617099918013700

Related links:
* https://github.com/department-of-veterans-affairs/appeals-deployment/wiki/Bat-Team-Quick-Ref#Cancel-IHP-Task

## TasksAssignedToInactiveUsers

Check if the user is listed in [Reassign Tasks for Inactive Accounts Part 3 #16275](https://github.com/department-of-veterans-affairs/caseflow/issues/16275) and remind Echo to address the inactive user.

Instructions are provided in https://github.com/department-of-veterans-affairs/caseflow/issues/16275#issuecomment-847141197.

