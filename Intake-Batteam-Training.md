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
