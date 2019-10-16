## What are tasks?
Tasks are how Caseflow records who has responsibility for taking action on an appeal. Tasks contain three essential pieces of information:
1. **Appeal**. Which appeal requires this action.
2. **Assignee**. Who is supposed to take the action. The assignee can be a person, a team of people, or an abstract organization used as a placeholder for some automated action that will be taken on the appeal.
3. **Type**. The type of task implies the action that is supposed to be taken.

![image](https://user-images.githubusercontent.com/32683958/60812342-4306e080-a15f-11e9-994b-79d3d594c9ab.png)

## What are task actions?
Task actions are the options that are presented in a dropdown menu on the case details page of an individual appeal. Each task has a set of actions available to be taken on it given the state of the appeal, type of task, and relationship of the current user to the appeal. Task actions do only one thing: redirect the current user to a different URL when clicked. The resulting page may be a modal or workflow where additional information is gathered to be sent in a subsequent request to the server.

## How do tasks and organizations interact?
For a more complete look into how tasks and organizations interact, please view this [video recording of a presentation on the subject](https://zoom.us/recording/play/DheNbQYEm5Bwy3hE5sBdQ0a1Xcl44Gs573fp72-UoHNnOvAEGLQDFKcGUZpwkKN_?continueMode=true&startTime=1556124159000&autoplay=true).

## How do I recover if the task tree is in a bad state?
When the task tree cannot be restored to the correct state by actions available to Caseflow users (like cancelling a task), the Caseflow application development team can manually correct the state of the task tree. For specific examples of these occasions please visit [the dedicated wiki page](https://github.com/department-of-veterans-affairs/caseflow/wiki/Fixing-task-trees).

## What are Timed Tasks?
Tasks indicate that an action needs to be performed by somebody or some automated process. In addition to tasks that indicate some action needs to be taken by a person or some other active system, sometimes an appeal just needs to wait for some time to pass, so we created the [timed task mechanism](https://github.com/department-of-veterans-affairs/caseflow/wiki/Timed-Tasks) as a way to satisfy that need.