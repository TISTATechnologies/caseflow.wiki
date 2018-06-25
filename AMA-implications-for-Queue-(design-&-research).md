# How will Caseflow Queue change with AMA?

This document answers this question for **[#905](https://github.com/department-of-veterans-affairs/appeals-design-research/issues/905) — Design & Research planning for AMA/future of Caseflow #905**

## Docket Number
We want to reflect all lanes of dockets when displaying docket number. 

### Users this will specifically affect
- This should appear for all users’ everywhere
- For example:
  - Judges' tables
    - cases to sign
    - cases to assign
    - attorney caseload
  - Judges' case details
    - Issues section

### Potential chanllenges
- Sorting (how we order cases) in tables will get complex
  - Are we sorting by pure dates (across all dockets) or docket dates within docket types?
- Filtering (ascending/descending) done by user
  - Engineering spike ticket for sorting - https://github.com/department-of-veterans-affairs/caseflow/issues/5951
    - Should add requirements asap so we can know what's feasible/desirable
- Table visual display
  - What will the new docket type + label look like?
    - Is it applicable across all products?
  - How much horizontal space will it take within the table
  - Should docket type and docket number be different columns (now that we've saved space by removing actions column)?
  - Impacts every product
- New norm
  - Will the new labels/cues be understood by the greater team? 
  - How will we describe and display what the new docket types are (in a quick way like tooltips)

---

## Editing Issues
When I'm editing issues currently, for legacy appeals, I'm sending information back to VACOLS (rewriting it). When I edit an AMA issue, my issue edits will update our caseflow backend, not the VACOLS backend. 
- Github issue: https://github.com/department-of-veterans-affairs/caseflow/issues/5961 
- Do users need to know that ^?

Resource - [VACOLS deprecation plans](https://docs.google.com/presentation/d/1krrS4kBUHvvAtXqXDtqg2ZCGcQjV1rdK2k0m-01v0Ac/edit?usp=drive_web&ouid=104130188314644782843)
- Legacy issues will read and write to VACOLS DB
- AMA issues will read and write to Caseflow DB

### Users and views this will specifically affect
- Main user: Attorney
- Many other VACOLS users edit issues currently and will have to be given edit-permissions in Caseflow (regardless of if they have a Queue)

### Potential challenges
- Risk of over complicating the communication of “where things live, where to edit” for users

---

## Editing Power of Attorney data
When AMA cases have more than one Power of Attorney per appeal (multiple issues), they'll need to have each of the Power of Attorney assignments editable. 
- Github issue: https://github.com/department-of-veterans-affairs/caseflow/issues/5589

### Users and views this will specifically affect
- Main user: Co-located
- Many other VACOLS users edit POAs currently and will have to be given edit-permissions in Caseflow (regardless of if they have a Queue)

### Potential challenges
- Similar to dealing with multiple admin actions per case, there may be UX complications for showing multiple POA’s per issue.


--- 

## Duration / previous lanes
All new AMA lanes have different timelines, both time for Veteran to submit something, and for the Board to complete work. 
- Post Intake
- Collaboration with Intake

### Potential challenges
- The connection between Intake work and Queue case details
- What is the connection between different appeals for the same issues? Assumption: queue users would benefit seeing appeals that have had a history at the Board. Essentially we are creating *almost* duplicates of appeals, and it would be helpful to proactively join / link or at least refer to the past appeals.


---

## Searching across BVA and VBA
When a user searches for a Veteran's ID, they want to view all cases for a Veteran, open or closed, and across BVA and VBA lanes.
- Case search epic: https://github.com/department-of-veterans-affairs/caseflow/issues/5436
- This could be considered a nice-to-have for October, to be prioritized for February. Users could see that the Veteran has Supplemental Claims or HLRs, 


---  

## Auto-distribution

--- 
