:exclamation: Not to be confused with: :exclamation:  
 - the [[AMA Dispatch]] code
 - [React Action Dispatching](https://react-redux.js.org/using-react-redux/connect-mapdispatch)
 - the [[BVA Dispatch]] Organization

## Overview

### System Architecture

Caseflow Dispatch is the code that handles taking completed cases from VACOLS and creating End Products in VBMS. It sits at the same application level as Caseflow Hearings or Caseflow Queue. 
* [[Caseflow Dispatch Frontend]]

### Process

A nightly job checks for cases ready for Full or Partial Grants, and creates the EstablishClaim object for it in Caseflow. Establish Claims collect, awaiting processing. 

Processing is initiated in the Caseflow Dispatch application when a user with either the `Establish Claim` or `Manage Claim Establishment` role selects the "Establish Claim" button at `/dispatch/establish-claim`. 
[todo, screenshot stage1]

Next at Review Decision the user is prompted to review a document (open question: which doc?) and select any applicable Special Issues for the case. Some special issues create special routing steps later in the process, while others are informational.
[todo, screenshot stage2]

In the default routing path, the user then reviews their selection before creating the end product. 
[todo, screenshot stage3]

Some Special Issues may trigger alternative routes
[todo, screenshots alt_routes]

Supervisors (like css_id: "AMCASURL") can view pending claims at https://appeals.cf.ds.va.gov/dispatch/work-assignments
This page has links to other reports.

### Special Issues Alternate Routing

TODO which SI trigger a new route, which new route, etc

## Technical Implementation

TODO draw the obj model

### Creation
A nightly job [TODO fetch list] checks VACOLS for cases in a particular set of statuses:

**Full Grants**: VBMS cases in HIS status (BVA action completed) with allowed issue(s) and no remanded issue(s) since [TODO the param date]

Partial Grants: VBMS cases in Remand statue, sitting in location 97.

And creates a new EstablishClaim, if one doesn't already exist.

### Process

EstablishClaims are a type of Dispatch::Task, which controls the flow via a state engine (AASM). 

#### State Machine
```
:unprepared -> :unassigned -> :assigned -> :started -> :reviewed -> :completed
```

with `:reviewed` being optional depending on the dispatch process.

EstablishClaims are `:assigned` when a user clicked "Establish Claim" in Caseflow Dispatch

They are `:completed` after the EndProduct has been established in VBMS.

For the full state machine, reference the code.

### End Product

The final output of Caseflow Dispatch is the End Product being created in VBMS

TODO: caseflow models around End Product

## Research Dives

Goal: Migrate info discovered here into the main content above

<details><summary>2020-07-13 Caseflow Dispatch Users Investigation</summary>
https://hackmd.io/SJuHH4e5TmajVBPC562Y2A?view
---
tags: investigation
---
:::success
:ballot_box_with_check: Done
:::
# 2020-07-13 Caseflow Dispatch Users Investigation

## Refs
[Adding New Contentions.... done?](https://dsva.slack.com/archives/CJL810329/p1594134643424200)

## Problem
<!-- What kicked off this dig? -->
gaaaaah, who the eff uses Caseflow Dispatch so we can actually ask them what they need.

## Investigation
<!-- Work log of the investigation. End with your next step -->

what does this look like again in the code

oh, good job past me! https://github.com/department-of-veterans-affairs/caseflow/wiki/Caseflow-Dispatch

EstablishClaim object

```ruby
EstablishClaim.first
=> #<EstablishClaim:0x0000562cbb498b88
 id: 1,
 aasm_state: "unassigned",
 appeal_id: 16,
 assigned_at: nil,
 comment: nil,
 completed_at: nil,
 completion_status: nil,
 created_at: Fri, 10 Jul 2020 15:24:00 UTC +00:00,
 lock_version: 1,
 outgoing_reference_id: nil,
 prepared_at: Thu, 09 Jul 2020 00:00:00 UTC +00:00,
 started_at: nil,
 type: "EstablishClaim",
 updated_at: Thu, 09 Jul 2020 00:00:00 UTC +00:00,
 user_id: nil>

```
started at and user_id look good to me

```ruby
> EstablishClaim.where("user_id IS NOT NULL")
=> []
```

Test data doesn't have any with a user; building hte query with updated_at and appeal id...

```ruby
EstablishClaim.where("updated_at >= ?", 1.month.ago)
EstablishClaim.where("updated_at >= ?", 1.month.ago).where("appeal_id IS NOT NULL").pluck("appeal_id")
EstablishClaim.where("updated_at >= ?", 1.month.ago).where("appeal_id IS NOT NULL").pluck("appeal_id").uniq
```

Ok! prod query:
```ruby
EstablishClaim.where("started_at >= ?", 1.month.ago).where("user_id IS NOT NULL").pluck(:user_id).uniq
```

Prod:
```ruby
irb(main):001:0> user_ids = EstablishClaim.where("started_at >= ?", 1.month.ago).where("user_id IS NOT NULL").pluck(:user_id).uniq
[2020-07-13 11:27:22 -0400]    (32.5ms)  SELECT "dispatch_tasks"."user_id" FROM "dispatch_tasks" WHERE "dispatch_tasks"."type" IN ('EstablishClaim') AND (started_at >= '2020-06-13 15:27:22.411049') AND (user_id IS NOT NULL)
=> [481, 16334, 484, 16231, 462, 6000, 1695, 1637, 1735, 1676, 16400, 13546, 14731]

irb(main):003:0> pp user_ids.sort.map { |user_id| user = User.find(user_id); [user.id, user.full_name, user.email] }
[[462, "LARRY BARNES", "Larry.Barnes@va.gov"],
 [481, "PAUL PETERSON", "paul.peterson1@va.gov"],
 [484, "ARTHUR JENKINS", "Arthur.Jenkins2@va.gov"],
 [1637, "DANOMI BROWN", "Danomi.Brown3@va.gov"],
 [1676, "STEPHANY BRADFORD", "Stephany.Bradford@va.gov"],
 [1695, "CAROLYN MCCLARY", "Carolyn.McClary@va.gov"],
 [1735, "CHRISTOPHER JONES", "Christopher.Jones4@va.gov"],
 [6000, "CHANTEL GONZALEZ-SCOTT", "Chantel.GonzalezScott@va.gov"],
 [13546, "WILLIAM ROLLINS", "William.Rollins2@va.gov"],
 [14731, "EVAN TRAN", "Evan.Tran@va.gov"],
 [16231, "KEYANA RUSSELL", nil],
 [16334, "AVITA CARR", nil],
 [16400, "KIMBERLY STEWART", "kimberly.stewart@va.gov"]]

irb(main):015:0> pp EstablishClaim.where("started_at >= ?", 1.month.ago).where("user_id IS NOT NULL").order(:user_id).group(:user_id).count
[2020-07-13 11:35:37 -0400]    (32.4ms)  SELECT COUNT(*) AS count_all, "dispatch_tasks"."user_id" AS dispatch_tasks_user_id FROM "dispatch_tasks" WHERE "dispatch_tasks"."type" IN ('EstablishClaim') AND (started_at >= '2020-06-13 15:35:37.746578') AND (user_id IS NOT NULL) GROUP BY "dispatch_tasks"."user_id" ORDER BY "dispatch_tasks"."user_id" ASC
{462=>898,
 481=>1379,
 484=>201,
 1637=>311,
 1676=>57,
 1695=>199,
 1735=>51,
 6000=>398,
 13546=>15,
 14731=>2,
 16231=>291,
 16334=>162,
 16400=>57}
```



## Users

user id | cases dispatched this month | Name | Email
-- | -- | -- | --
462 | 898 | LARRY BARNES | Larry.Barnes@va.gov
481 | 1379 | PAUL PETERSON | paul.peterson1@va.gov
484 |201 |ARTHUR JENKINS |Arthur.Jenkins2@va.gov
1637 |311 |DANOMI BROWN |Danomi.Brown3@va.gov
1676 |57 |STEPHANY BRADFORD |Stephany.Bradford@va.gov
1695 |199 |CAROLYN MCCLARY |Carolyn.McClary@va.gov
1735 |51 |CHRISTOPHER JONES |Christopher.Jones4@va.gov
6000 |398 |CHANTEL GONZALEZ-SCOTT |Chantel.GonzalezScott@va.gov
13546 |15 |WILLIAM ROLLINS |William.Rollins2@va.gov
14731 |2 |EVAN TRAN |Evan.Tran@va.gov
16231 |291 |KEYANA RUSSELL |nil
16334 |162 |AVITA CARR |nil
16400 |57 |KIMBERLY STEWART |kimberly.stewart@va.gov
 
</details>