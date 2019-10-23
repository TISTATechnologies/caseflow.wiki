# Appeals Bat Team

## Definition

The Bat Team focuses on removing obstacles for regular sprint work. Each week two engineers are on-call
and during that week they, along with the engineering lead, form the Bat Team. Their mission is to:

* triage all product manager and support questions related to production issues
* respond to production issues as they arise
* monitor Slack for Sentry alerts
* improve the code base to reduce technical debt

The name "Bat Team" refers to the ["batman" military role](https://en.wikipedia.org/wiki/Batman_(military)).
It is a [growing software industry practice](https://twitter.com/mipsytipsy/status/1059392900239306755)
and an experiment in [agile development](https://www.icidigital.com/blog/web-development/batman-can-save-agile-team).

## Rituals

The Bat Team listens in the #appeals-batteam channel. They should be the only engineers actively participating
in that channel during the week, since the whole goal of the Bat Team is removing distractions from the
regular sprint team work.

The Bat Team commences Monday morning with a brief planning meeting, to choose which technical debt improvements
will be their focus during the week. Aside from that planning, their work is mostly reactionary according
to the needs of production support that week.

The team does async Slack standup reports each day, listing what happened yesterday, their plans for today,
and any blockers they are experiencing. The role of the engineering lead is to remove those blockers.

The team does a retrospective each Friday to reflect on the week and determine any recommendations
for the next team.

## Protocols

### Pull Requests

Drop links to PRs in the #appeals-batteam channel with the :git-pull-request: emoji. We review each others'
PRs, which typically fix tests or Sentry-alert-related bugs.

### Flakey tests

A signficant blocker for sprint teams is flakey tests. Right now we track them on a single
[GitHub issue](https://github.com/department-of-veterans-affairs/caseflow/issues/10516).

We spend time-boxed effort to fix the tests, and if we can't do it in the 1 or 2 hours we allot ourselves,
we skip the tests with a reason that refers to the CircleCI URL with the flake and a note about Bat Team efforts.

If you skip the test, consider adding the reason why to the
[Engineering Huddle agenda](https://github.com/department-of-veterans-affairs/caseflow/issues/10569)
if you think it merits wider conversation.

### Slack

Join the #appeals-batteam channel. Support and product folks will be in there and will bring issues to our attention.

If you want to acknowledge a slack message but don't have time to look at it immediately, use the :bat:
emoji response.

If you are actively looking into a slack message, add the :eyes: emoji response.

When a slack message has been adequately addressed (question answered, or GitHub issue created, etc),
add the :white_check_mark: emoji.

Prioritize pairing during investigations. This gives everyone a chance to learn about parts of Caseflow that
they might not know as well.

### Sentry and Slack

Each Bat Team member should take responsibility for one or more Slack channels and monitor for Sentry alerts. These
come from the production Caseflow system.

When a new Sentry alert appears in Slack, it should be investigated asap. If you cannot investigate it immediately,
emoji tag it with the :bat: emoji.

Prioritize pairing during investigations. This gives everyone a chance to learn about parts of Caseflow that
they might not know as well.

If a Github ticket already exists for the underlying issue, the Sentry alert should be ignored for a month.

If a Github ticket does not yet exist, create a Github ticket, with a link to the Sentry incident
in the ticket description. Add the `sentry-alert` label to the new ticket, and any appropriate product-specific labels.

The key evaluation is whether this incident reflects an immediate production issue,
particularly affecting data integrity, or whether it can be picked up during normal sprint planning.
If it's an immediate production issue, you should escalate to the tech lead for the affected feature,
and consult with them about next steps. If it's an outage of some kind, we should convene folks in #appeals-swat.
The Bat Team should do just enough investigation to determine further action.

Mark the Sentry alert in Slack with the green checkmark emoji when it has been triaged, and you can ignore the alert
in Sentry for a month.

# Frequently Asked Questions

## Preparations

To serve on Bat Team you will need to have:

* SSM access to production environment
* A working CAG or GFE/VPN system
* A production Caseflow account

## First responder

[Read the docs](https://github.com/department-of-veterans-affairs/appeals-deployment/blob/master/docs/first-responder-manual.md)

## Slack channels we monitor
Channels & general volume (updated 2019/09/23).

Consider updating the channel topics with who is watching the channel for the week

* [ ] #appeals-app-alerts (many) 
* [ ] #appeals-certification (v. quiet)
* [ ] #appeals-demo (v. quiet)
* [ ] #appeals-dispatch (1-5/day)
* [ ] #appeals-efolder  (1-5/day)
* [ ] #appeals-hearings (1-5/day)
* [ ] #appeals-idt (1-5/day)
* [ ] #appeals-job-alerts (many) 
* [ ] #appeals-queue-alerts (many) 
* [ ] #appeals-reader (many) 

### Slack channels we currently don't monitor
Due to high number of alerts we can't do anything with, we are not actively watching these channels
* [ ] #appeals-intake-alerts (many) 

## If VBMS API is throwing an error, whom do I contact?
Use `#caseflow-vbms-dev` channel to post the error in question. Provide error GUID. Example can be found [here](https://dsva.slack.com/archives/CK466V65V/p1561997500004300)

## If I have a question about VACOLS.
* Take a look at [VACOLS database tables](https://github.com/department-of-veterans-affairs/appeals-pm/blob/master/VA%20Tech%20System%20Documentation/VACOLS/VACOLS%20Database%20Tables.csv)
* If this question cannot be answered by the Caseflow team, create a Github issue in `dsva-vacols` [repo](https://github.com/department-of-veterans-affairs/dsva-vacols/issues)

## If I receive a support issue regarding Dispatch claim being "stuck".
1. Look for a Sentry error in `#appeals-dispatch` channel.
1. If the error is related to `AASM::InvalidTransition`, that means the state transition is invalid.
1. Find the associated dispatch task in the `dispatch_tasks` table.
1. Choose the appropriate state for the task by referencing the `aasm` machine in `Dispatch::Task` model and update the task manually using production console.
1. Example of a similar problem can be found [here](https://dsva.slack.com/archives/CHX8FMP28/p1561996067122700).


## If an Automatic Case Distribution job fails to run and errors with ActiveRecord::RecordNotUnique how do I fix it?
1. Look for the Sentry error and identify the `case_id` (or `vacols_id`) value.
2. If it's an integer, it's a legacy (VACOLS) case.
3. Review the tasks assigned to the `LegacyAppeal` with that vacols_id.

```
appeal = LegacyAppeal.find_by(vacols_id: the_case_id)
puts appeal.structure_render(:id, :status)
```

3a. If it does not have any tasks where the `status` is `assigned`, it may need to be re-distributed. In that case, update the existing `DistributedCase` with that `case_id` value to append the string `-attempt1` to the value. The judge should then be able to re-run the Distribution job via the "Request more cases" button.
```
the_case_id = # case ID value identified above
DistributedCase.find_by(case_id: the_case_id).update!(case_id: "#{the_case_id}-attempt1")
# should return true
DistributedCase.find_by(case_id: the_case_id)
# should return nil
```

3b. If the `LegacyAppeal` has assigned tasks, the VACOLS location may just need to be updated, which will pull it out of the eligible-for-distribution pool.
* If the appeal has open hearing tasks, the location should be updated to 'Caseflow'.
    ```
    appeal = LegacyAppeal.find_by(vacols_id: the_case_id)
    AppealRepository.update_location!(appeal, LegacyAppeal::LOCATION_CODES[:caseflow])
    ```
## Stop Sentry from sending [Alert] on to Slack

sentry to slack alerts are controlled here: https://github.com/department-of-veterans-affairs/appeals-deployment/tree/master/ansible/roles/caseflow-jobs/files/sentry-to-slack

## Uncancel an Appeal accidentally closed by Closing Last Issue

If a user closes an issue trying to replace it, they will trigger cancellation of the case. See [this slack thread](https://dsva.slack.com/archives/CHX8FMP28/p1569254042098800)

The process to fix this is to reopen the issue, uncancel the Root, JudgeDecisionReview, and AttorneyTasks, and instruct the User to add the corrected issue before closing the other one.

Example code:
```
uuid = ""
appeal = Appeal.find_by(uuid: uuid)
appeal.eligible_request_issues.count
appeal.issues[:request_issues].last.update!(closed_at: nil, closed_status: nil)
appeal.eligible_request_issues.count 
puts appeal.structure_render(:id,:status)
attorney_task_id = ""
judge_dr_task_id = ""
root_task_id= ""
Task.find(root_task_id).update!(status: Constants.TASK_STATUSES.on_hold)
Task.find(judge_dr_task_id).update!(status: Constants.TASK_STATUSES.on_hold)
Task.find(attorney_task_id).update!(status: Constants.TASK_STATUSES.assigned)
puts appeal.structure_render(:id,:status)
```

## Creating a new Job Alert for Slack

[See this guide](https://github.com/department-of-veterans-affairs/appeals-deployment/blob/master/docs/setting-up-a-caseflow-cron-job.md)

## Cancel an Attorney Task & Return to Judge Assign Queue

[This will soon be an option for the Judge the JudgeDecisionReview Task is assigned to.](https://github.com/department-of-veterans-affairs/caseflow/issues/12115)

Info needed: Appeal ID, designed assignee for the JudgeAssignTask.

```                                                                                                                     
uuid = ""
user_to_assign_id = ""
appeal = Appeal.find_by(uuid: uuid)
puts appeal.structure_render(:id, :type, :assigned_to_id, :status)
attorney_task_id = ""
judge_dr_task_id = ""       
completed_judge_assign_task_id = ""
atty_task = Task.find(attorney_task_id)    
judge_dr_task = Task.find(judge_dr_task_id)
completed_judge_assign_task = Task.find(completed_judge_assign_task_id)
user_to_assign = User.find(user_to_assign_id)             
ActiveRecord::Base.transaction do
  atty_task.update!(status: Constants.TASK_STATUSES.cancelled)
  judge_dr_task.update!(status: Constants.TASK_STATUSES.cancelled)  
  JudgeAssignTask.create!(appeal: appeal, parent: appeal.root_task, assigned_to: user_to_assign)  
end
```
