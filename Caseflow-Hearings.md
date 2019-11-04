[See an archive of hearing planning/research docs here](https://github.com/department-of-veterans-affairs/appeals-team/tree/master/Project%20Folders/Caseflow%20Projects/Hearings)

### Objective

This document is intended to guide engineers through hearings-related code. It details the overall business logic of the hearings app, explanation of data and terms that are unique to hearings, and the rationale behind some engineering decisions. While this document is not intended for product managers and designers, the information *is* intended to be relatively high-level and and may be of some use to them.

## What is a Hearing?

Hearings are one of the largest backlogs in the Appeal process due to the number of requests and the logistics of conducting them. There are three types of hearings conducted by the Board of Veteran Affairs (travel, in person, and video hearings). The common recommendation outside of an office one one from the VA is for video hearings.

At these hearings, a VLJ meets with a veteran or representative to go over the case. It is **not** a defense but a chance for a Veteran to provide additional details. After a hearing is conducted, the recordings are sent to the transcription office, and then entered into VBMS.

### Legacy Hearings vs. AMA Hearings

#### Types of Hearings
 - Central Hearing
 - Video Hearing
 - Travel Board

#### Dispositions

| Disposition | Description |
|:---:|:---:|
| Held | |
| Cancelled | |
| Postponed | |
| No Show | |

#### Cancelled Hearing vs. Withdrawn Hearing

### Hearings Pages Overview

| name | url |
|:----:|-----|
| Hearing Schedule | `/hearings/schedule` |
| ![](https://user-images.githubusercontent.com/2473869/67690217-e11ef080-f972-11e9-8bd2-fd0d107ce05e.png) | **users:**  `judges`, `attorneys`, `coordinators`, `VSOs`<hr>A list of all upcoming [Hearing Days](#hearing-days). VSOs can only see days where they have veterans they are representing. Judges by default can only see days that they are assigned hearings but can toggle to see the full list by clicking `Switch View` > `Full Hearing Schedule`> `Complete Hearing Schedule`<br>|
| Daily Docket | `hearings/schedule/docket/:hearing_day_id` |
| ![](https://user-images.githubusercontent.com/2473869/67690170-d06e7a80-f972-11e9-8250-d25818d21b96.png) |**users:** `judges`, `attorneys`, `coordinators`, `VSOs`<br>**navigation:** click any date link on Hearing Schedule<hr>The complete list of hearings for a Hearing Day. Allows users to edit basic hearing details like disposition and hearing time. Judges and VSOs can only see hearings that are assigned to them.<br>|
| Hearing Details | `hearings/:hearing_id/details` |
| ![](https://user-images.githubusercontent.com/2473869/67690126-c0ef3180-f972-11e9-8783-25d34618c555.png)|**users:** `coordinators`, `VSOs`<br>**navigation:** Click `Edit Hearing Details` link on hearing's row in daily docket *or* in hearings section of case details. These links are only visible to coordinators.<hr>Main page that allows coordinator to edit all hearing data. For AMA hearings only, can also edit transcription details<br>|
| Hearing Worksheet | `hearings/:hearing_id/worksheet` |
| ![](https://user-images.githubusercontent.com/2473869/67690100-b46ad900-f972-11e9-8f5e-2b70f2cbead2.png)|**users:** `judges`, `(some) attorneys`<br>**navigation:** Click `Edit VLJ Worksheet` link on hearing's row in daily docket *or* in hearings section of case details. These links are only visible to judges.<hr>Judges use the worksheet to take notes during the hearing. For legacy hearings, they can edit issues directly from this page. For AMA cases, they must edit issues from the Case Details page. [See issue](https://github.com/department-of-veterans-affairs/caseflow/issues/10562) |
| Assign Hearings | `/hearings/schedule/assign?roValue=:ro_key` |
| ![](https://user-images.githubusercontent.com/2473869/67689959-7d94c300-f972-11e9-8860-42092ac526fa.png) |**users:** `coordinators`<br>**navigation:** from Hearing Schedule, click `Schedule Veteran` button then select an regional office from the dropdown<hr>Grouping of veterans with open Schedule Hearing Tasks for a given RO. The left column lists all future Hearing Days with open slots. The first tab lists all veterans that have already been scheduled for that date. The "Waiting" tabs provides links for coordinators to navigate to case details page and schedule veterans with the RO and Hearing Date pre-populated <br>|
| Schedule Veteran| (Case Details modal) |
| ![](https://user-images.githubusercontent.com/2473869/67689904-68b82f80-f972-11e9-82c7-cfc12926b6c0.png) |**users:** `coordinators`<br>**navigation:** From Assign Hearings click either `Legacy Veterans Waiting` or `AMA Veterans Waiting` tab then click any link to a  veteran's case details page. A `Schedule Veteran` option will be listed under Case Actions<hr>Allows coordinator to schedule a veteran for a given regional office. Hearing Locations show the list of facilities that the hearing can be held in and uses [geomatching](#geomatching) to find distances to each. Coordinators generally pick the closest location, although it is at their discretion<br>|
| Build Hearing Schedule | `/hearings/schedule/build` |
| ![](https://user-images.githubusercontent.com/2473869/67689846-53430580-f972-11e9-9451-b1f829e4a5e4.png) |**users:** `coordinators (admin)`<br>**navigation:** From Hearing Schedule, click `Build Schedule` button. This button is only visible to hearing coordinator admins<hr>Every 3 - 6 months an admin in the hearings department uploads a spreadsheet that lists what days a regional office and judge are **not** available. We use this data to determine how many hearing days to allocated per RO per day per judge. After the upload is complete the Hearing Schedule will be populated with hearing days for that time frame<br>|

## The Hearings Implementation

### Hearing Days

At 425 I (Eye) St. NW, a judge conducts a hearing in a hearing room. Each room will only hold hearings for a single regional office and--with the exception of St. Petersburg which is assigned 2 rooms--each regional office is only assigned 1 room. 

A `HearingDay` organizes `Hearing`s and `LegacyHearing`s by regional office and hearing room. Generally, a hearing day is also only assigned to one judge, although hearing coordinators have the ability to override the hearing day's judge on the [hearings table](https://github.com/department-of-veterans-affairs/caseflow/blob/622210e52cff4b468385b2396bf4ca105546a04b/db/schema.rb#L628) or [in VACOLS](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/repositories/hearing_repository.rb#L177) by editing the [hearing details](#for-hearing-coordinators)

Each room / `HearingDay` has a maximum number of hearings that can be held (slots) that is determined by the [regional office's timezone](https://github.com/department-of-veterans-affairs/caseflow/blob/622210e52cff4b468385b2396bf4ca105546a04b/app/models/hearing_day.rb#L27-L39). If a hearing day's slots are filled, the coordinator will receive a warning when scheduling a Veteran ("You are about to schedule this Veteran on a full docket. Please verify before scheduling") but will still be able to schedule if they so choose. 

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

Any user with the ability to `Edit HearSched` or `Build HearSched` can "lock" a hearing. This prevents any additional hearing from being added to the hearing day, as if the hearing day were full ([`HearingDay#hearing_day_full?`](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/models/hearing_day.rb#L95-L97)). In addition, the `HearingDispositionChangeJob` [automatically locks](https://github.com/department-of-veterans-affairs/caseflow/blob/master/app/jobs/hearing_disposition_change_job.rb#L13) a Hearing Day 24 hours after the hearing date. 

> **More about `HearingDispositionChangeJob`**

> [As mentioned](#hearings-task-model), the `AssignHearingDispositionTask` on an appeal is open in the time between when a hearing is scheduled and 24 hours after the hearing date. If a hearing coordinator has not manually completed this task, the `HearingDispositionChangeJob` will find all open tasks where the hearing date was more than a day ago and complete the task. Based on the [hearing's disposition](#hearing-dispositions), will push this appeal along the appeal's process. 

### AOD Cases

### For Hearing Coordinators

#### Hearing Details  

#### Current State of Transcription

### For Judges

#### VLJ Worksheet  

Editing Issues  

#### Hearing Prep

### For VSOs and Representatives

### Virtual Hearings

### What Happens After Hearings?