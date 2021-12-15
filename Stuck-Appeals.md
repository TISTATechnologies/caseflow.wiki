# Stuck Appeals

Stuck appeals are AMA or legacy appeals that are temporarily stalled or cannot progress without fixing the underlying data. Stuck appeals delay Veterans from receiving their benefits.
This page organizes stuck appeals according to what caused the appeal to be stuck (rather than the symptoms) because the cause (for the most part) determines what solution is applied.

Causes and typical solutions:
* **Due to user action** -- If the action is accidental or a misunderstanding, a UI redesign or warning message may be needed to alert the user.  If the user needs to undo the action, an engineer may need to fix it manually.
* **Due to manual modification** -- If an engineer made incorrect changes or made changes without also updating other data that is typically changed, then more engineer training and/or better documentation is needed.
* **Due to a bug** -- These are usually quickly identified and quickly fixed. A solution for reducing bugs is outside the scope of this topic.
* **Due to external data service** -- An unexpected change in external data may result in a stuck appeal. Caseflow should validate such data at the interface boundary and log errors for assessment, possibly presenting error details to the user so they can address the problem with the external data service.

To streamline investigation into stuck appeals, the following sections describe instances for each cause with the intent of (1) reducing investigation ramp-up time and (2) collecting all possible scenarios for stuck appeals to improve how we address them.

See [Stuck Appeals Metabase dashboard](https://query.prod.appeals.va.gov/dashboard/40) for appeals that may be stuck or haven't seen recent activity.

Questions to consider:
* How do we know when we have sufficient coverage of all stuck-appeal scenarios?
* What is left after we start with all appeals, remove known good appeals, and remove known bad appeals?

<details><summary>Resource material</summary>

* [Sep 2020 detection summary](https://github.com/department-of-veterans-affairs/caseflow/issues/14307#issuecomment-690817765)
* https://github.com/department-of-veterans-affairs/caseflow/wiki/Resolving-Background-Job-Alerts
* https://vajira.max.gov/browse/CASEFLOW-1850
* https://hackmd.io/UVDSSMJGRxiQuem5eRlcqw
* https://github.com/department-of-veterans-affairs/caseflow/issues/14307
* https://github.com/department-of-veterans-affairs/caseflow/issues/15121
</details>

Tip: To find all the "TODO" items, click Edit and use the browser to search for "TODO".

---
## Due to user action
<details open=true><summary>Typical solution: update UI or user training</summary>

### Actions causing appeal to be cancelled

#### Removing all issues on an appeal causes appeal to be canceled
Cancelling an appeal causes the RootTask to be cancelled.

-   The appeal is not considered stuck if action was unintentional.
-   The remedy is outline in [Bat Team Quick Ref](https://github.com/department-of-veterans-affairs/appeals-deployment/wiki/Bat-Team-Quick-Ref#uncancel-an-appeal-accidentally-closed-by-closing-last-issue).
-   Other scenarios where Caseflow automatically cancels or closes an appeal or `RootTask`:
    ```ruby
    app/workflows/ama_appeal_dispatch.rb:74:    dispatch_task.root_task.update!(status: Constants.TASK_STATUSES.completed)
    app/workflows/legacy_appeal_dispatch.rb:37:    @appeal.root_task.update!(status: Constants.TASK_STATUSES.completed)
    ```

#### Hearing is withdrawn

If appeal is in a hearing docket and the hearing is withdrawn, then the appeal be cancelled. [ref](https://github.com/department-of-veterans-affairs/caseflow/wiki/Caseflow-Hearings#dispositions)

### StuckVirtualHearingsChecker

If stuck for too long, then this job will notify Tango for manual intervention.

### StuckAppealsChecker > AppealsWithClosedRootTaskOpenChildrenQuery (user acts on a dispatched appeal)

  - This job provides a count of appeals that might not be closed based on open children tasks under a closed `RootTask`.
  - Likely cause: A user acts on a dispatched appeal, e.g., MailTask, TrackVeteranTask (maybe a new POA is assigned?), 
    which could be a valid action. If the action is valid, the job should be updated to ignore certain task types (e.g., [PR #16500](https://github.com/department-of-veterans-affairs/caseflow/pull/16500) and [PR #17041](https://github.com/department-of-veterans-affairs/caseflow/pull/17041)).

### TasksAssignedToInactiveUsers (lack of UI for self-service)

  - Likely cause: A user who is assigned to a task becomes inactive.
    - We have a manual process of handling inactive users -- see https://github.com/department-of-veterans-affairs/caseflow/wiki/Resolving-Background-Job-Alerts#tasksassignedtoinactiveusers.
    - In addition to the `TasksAssignedToInactiveUsersChecker` job, we can monitor the tasks in Metabase -- [Metabase chart showing Tasks assigned to Inactive Users](https://query.prod.appeals.va.gov/question/250) and also [Task counts assigned to/by Inactive users](https://query.prod.appeals.va.gov/question/122) and [Tasks assigned to/by Inactive users](https://query.prod.appeals.va.gov/question/123).
  - There are [hearing-related tasks assigned to inactive users](https://dsva.slack.com/archives/C3EAF3Q15/p1624901529219700). Contact Tango to address them.
  - TODO: [Ensure original tasks are cancelled during bulk reassignment #14600](https://github.com/department-of-veterans-affairs/caseflow/issues/14600)
  - TODO Add feature: Caseflow needs a UI that allows a user to reassign task. This relies on users to know which tasks to reassign (i.e. all tasks assigned to inactive user).

### No updates in N days (lack of user action)
See [Stuck Appeal dashboard](https://query.prod.appeals.va.gov/dashboard/40-stuck-appeals), specifically:
- https://query.prod.appeals.va.gov/question/302-appeals-without-recent-activity
- https://query.prod.appeals.va.gov/question/307-appeals-without-recent-activity-excluding-schedule-hearing-related-tasks

</details>

---
## Due to manual modification

<details open=true><summary>Typical solution: engineer training and documentation</summary>

### Unexpected task assignment

-  For org-tasks (those assigned to orgs) with a `def self.default_assignee`, get statistics on tasks that aren't assigned to the `default_assignee`. 
    - Tasks that define `default_assignee`: many `*MailTask`s, `FoiaColocatedTask`, `MissingHearingTranscriptsColocatedTask`, `ScheduleHearingColocatedTask`, and `TranslationColocatedTask`
    - To check in prod:

```ruby
TranslationColocatedTask.group(:assigned_to_type, :assigned_to_id).count
=> {["Organization", 214]=>888}
FoiaColocatedTask.group(:assigned_to_type, :assigned_to_id).count
=> {["Organization", 202]=>8932}
MissingHearingTranscriptsColocatedTask.group(:assigned_to_type, :assigned_to_id).count
=> {["Organization", 224]=>1389}

ScheduleHearingColocatedTask.joins(:parent).includes(:parent).where.not(parents_tasks: { type: 
"ScheduleHearingColocatedTask" }).group(:assigned_to_type, :assigned_to_id).count.sort
=> [[["Organization", 20], 616], [["Organization", 23], 65]]

ScheduleHearingColocatedTask.where(assigned_to: Organization.find(20)).pluck(:created_at).max
=> Tue, 14 Dec 2021 09:49:58 EST -05:00
ScheduleHearingColocatedTask.where(assigned_to: Organization.find(23)).pluck(:created_at).max
=> Mon, 05 Aug 2019 14:52:00 EDT -04:00
# Looks like the default_assignee was changed in 2019

MailTask.joins(:parent).includes(:parent).where.not(parents_tasks: { type: MailTask.descendants.map(&:name) }).group(:assigned_to_type, :assigned_to_id).count.sort
=> [[["Organization", 18], 31318],
 [["Organization", 23], 1],
 [["Organization", 24], 1],
 [["Organization", 202], 1],
 [["Organization", 213], 1],
 [["Organization", 225], 1],
 [["Organization", 330], 1],
 [["Organization", 474], 380]]
Organization.where(id: [18,23,24,202,213,225,330,474]).pluck(:id, :type, :name).sort
=> [[18, "MailTeam", "Mail"],
 [23, "Colocated", "VLJ Support Staff"],
 [24, "AodTeam", "AOD"],
 [202, "PrivacyTeam", "Privacy Team"],
 [213, "LitigationSupport", "Litigation Support"],
 [225, "HearingAdmin", "Hearing Admin"],
 [330, "CaseReview", "Case Review"],
 [474, "ClerkOfTheBoard", "Clerk of the Board"]]
```

Assess if there are any problems and maybe create a Metabase chart to monitor any trends or anomalies. Look for outliers in [Time spent on tasks grouped by assignee type](https://query.prod.appeals.va.gov/question/316-overall-time-spent-on-tasks-by-assignee-type).

<details><summary>Investigation</summary>
        
```ruby
# Ignoring MailTasks for now
tts=%w[ ColocatedTask FoiaColocatedTask MissingHearingTranscriptsColocatedTask ScheduleHearingColocatedTask TranslationColocatedTask]
tts.map{|tt| [tt, tt.constantize.default_assignee.name]}
=> [["ColocatedTask", "VLJ Support Staff"],
 ["FoiaColocatedTask", "Privacy Team"],
 ["MissingHearingTranscriptsColocatedTask", "Transcription"],
 ["ScheduleHearingColocatedTask", "Hearings Management"],
 ["TranslationColocatedTask", "Translation"]]

tts.map{|tt| [tt, tt.constantize.open.where.not(assigned_to_id: tt.constantize.default_assignee.id).count]}
=> [["ColocatedTask", 5153],
 ["FoiaColocatedTask", 0],
 ["MissingHearingTranscriptsColocatedTask", 0],
 ["ScheduleHearingColocatedTask", 3],
 ["TranslationColocatedTask", 0]]

# Let's examine one of them
tt=ScheduleHearingColocatedTask
# what organizations do the assignees belong to?
tt.open.where.not(assigned_to_id: tt.default_assignee.id).map(&:assigned_to).map{|u| u.organizations.pluck(:name)}
=> [["Hearings Management", "Transcription", "Hearing Admin"],
 ["Hearings Management", "Transcription", "Hearing Admin"],
 ["Hearings Management", "Transcription", "Hearing Admin", "Case Movement Team"]]
# Good. They are all in the "Hearings Management" org (aka ScheduleHearingColocatedTask.default_assignee)
```
</details>

### Odd task tree

TODO: Ticket [Appeals with unusual task tree structures #15271](https://github.com/department-of-veterans-affairs/caseflow/issues/15271)) - investigate and fix and/or create tickets to fix the root cause. The following subsections describe specific problems.

#### MailTasks

TODO: [Investigate odd mail task trees #13269](https://github.com/department-of-veterans-affairs/caseflow/issues/13269)
> We don't expect colocated org tasks to be children of a colocated user's task
> Concern is with reporting and these tasks possibly not closing correctly when complete.

**MailTasks assignee**

TODO: Based on [MailTasks in prod](https://github.com/department-of-veterans-affairs/appeals-team/blob/master/Project%20Folders/Tasks/tasktrees/descr/tasks-overview.md#mailtasks), 3 MailTasks (i.e., AppealWithdrawalMailTask, PrivacyActRequestMailTask, ClearAndUnmistakeableErrorMailTask) are assigned to orgs only - Why do they not have child user tasks? What task actions are available and do they make sense? Are they stuck?


### Appeals without active task

* TODO: [Metabase chart - Appeals without active task](https://query.prod.appeals.va.gov/question/252)
* TODO: [some potentially stuck appeals that are not covered by existing stuck-appeal checkers](https://dsva.slack.com/archives/CJL810329/p1626451183101000) - ticket [https://vajira.max.gov/browse/CASEFLOW-1981](https://vajira.max.gov/browse/CASEFLOW-1981)


### OpenTasksWithClosedParents

TODO: [Clean up open tasks with closed parents #13438](https://github.com/department-of-veterans-affairs/caseflow/issues/13438)
  - most are legacy appeals 
    - cause: [location 99](https://github.com/department-of-veterans-affairs/caseflow/issues/13438#issuecomment-660136795)
    - solution: check with the Board and close tasks those that are indeed closed
  - `MailTasks`
    - See "Odd Task Trees > MailTasks" section above before applying solution
    - cause: Board processes mail for a dispatched appeal
    - possible solution: filter these out from alert -- like in [PR #16500](https://github.com/department-of-veterans-affairs/caseflow/pull/16500)
  - `TrackVeteranTask`
    - cause: maybe a new POA is assigned after appeal dispatch?
    - possible solution: filter out? cancel task? Check with Team Victor
  - mostly `HearingTask` with closed RootTask
    - 156 are legacy appeals; 18 are AMA
    - [clean up open hearing tasks with closed parents on legacy appeals #14703](https://github.com/department-of-veterans-affairs/caseflow/issues/14703)
    - [diagnose open HearingTasks on closed appeals #14748](https://github.com/department-of-veterans-affairs/caseflow/issues/14748)
    - cause: ? -- ask Team Tango for help.
  - NoShowHearingTask, NoShowHearingTask=>255,
    - LegacyAppeal: 250, AMA Appeal: 4
    - follow up with Tango on the Hearing-related tasks; some of these may overlap with Inactive users (see section above)
  - new InformalHearingPresentationTask?
    - cause: ? -- may be related to a POA change. Check with Team Victor
  - many single-occurrence problems for certain task types
    - cause: ?
  - PrivacyActTask / FoiaColocatedTask / PreRoutingFoiaColocatedTask
    - cause: FOIA requests? May be false positives.
    - possible solution: If these are valid, update the job to ignore these task types
  - VeteranRecordRequest
    - cause: (from Peter Karman 6-24-2020 in https://github.com/department-of-veterans-affairs/caseflow/issues/13438#issuecomment-649027986): A VeteranRecordRequest is typically closed by the BusinessLine assigned to it and that happens outside of Queue.
    - solution: If these are valid, update the job to ignore this task types

</details>

---
## Due to bug
<details open=true><summary>Typical solution: update code</summary>


### Buggy task tree

TODO: Check [Appeals with unusual task tree structures #15271](https://github.com/department-of-veterans-affairs/caseflow/issues/15271). Some result from manual modification, while others may be cause by buggy code that wasn't tested under certain scenarios.

#### Duplicate tasks

-   TODO: Create job to check for duplicate tasks, i.e. tasks of the same type (and same parent task?) and possibly assigned to the same user. 
    - cause: An appeal will be stuck if the assignee closes only one of them (if the same user is assigned to both tasks, the remaining open task will remain in their queue, which they may not access). If the user sees duplicate tasks in their queue, they can cancel all-but-one of them to prevent stuck appeals. A job might be useful for detecting bugs that create duplicate tasks.
    - The need for this job is motivated by [\[Epic\] Prevent duplicate TranslationTasks for an appeal #11176](https://github.com/department-of-veterans-affairs/caseflow/issues/11176) and a recent user-caused duplication [Appeal with two Assign Tasks dsva-vacols#145](https://github.com/department-of-veterans-affairs/dsva-vacols/issues/145) (which is addressed in the next bullet). 
-   TODO: (Ticket [Add validation checks where we expect only one open task #15220](https://github.com/department-of-veterans-affairs/caseflow/issues/15220)) The [Board has confirmed certain task types](https://dsva.slack.com/archives/CJL810329/p1627665078017800?thread_ts=1627572358.342500&cid=CJL810329)).


### Intentionally Blocked Appeals without active task

TODO: Blocked appeals for unrecognized appellant can be addressed with the new [`EngineeringTask`](https://github.com/department-of-veterans-affairs/caseflow/pull/16505).
- Add code to create `EngineeringTask` to Unrecognized Appellant appeals that are ready for dispatch
- In prod, add `EngineeringTask` to ~15 Unrecognized Appellant appeals that have been blocked from dispatch


### StuckAppealsChecker > AppealsWithNoTasksOrAllTasksOnHoldQuery

This job alerts on appeals lacking active tasks. There are several possible causes:
  - cause: unrecognized appellant
    - pattern: lack of `BvaDispatchTask` after `JudgeDecisionReviewTask` is completed
    - solution: TODO: create `EngineeringTask` to Unrecognized Appellant appeals that are ready for dispatch -- see section above
  - cause: task is `on_hold` instead of `assigned` or `cancelled`
    - pattern: artifact of Bat Team solving [Cancel-IHP-Task](https://github.com/department-of-veterans-affairs/appeals-deployment/wiki/Bat-Team-Quick-Ref#Cancel-IHP-Task)
    - solution: TODO: identify the root cause and fix it
  - `TrackVeteranTask`, `EvidenceSubmissionWindowTask`, and `TimedHoldTask` can be on-hold without active children tasks. Since these reside under `RootTask`, the `RootTask` can be on-hold without active children as well.
    - solution: TODO: update the job to ignore these task types

### PendingIncompleteAndUncancelledTaskTimersChecker

We haven't seen any alerts from this since Nov 2020. This section is left for future reference in case similar bugs pop up in the future.

From [Handle EvidenceSubmissionWindowTasks with last\_submitted\_at edge cases #15245](https://github.com/department-of-veterans-affairs/caseflow/issues/15245)

> On occasion, we receive [an alert](https://dsva.slack.com/archives/CN3FQR4A1/p1599819898019300) that there are task timers that should have been completed but have not been processed.

Solved by PR [Handle edge cases for EvidenceSubmissionWindowTasks #15598](https://github.com/department-of-veterans-affairs/caseflow/pull/15598).

### StuckAppealsChecker > AppealsWithClosedRootTaskOpenChildrenQuery (bug in the IHP Task creation code)

  - cause: bug in the IHP Task creation code
    - solution: TODO: Team Victor will handle the data clean-up and investigate [IHPT open after root task closed
#14451](https://github.com/department-of-veterans-affairs/caseflow/issues/14451).

</details>

---
## Due to (external) VACOLS
<details open=true><summary>Examples</summary>

### UntrackedLegacyAppealsChecker
finds "legacy appeals charged to CASEFLOW in VACOLS with no active Caseflow tasks"

### RedistributedCase::CannotRedistribute
Symptom: Sentry alert

- cause: Sometimes a legacy appeal needs to be redistributed but it can't because there are open tasks (excluding TrackVeteranTask and RootTask).
- Solution: [Bat Team Quick Ref](https://github.com/department-of-veterans-affairs/appeals-deployment/wiki/Bat-Team-Quick-Ref#redistributedcasecannotredistribute-sentry-alert)
- TODO: Recheck the status of appeals for this related ticket [Investigate priority legacy cases that have been stuck at ready to distribute #14597](https://github.com/department-of-veterans-affairs/caseflow/issues/14597)

### TypeError: app/establishClaim/util/index
Symptom: Sentry alert

-   [TypeError: app/establishClaim/util/index](https://dsva.slack.com/archives/CAP9C43E2/p1597320651000500) -
    -   cause & solution: [Legacy Appeal missing a veteran](https://github.com/department-of-veterans-affairs/appeals-deployment/wiki/Bat-Team-Quick-Ref#legacy-appeal-missing-a-veteran)
        -   due to "a claimant (such as the veteran's spouse or child)'s ID is listed \[in VACOLS case record\] instead, which causes problems when searching for the veteran".

### VACOLS::Case::InvalidLocationError
Symptom: Sentry alert

-   [VACOLS::Case::InvalidLocationError](https://github.com/department-of-veterans-affairs/appeals-deployment/wiki/Bat-Team-Quick-Ref#vacolscaseinvalidlocationerror-mixed-up-css_ids)
    -   cause: "occurs when Caseflow cannot find the user-selected assignee in VACOLS due to a mix-up in CSS_IDs"
    -   To monitor this problem, [Metabase dashboard #17](https://query.prod.appeals.va.gov/dashboard/17) was created (as a result of [Create job to check for users that cannot be found in VACOLS #15268](https://github.com/department-of-veterans-affairs/caseflow/issues/15268)) 
    -   TODO: Create job to check for users that cannot be found in VACOLS (possibly due to a change made in VACOLS)
    -   Occurs rarely but will stall appeal processing

</details>

## Due to (external) VBMS
<details open=true><summary>Examples</summary>

### Can't upload decision doc (from IDT) to VBMS

This blocks the appeal from progressing.

* Appeal was outcoded successfully but the file didn't get uploaded after 2 days -- [Slack thread](https://dsva.slack.com/archives/CD5DAQNCU/p1626363377032700)
  * TODO: Ticket [Prevent outcode success when file number should not be SSN](https://vajira.max.gov/browse/CASEFLOW-1954)
* To better triage, [Sentry alerts were updated to add more context](https://dsva.slack.com/archives/CD5DAQNCU/p1627479018046500)

</details>
