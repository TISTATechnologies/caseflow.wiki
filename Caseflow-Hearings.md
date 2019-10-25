[See an archive of hearing planning/research docs here](https://github.com/department-of-veterans-affairs/appeals-team/tree/master/Project%20Folders/Caseflow%20Projects/Hearings)

### Objective

This document is intended to guide engineers through hearings-related code. It details the overall business logic of the hearings app, explanation of data and terms that are unique to hearings, and the rationale behind some engineering decisions. While this document is not intended for product managers and designers, the information *is* intended to be relatively high-level and and may be of some use to them.

## What is a Hearing?

Hearings are one of the largest backlogs in the Appeal process due to the number of requests and the logistics of conducing them. There are three types of hearings conducted by the Board of Veteran Affairs (travel, in person, and video hearings). The common recommendation outside of an office one one from the VA is for video hearings.

At these hearings, a VLJ meets with a veteran or representative to go over the case. It is **not** a defense but a chance for a Veteran to provide additional details. After a hearing is conducted, the recordings are sent to the transcription office, and then entered into VBMS.

### Legacy Hearings vs. AMA Hearings

### Types of Hearings

### Hearing Dispositions

| Disposition | Description |
|:---:|:---:|
| Held | |
| Cancelled | |
| Postponed | |
| No Show | |

**Cancelled Hearing vs. Withdrawn Hearing**

## The Hearings Implementation

### Hearing Days

Build Hearing Schedule

### Hearings Task Model

### Getting a Hearing Task

### Veterans Waiting to Be Scheduled

Geomatching

### Scheduling Veterans

Full hearing days
Assign Hearing Form

### The Hearing Schedule and The Daily Docket

The hearing schedule can be considered the front page of the hearings app. It organizes [Hearing Days](#hearing-days) by regional office and date and is the entry point into each Hearing Day's Daily Docket. A Daily Docket is a list of all the hearings for that day at a given regional office. A subset of hearings data ([`DailyDocketRowInputs.jsx`](https://github.com/department-of-veterans-affairs/caseflow/blob/master/client/app/hearings/components/dailyDocket/DailyDocketRowInputs.jsx)) is available to edit on this page. For Judges, this is primarily used to update the hearing's disposition or mark the case Advance on Docket (AOD). Hearing coordinators may update disposition but will more often use it to update the hearing's time.

The Daily Docket contains a handful of edit options at the top of the page ([`DailyDocketEditLinks.jsx`](https://github.com/department-of-veterans-affairs/caseflow/blob/master/client/app/hearings/components/dailyDocket/DailyDocketEditLinks.jsx)) that allows admins to edit the hearing day's judge or assigned coordinator, delete the hearing day altogether (if there are no hearings associated), or lock the hearing.

### Locking a hearing

Any user with the ability to `Edit HearSched` or `Build HearSched` can "lock" a hearing. This prevents any additional hearing from being added to the hearing, as if the hearing day were full ([`HearingDay#hearing_day_full?`](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/hearing_day.rb#L95-L97)). In addition, the `HearingDispositionChangeJob` [automatically locks](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/jobs/hearing_disposition_change_job.rb#L13) a Hearing Day 24 hours after the hearing date. 

> **More about `HearingDispositionChangeJob`**

> [As mentioned](#hearings-task-model), the `AssignHearingDispositionTask` on an appeal is open in the time between when a hearing is scheduled and 24 hours after the hearing date. If a hearing coordinator has not manually completed this task, the `HearingDispositionChangeJob` will find all open tasks where the hearing date was more than a day ago and complete the task. Based on the [hearing's disposition](#hearing-dispositions), will push this appeal along the appeal's process. 

### AOD Cases

### For Hearing Coordinators

Hearing Details  
Current State of Transcription

### For Judges

VLJ Worksheet  
Editing Issues  
Hearing Prep

### For VSOs and Representatives

### Virtual Hearings

### What Happens After Hearings?