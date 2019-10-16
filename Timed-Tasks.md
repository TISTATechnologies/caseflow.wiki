Tasks indicate that an action needs to be performed by somebody or some automated process. A member of the quality review team may need to review a decision (`QualityReviewTask`) or  the automatic case distribution process may need to distribute a case to a judge (`DistributionTask`). In addition to these proactive task actions, sometimes an appeal just needs to wait for some time to pass, so we create tasks to record these events as well.

The VLJ support staff may send some correspondence to a Veteran's attorney requesting some response within 30 days. In order to record this waiting period and remove the case from that employees active task queue we create a task to indicate that the appeal is "on hold". Caseflow users place tasks on hold, specifying some number of days for the hold, and after that many days have elapsed the task that was placed on hold is returned to their active queue.

In order to acheive this behaviour the application uses three similarly-named entities: [`TimedHoldTask`](https://github.com/department-of-veterans-affairs/caseflow/blob/61a87f3b356cfd3d31dbd2be36e0bf311fd66e85/app/models/tasks/timed_hold_task.rb), [`TimeableTask`](https://github.com/department-of-veterans-affairs/caseflow/blob/61a87f3b356cfd3d31dbd2be36e0bf311fd66e85/app/models/concerns/timeable_task.rb), and [`TaskTimer`](https://github.com/department-of-veterans-affairs/caseflow/blob/61a87f3b356cfd3d31dbd2be36e0bf311fd66e85/app/models/task_timer.rb). `TimedHoldTask` is the task in the task tree representing this waiting period. `TimeableTask` is the mix-in that encapsulates the behaviour that allows for actions to be taken automatically on the `TimedHoldTask`. And the `TaskTimer` is the component of the system that keeps track of them the action should happen.

The `TimedHoldTask` task will always be a part of the task tree which might look like the following:

```
-----------------------------------------------------------------------------------------------

                                         RootTask

---------+----------------------+----------------------+-------------------------+-------------
         |                      |                      |                         |
+--------+---------+   +--------+---------+   +--------+--------+   +------------+------------+
|                  |   |                  |   |                 |   |                         |
| TrackVeteranTask |   | DistributionTask |   | JudgeAssignTask |   | JudgeDecisionReviewTask |
|                  |   |                  |   |                 |   |                         |
+------------------+   +--------+---------+   +-----------------+   +------------+------------+
                                |                                                |
                       +--------+---------+                         +------------+------------+
                       |                  |                         |                         |
                       | InformalHearing- |                         |      AttorneyTask       |
                       | PresentationTask |                         |                         |
                       |                  |                         +------------+------------+
                       +------------------+                                      |
                                                                    +------------+------------+
                                                                    |                         |
                                                                    |  ExtensionColocatedTask |
                                                                    |                         |
                                                                    +------------+------------+
                                                                                 |
                                                                    +------------+------------+
                                                                    |                         |
                                                                    |  ExtensionColocatedTask |
                                                                    |                         |
                                                                    +------------+------------+
                                                                                 |
                                                                    +------------+------------+
                                                                    |                         |
                                                                    |      TimedHoldTask      |
                                                                    |                         |
                                                                    +-------------------------+

```