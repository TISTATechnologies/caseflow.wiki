# Part 1: Brief overview of 'Task Tree' (5-10m?)

## What do we mean by Task Tree?
Three options (currently):
* Most often: parent-to-child relationship
* Sometimes: Rails Object Inheritance
* Sometimes: Created order (more properly, a task graph)

Or sometimes a combination of these! 

## Parent Child Relationship
Set via the `parent_id` on a task
Example - a completed hypothetical ES docket appeal with Colocated and QR tasks 
Follows some structural norms (most of the time…)
Organization task with a user task child
Mostly true within Queue tasks
Exception: Judge & Attorney tasks - no org
Exception: QR - sometimes doesn't bother with a user task
Child tasks block Parent task
Within Queue, this is now always true, to the best of my knowledge
All hearing related tasks live under HearingTask
Except Colocated & Mail subtypes?
how tasks relate to each other in this tree has changed over time
previously valid task trees are no longer, but still exist for appeals that were extant before the change, _in some cases_
Sometimes they were morphed
Sometimes they were intentionally or unavoidably not changed
Sometimes we're waiting to change them (e.g. on hold)

## Rails Object Inheritance
The whole inheritance chart
Less visual, but more manageable, grep queries!
Inherits Task:
git grep "< \<Task\>" app/models/tasks
Inherits MailTask:
git grep "< \<Task\>" app/models/tasks
Inherits _any_ task type:
git grep "< .*Task\>" app/models/tasks
Shows
where to find behavior not overridden by the child class
where to look for validations
a pattern we follow a lot in Organizations can have validations invoked at the parent class, with conditions defined differently in the child class! 
https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/task.rb#L30 
https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/organization.rb#L69


what is being invoked upon calling super
Walkthrough: 
Visual
https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/task.rb#L112

## Created Order
Newest lens! For any given appeal, shows what tasks were created before and after the other
Documented in the Data-Driven Documentation of Task Trees Deep Dive
Gives insight into real production task creation order, and can help reveal behavior.

# Part 2: A diversion into Task Actions & Who Can Do What  (10m)
## The Functions
### `actions_allowable?(user)` - "Should this user have actions?" _(ish)_
Defined initially in Task with a few overrides.
* Task: is the task open and Not an org task with a user child task assigned to this user
* RootTask: Overrides Task's definition; always returns true
* HearingAdminActionTask: Extends via super, also checks the user is a Hearings manager or Hearings Admin
* ChangeHearingDispositionTask: Extends via super, also checks the user is a Hearings Admin
### `actions_available?(user)` - A wrapper around actions_allowable that intended to disallow doing actions to on_hold tasks. _(ish)_
Defined initially in Task with a few overrides.
* Task: false if on hold (unless timed hold) AND actions_allowable?
* RootTask: Overrides Task's definition; always returns true
* ColocatedTask: Overrides Task's definition; returns true if task is open
* NoShowHearingTask: Overrides Task's definition; just calls  actions_allowable?
### `actions_available_unwrapper(user)` - a helper function for the Task serializer
a good lesson in smaller, focused PRs. #7484 touched 36 files and wasn't related to the task serializer, so the reasoning is lost.  
We call this method instead of available_actions in a dozen tests. I have done this. It is probably the wrong function, but an understandable mistake!  
### `available_actions(user)` - the meat of the logic!
defined **26 distinct times** in the Inheritance model . Sometimes refers to the `super` function, sometimes does not. 

actions returned often consider some combo of:  
* is the task is assigned to the user
* is the task is assigned to the user's Organization
* is the task is assigned to another user in the user's Organization
* is the user is an Admin of the Organization of the assigned to user
* is the parent task assigned to this user
* and more
Echo is aware this is a pain to understand, and would love to refactor it!

### So how do I see what actions a user has on a task?
Unfortunately, there is no easy answer. You need to interrogate the code for which, if any, of the checks it runs first (`actions_available?` or `actions_allowable?`), confirm that is `true` for your user, and then check `available_actions` returns.  
There is not an easy way for a non-technical person to answer this question, currently, beyond User Impersonation.

# Part 3: Debugging on Bat Team with Task Tree (15m)

I largely use the Task Tree through structure_render(:id, :status) to determine the what the general step of the process the appeal is at

We're at initial translation, on a timed hold
```
Appeal 201 [id, status]
└── RootTask 596, on_hold
    └── DistributionTask 597, on_hold
         └── TranslationTask 601, on_hold
              └── TimedHoldTask 597, assigned
```

We're at Judge Assign, but in Colocated
```
Appeal 1 [id, status]
└── RootTask 1, on_hold
    ├── DistributionTask 2, completed
    └── JudgeAssignTask 3, on_hold
        └── ExtensionColocatedTask 594, on_hold
            └── ExtensionColocatedTask 595, assigned
```
We're at the Evidence Window stage
```
Appeal 201 [id, status]
└── RootTask 596, on_hold
    └── EvidenceWindowTask 597, assigned
```
We got to Dispatch, but the case was returned to the Judge for a correction
```
Appeal 11 [id, status]
└── RootTask 31, on_hold
    ├── DistributionTask 32, completed
    ├── JudgeAssignTask 33, completed
    ├── JudgeDecisionReviewTask 34, completed
    │    └── AttorneyTask 35, completed
    └── BvaDispatchTask 36, on_hold
         └── JudgeDispatchReturnTask 34, assigned
```

Did the Caseflow User close the last issue on appeal? Ask for the closed_at value structure_render(:id, :status, :closed_at) and find the ones that match/are right after the updated_at value on the last updated issue. Those need reopened!

Are we looking at a Legacy Appeal? We only truly keep ColocatedTasks for LegacyAppeals. LegacyJudgeTasks and LegacvyAttorneyTasks are ephemeral and only created in memory to reflect the state in VACOLs. They do not persist once the appeal moves on.  
This is why LegacyTask and Task do not share an inheritence tree! They are fundamentally distinct objects. 


Bat team faq, standard commands / shoutcuts/cheatsheets

explain how I created them

# Part 4: Interesting Info & Questions raised by the Data Driven Documentation (10m)

TBD
dive into one task, and talk through interesting information given and questions raised that can spur off time boxed investigations


# MISC
link the Tasks Frustrations ticket
upfront: echo only has expertise and control of Queue focused tasks; but very little insight into other tasks (i.e. Hearing Tasks and Intake tasks)
