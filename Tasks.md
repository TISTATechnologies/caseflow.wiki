## What are tasks?
See all Caseflow tasks' source code [here](https://github.com/department-of-veterans-affairs/caseflow/tree/master/app/models/tasks).

Tasks are how Caseflow records who has responsibility for taking action on an appeal. Tasks contain three essential pieces of information:
1. **Appeal**. Which appeal requires this action.
2. **Assignee**. Who is supposed to take the action. The assignee can be a person, a team of people, or an abstract organization used as a placeholder for some automated action that will be taken on the appeal.
3. **Type**. The type of task implies the action that is supposed to be taken.

![image](https://user-images.githubusercontent.com/32683958/60812342-4306e080-a15f-11e9-994b-79d3d594c9ab.png)

* Each appeal is associated with a root task. All required tasks for the appeal will be children of this root task.
* Actions or task state change can cause new tasks to be associated with the root task or its descendant tasks.
  * Tasks determine what actions are available to a role.
  * A task's state is affected by actions taken by a user.
* Many tasks are first assigned to an `Organization`. When the _admin_ for the organization (e.g., judge, coordinator) assigns a case to an individual user, a child task (or subtask) is created and assigned to a user within that organization. The task and child task have the same type but different `assigned_to_type`.
  * When the child task is created and assigned, the parent task's state is `on hold`.
  * When the child task's state is complete, a hook causes the parent task's state to be complete. 
  * When the child task's state is cancelled, a hook causes the parent task's state to be cancelled. 
  * Task Types that do not follow the Parent Org - Child User structure are all Judge Tasks, all Attorney Tasks, and the root task. 
    * Judge & Attorney have a similar parent/child structure, but do not mimic the behavior. 
    * This distinction is a historic artifact, rather than a deliberate choice, as those Judge & Attorney task types predate Organizations.

### Task status
  * Possible task status values (see `task.rb: enum status`): `assigned`, `in_progress`, `on_hold`, `completed`, `cancelled`. 
  * A task is `closed` if it is `completed` or `cancelled` (see `Task.closed_statuses`). 
  * `task.open?` is implemented as `!self.class.closed_statuses.include?(status)`.
  * A task is `active` (`task.active?`) if it is `assigned` or `in_progress` (see `Task.active_statuses`). 
  * Note that `Task.open_statuses` is implemented as `active_statuses.concat([Constants.TASK_STATUSES.on_hold])`, which corresponds with `task.open?` as long as no other status values are added.
  * When a status is "active" we expect properties of the task to change. When a task is not "active" we expect that properties of the task will not change.

### How do tasks map to the appeals process?
* For further description, see [this slide deck](https://docs.google.com/presentation/d/1Cc84GH7giWHTNxUe3zixH7O-QT77STlptYfud9X8P1Y).
* Also check out this generated [Task Tree documentation](https://github.com/department-of-veterans-affairs/appeals-team/blob/master/Project%20Folders/Tasks/tasktrees/README.md)

### Task timestamps
Tasks all have 6 timestamps that record when certain events happen
1. `created_at`: When the `ActiveRecord` was created (done automatically by rails)
1. `updated_at`: When any field of the `ActiveRecord` was last updated (done automatically by rails)
1. `assigned_at`: When the `ActiveRecord` [is created](https://github.com/department-of-veterans-affairs/caseflow/blob/9b73d5ff8aa6a65be9a529b258bde91caa65de82/app/models/task.rb#L27), this is set to the creation datetime or what `assigned_at` attribute is [passed to the task](https://github.com/department-of-veterans-affairs/caseflow/blob/9b73d5ff8aa6a65be9a529b258bde91caa65de82/app/models/task.rb#L626) upon creation. It is also set when a task's `status` is [updated](https://github.com/department-of-veterans-affairs/caseflow/blob/9b73d5ff8aa6a65be9a529b258bde91caa65de82/app/models/task.rb#L644) to "[assigned](https://github.com/department-of-veterans-affairs/caseflow/blob/9b73d5ff8aa6a65be9a529b258bde91caa65de82/app/models/task.rb#L631)"
1. `started_at`: When a task's `status` is [updated](https://github.com/department-of-veterans-affairs/caseflow/blob/9b73d5ff8aa6a65be9a529b258bde91caa65de82/app/models/task.rb#L644) to "[in_progress](https://github.com/department-of-veterans-affairs/caseflow/blob/9b73d5ff8aa6a65be9a529b258bde91caa65de82/app/models/task.rb#L632)"
1. `placed_on_hold_at`: When a task's `status` is [updated](https://github.com/department-of-veterans-affairs/caseflow/blob/9b73d5ff8aa6a65be9a529b258bde91caa65de82/app/models/task.rb#L644) to "[on_hold](https://github.com/department-of-veterans-affairs/caseflow/blob/9b73d5ff8aa6a65be9a529b258bde91caa65de82/app/models/task.rb#L633)"
1. `closed_at`: When a task's `status` is [updated](https://github.com/department-of-veterans-affairs/caseflow/blob/9b73d5ff8aa6a65be9a529b258bde91caa65de82/app/models/task.rb#L644) to "[completed](https://github.com/department-of-veterans-affairs/caseflow/blob/9b73d5ff8aa6a65be9a529b258bde91caa65de82/app/models/task.rb#L634)" or "[cancelled](https://github.com/department-of-veterans-affairs/caseflow/blob/9b73d5ff8aa6a65be9a529b258bde91caa65de82/app/models/task.rb#L635)"

## What are task actions?
Task actions are the options that are presented in a dropdown menu on the case details page of an individual appeal. Each task has a set of actions available to be taken on it given the state of the appeal, type of task, and relationship of the current user to the appeal. Task actions do only one thing: redirect the current user to a different URL when clicked. The resulting page may be a modal or workflow where additional information is gathered to be sent in a subsequent request to the server.

[Task actions enumerated](https://airtable.com/shr17sBDY41hIlDcW/tbldCBfTWF7PfRggp/viwajGkhg8fJNqTmf?blocks=hide)

## How do tasks and organizations interact?
For a more complete look into how tasks and organizations interact, please view this [video recording of a presentation on the subject](https://zoom.us/recording/play/DheNbQYEm5Bwy3hE5sBdQ0a1Xcl44Gs573fp72-UoHNnOvAEGLQDFKcGUZpwkKN_?continueMode=true&startTime=1556124159000&autoplay=true).

## How do I recover if the task tree is in a bad state?
When the task tree cannot be restored to the correct state by actions available to Caseflow users (like cancelling a task), the Caseflow application development team can manually correct the state of the task tree. For specific examples of these occasions please visit [the dedicated wiki page](https://github.com/department-of-veterans-affairs/caseflow/wiki/Fixing-task-trees).

## What are Timed Tasks?
Tasks indicate that an action needs to be performed by somebody or some automated process. In addition to tasks that indicate some action needs to be taken by a person or some other active system, sometimes an appeal just needs to wait for some time to pass, so we created the [timed task mechanism](https://github.com/department-of-veterans-affairs/caseflow/wiki/Timed-Tasks) as a way to satisfy that need.

## What are Blocking Tasks?
[WIP]

### Blocking

Nearly any task can be a blocking task. In caseflow the concept of "blocking' is implemented via the task tree. If a task blocks another task, it will be created as a child of that task. On completion, the original task is unblocked.

For example:
  - [Timed Hold Tasks are created as children of the task placed on hold](https://github.com/department-of-veterans-affairs/caseflow/blob/d33b1abcebd1945eff503e3574005bb6b660c5c9/app/controllers/tasks/place_hold_controller.rb#L5)
  - [

### Non blocking

The Root Task is not considered blocked by the children underneath. Rather, when a child of the root task is completed, a new child is created under the root task to track the next stage of the case process.

Tasks created off the Root Task do not block other active tasks.

For example:
  - [

### Exceptions

Intake, Dispatch, and Hearing Tasks may follow different paradigms.

In Queue, User tasks do not block their matching parent Organization Task. Rather, the pair tend to complete at the same time.