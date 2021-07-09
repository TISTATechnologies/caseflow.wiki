# Hearing task trees
**Disclaimer**: There are exceptions to all of these cases in the data. The visualizations and descriptions below are meant to be illustrative, not exhaustive.


## Legend
![](https://user-images.githubusercontent.com/772939/125121334-c7c7c480-e0c1-11eb-87c8-5cfcbdff5c54.png)


## Hearing task parents and children
HearingTasks are parented by a RootTask (legacy appeals) or a DistributionTask (AMA appeals). A distribution or root task can have many hearing task children.

A HearingTask has only one ScheduleHearingTask child.

![](https://user-images.githubusercontent.com/772939/125123831-30647080-e0c5-11eb-8194-9ce0bb6745f6.png)

_Note: In the following diagrams the DistributionTask or RootTask parent is generally left out unless it's relevant to the action being described (as is any other part of the appeal's task tree). For simplicity the diagrams always show a DistributionTask as the HearingTask's parent._


## Scheduling a hearing
Scheduling a hearing completes the ScheduleHearingTask and creates an AssignHearingDispositionTask as a child of the HearingTask.

![](https://user-images.githubusercontent.com/772939/125123166-50476480-e0c4-11eb-9b28-3dfc04601248.png)


## Assigning a hearing's disposition

### Held
Selecting the "Held" disposition for a hearing puts the AssignHearingDispositionTask on hold and creates a TranscriptionTask as a child of it.

AMA appeals also have an EvidenceSubmissionWindowTask opened for 90 days and assigned to the Mail organization (unless the appellant waives it).

![](https://user-images.githubusercontent.com/772939/125123109-4160b200-e0c4-11eb-8f8d-53245f333876.png)


### Postponed or Scheduled in Error
Selecting the "Postponed" or "Scheduled in error" disposition cancels the AssignHearingDispositionTask and the parent HearingTask. It also creates a new HearingTask and child ScheduleHearingTask, which might get completed shortly thereafter if the user reschedules immediately.

![](https://user-images.githubusercontent.com/772939/125123159-4e7da100-e0c4-11eb-855a-d307958a7547.png)


### No show
Selecting the "No show" disposition creates a NoShowHearingTask, which goes on hold along with its parent for up to 15 days.

![](https://user-images.githubusercontent.com/772939/125123145-4c1b4700-e0c4-11eb-91e6-b302e530f7c1.png)



#### When the no show timer expires
If after 15 days a user has not already cancelled or completed the task with an action, the TimedHoldTask, parent NoShowHearingTask, and grandparent AssignHearingDispositionTask are all completed. HearingTasks for legacy appeals will be completed at this point, but HearingTasks for AMA appeals will remain on hold while an EvidenceSubmissionWindowTask is opened for 90 days and assigned to the Mail organization.

![](https://user-images.githubusercontent.com/772939/125123137-4a518380-e0c4-11eb-9ca7-7af62816a11a.png)



### Cancelled
Selecting the "Cancelled" disposition cancels the AssignHearingDispositionTask and the parent HearingTask. AMA appeals also have an EvidenceSubmissionWindowTask opened for 90 days and assigned to the Mail organization.

![](https://user-images.githubusercontent.com/772939/125121348-cb5b4b80-e0c1-11eb-8284-48931926e92f.png)




### Changing a disposition

If a disposition hasn't been entered after 48 hours, Caseflow creates a ChangeHearingDispositionTask parented by the HearingTask and assigned to the Hearing Admin organization.

Hearings Management team members can also create a ChangeHearingDispositionTask with the "Send for hearing disposition change" action on some tasks (e.g., a no show hearing task). 

![](https://user-images.githubusercontent.com/772939/125121361-d1512c80-e0c1-11eb-8b63-f2fcfb2ac84f.png)



## Less common hearing tasks

### Confirm schedule hearing
When a judge or attorney adds an admin action to "Confirm schedule hearing", it creates a top-level ScheduleHearingColocatedTask (i.e., it has no parent).

![](https://user-images.githubusercontent.com/772939/125121380-d6ae7700-e0c1-11eb-8b0b-24f627862eb6.png)


When a user in the Hearings Management organization chooses the "Hearing does need to be scheduled" action it completes the ScheduleHearingColocatedTask and creates a HearingTask/ScheduleHearingTask parent and child for the appeal.

![](https://user-images.githubusercontent.com/772939/125121368-d3b38680-e0c1-11eb-928c-ab439960c11d.png)






