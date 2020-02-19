# How to use this document
This document provides an overview of Intake's functionality from a technical point of view, with inline code to help investigate, diagnose, and resolve issues for the Batteam.

**Shorthand** abbreviations are used to stand for different objects in code snippets, for example an EndProductEstablishment may be referred to as `epe`.  Multiple EndProductEstablishments may be referred to as `epes`.

# Primary Models of interest and shorthand
- Veteran (v)
- User (u)
- Intake (i)
- DecisionReview (dr)
- EndProductEstablishment (epe)
- RequestIssue (ri)
- RequestIssuesUpdate (riu)
- DecisionIssue (di)
- BoardGrantEffectuation (bge)
- LegacyIssueOptin (lio)

Please see [[Intake Data Model]] for more details

# Getting started
Data provided by support:
- User CSS_ID
- Veteran ID
- Decision Review Type
- Decision Review UUID
- End Product / Claim ID

## Finding an Intake
Finding the Intake is often not necessary, but if you only have a user's CSS_ID, it can be a useful place to start.

```ruby
u=User.find_by(css_id: css_id)

# Any intake with a completion_status of "success" will have a "detail".
# A detail can either be a RAMP review, or an AMA Decision Review
is=Intake.where(user_id: u.id, completion_status: "success")

# If you know the type of decision review or the veteran ID, you can narrow it down even more
Intake.where(user_id: u.id, detail_type: "HigherLevelReview", veteran_file_number: v.file_number)

# From the intake, you can get the decision review by calling detail
i.detail
```

## Finding a Decision Review
### Given a Veteran ID
Often in Batteam, we are given the veteran ID:
https://appeals.cf.ds.va.gov/search?veteran_ids=477226

```ruby
v=Veteran.find(477226)

# From there, if you know the Decision Review Type, you can try to find the Intake or Decision Review
is=Intake.where(veteran_file_number: v.file_number)
hlrs=HigherLevelReview.where(veteran_file_number: v.file_number)
scs=SupplementalClaim.where(veteran_file_number: v.file_number)
as=Appeal.where(veteran_file_number: v.file_number)
```

### Given a UUID
Sometimes we get the actual UUID and Decision Review Type from an edit URL:
https://appeals.cf.ds.va.gov/supplemental_claims/a8e27ef6-6776-4138-b848-cce9348ac452/edit

```ruby
hlr=HigherLevelReview.find_by(uuid: "a8e27ef6-6776-4138-b848-cce9348ac452")
```

### Given a Claim ID
If you are provided with a claim_id, or an end product's ID, you can first try to find the End Product Establishment:

```ruby
epe=EndProductEstablishment.find_by(reference_id: 1234567)

# Look at the epe.source_type to find out what kind of End Product it is for
# For HigherLevelReview and SupplementalClaim you can get the decision review from:
dr=epe.source

# If the source is a DecisionDocument, you can get the Appeal like:
a=epe.source.appeal
```

## Finding a veteran
If you have an Intake, DecisionReview, or EndProductEstablishment, you can easily get to the veteran.
```ruby
v=i.veteran
v=dr.veteran
v=epe.veteran
```

## Finding a RequestIssuesUpdate
If there is a problem with the Edit screen, a good place to start is looking at the Decision Review's updates:
```ruby
rius=RequestIssuesUpdate.where(review_type: dr.class.name, review_id: dr.id)
```

# What to look at next
Once you have a decision review, where you go depends on the problem reported in Batteam.

## Problem with an end product
First find the end product establishment:
```ruby
epes=dr.end_product_establishments
```

### If there is no end product establishment
If there is no end product establishment, then check if there were any eligible request issues that would be processed in VBMS.  If there are no eligible issues, then no EPE is created.
```ruby
dr.request_issues.map(&:ineligible_reason)
```

### If an End Product Establishment is found
If the epe has a reference_id, then it has been established in VBMS.
You can look at the actual End Product data from BGS:
```ruby
ep=epe.result

# This allows you to compare the EPE to the EP, such as if the status, and the epe.code and ep.claim_type_code matches
```

### If the End Product is not established:
```ruby
# If the epe does not have a reference_id, then it has not yet established. You should be able to see an error message for why.  

# You can check the decision review:
dr.establishment_processed_at
dr.establishment_error

# How to reattempt a Decision Review with an error:
DecisionReviewProcessJob.new.perform(dr)

# If the Decision Review was successfully established, you can try looking at RequestIssuesUpdates for that Decision Review
rius=RequestIssuesUpdate.where(review_type: dr.class.name, review_id: dr.id)

riu.processed_at
riu.error

# Reattempting a riu happens the same way:
DecisionReviewProcessJob.new.perform(riu)
```

For End Products that have failed to establish, we keep track of the upstream errors with the `upstream-error` label. If these are ongoing issues we are trying to resolve with external stakeholders, they are in the **Icebox** column. If they are in a regular engineering column, then it's something we have engineering work to do on.

## Problem with an issue
The life of an issue:
Prior decision -> Request Issue on AMA form -> New Decision

### Prior decisions
In order for an issue to be added as a request issue to an AMA Decision Review, it should first have a prior decision.

To see prior decisions that we know about:
```ruby
dr.contestable_issues
```

#### Nonrating issues
If the issue is a nonrating issue and it has not yet been through AMA then we do not have access to prior decision data for it and raw data needs to be entered by the user.

The user will enter:
- A description
- A category
- A decision date

Once the issue has an AMA decision, then that decision becomes a contestable issue in the future.

#### Rating issues
We get data for prior decisions on rating issues from BGS.
```ruby
rs=v.ratings

# You can look at the issues on a rating with:
is=r.issues
```

These are saved with the rating issue reference ID in Caseflow.

#### Unidentified issues
If an issue is a rating issue, and it's not showing up, the user can add it as an unidentified issue. These have the is_unidentified flag set to true.  This is currently what users should do if the rating issue is missing.

### Request issues
Once an issue is added to a decision review, it becomes a request issue.  Some of these are closed immediately due to ineligibility (see `ri.ineligible_reason`).

If a request issue is processed in VBMS, it will have an EPE:
```ruby
ri.end_product_establishment
```

#### Contentions
If a Decision Review is processed in VBMS, a contention will be added to the End Product representing the request issue.

```ruby
# If the contention still exists, you can look at the VBMS data for it with this:
ri.contention
```

**Editing a contention**
Contention text can be edited in the Caseflow UI. If so, they will have an `edited_description`. If this has been successful, `contention_updated_at` will be populated.
This is done through RequestIssueContention.

**Deleting a contention**
If a request issue is removed from a Decision Review, the contention is removed. This is also done through RequestIssueContention.

If successful, `contention_removed_at` will be populated.

Deleting a contention can fail if the contention is in the process of being decided and is connected to a new rating issue. It can also fail if the contention has an exam scheduled.

If the veteran has a locked rating, which means there's a rating that is actively being worked on, we are not able to fetch it. We detect these if the rating that a request issue is associated with does not show up in the veteran's ratings when we fetch them from BGS.  If a rating connected to a request issue is locked, it is presumed that the contention may have a new rating issue associated to it, so removal is prevented.

To see if a request issue might have a rating issue (if it's not locked):
```ruby
ri.end_product_establishment.associated_rating
```

Currently, we do not detect if a contention has an exam scheduled, but accounting for this is planned.

If an End Product has no more contentions on it, because all of the issues have been removed, the End Product gets cancelled.  Therefore, if manually removing a request issue, it is best to do it through RequestIssuesUpdate.

### Decision issues
Once a request issue's End Product is cleared, we start pinging VBMS and BGS to see if there's a decision issue.
For nonrating issues, the request issue only needs to have a contention_disposition:
```ruby
ri.contention_disposition
```

For rating issues, they must have both a contention disposition, and a new rating issue.
```ruby
ri.matching_rating_issues
```

Once these conditions are met, then decision issues are created. They can be accessed through:
```ruby
ri.decision_issues
```
If these conditions ARE met, but there is no decision issue, then the job may have expired. To re-attempt, try:

```ruby
ri.sync_decision_issues!
```

## Remand Supplemental Claims
If an issue gets a remanded disposition - remanded, DTA error, or Difference of Opinion, then we automatically generate a Supplemental Claim contesting that decision. These are called Remand Supplemental Claims.

In order for a remand supplemental claim to be created, the original review must have decision issues, and at least one of them needs to have one of those types of dispositions.

From the original review:
```ruby
# Check if there are remand supplemental claims
dr.remand_supplemental_claims

# If not, check the decision issues
dr.decision_issues
dr.decision_issues.map(&:disposition)
```

If there are not decision issues with a remanded disposition, please see the Decision Issues section to check if the request issue has met the required conditions for getting a decision issue.  If so, you can try syncing the decision issues.  If not, you can report to Support why it hasn't happened yet, such as not having a decision issue, or not having the correct disposition.

From the remanded supplemental claim, you can access the original claim:
```ruby
dr.decision_review_remanded
```