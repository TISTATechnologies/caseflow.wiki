# Stuck Appeals

Stuck appeals are AMA or legacy appeals that are temporarily stalled or cannot progress without fixing the underlying data. Stuck appeals delay Veterans from receiving their benefits.
This page organizes stuck appeals according to what caused the appeal to be stuck (rather than the symptoms) because the cause (for the most part) determines what solution is applied.

Causes and typical solutions:
* **Due to user action** -- If the action is accidental or a misunderstanding, a UI redesign or warning message may be needed to alert the user.  If the user needs to undo the action, an engineer may need to fix it manually.
* **Due to manual modification** -- If an engineer made incorrect changes or made changes without also updating other data that is typically changed, then more engineer training and/or better documentation is needed.
* **Due to a bug** -- These are usually quickly identified and quickly fixed. A solution for reducing bugs is outside the scope of this topic.
* **Due to external data service** -- An unexpected change in external data may result in a stuck appeal. Caseflow should validate such data at the interface boundary and log errors for assessment, possibly presenting error details to the user so they can address the problem with the external data service.

To streamline investigation into stuck appeals, the following sections describe instances for each cause with the intent of reducing investigation ramp-up time and collecting all possible scenarios for stuck appeals.

---
## Due to user action
Typical solution: update UI or user training


### Actions causing appeal to be cancelled

### StuckVirtualHearingsChecker

### StuckAppealsChecker > AppealsWithClosedRootTaskOpenChildrenQuery (user acts on a dispatched appeal)

### TasksAssignedToInactiveUsers (lack of UI for self-service)

---
## Due to manual modification
Typical solution: engineer training and documentation


### Unexpected task assignment

### Odd task tree

### Appeals without active task

### OpenTasksWithClosedParents

---
## Due to bug
Typical solution: update code


### Odd task tree

### Appeals without active task (will be fixed with EngineeringTask)
#
### StuckAppealsChecker > AppealsWithNoTasksOrAllTasksOnHoldQuery


### PendingIncompleteAndUncancelledTaskTimersChecker

### StuckAppealsChecker > AppealsWithClosedRootTaskOpenChildrenQuery (bug in the IHP Task creation code)

---
## Due to (external) VACOLS

### UntrackedLegacyAppealsChecker

## Due to (external) VBMS

### Can't upload decision doc (from IDT) to VBMS



