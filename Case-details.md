# Goal 
- link or write goal 
- link to requirements

# Aspects of case details, and their goals
- case snapshot
- issues
- about the veteran
- about the appellant
- hearings
 

# Data in case details, and where it lives
- [Constants](https://github.com/department-of-veterans-affairs/caseflow/tree/master/client/constants) (or data that is dependent on the Veteran's life/circumstance) includes:
  - Remand reasons
  - Co-located admin actions
  - Diagnostic code descriptions (for issues)
  - [Dispositions](https://github.com/department-of-veterans-affairs/caseflow/blob/master/client/constants/VACOLS_DISPOSITIONS_BY_ID.json) (for issues)
  - Judge case evaluation options

Field | Data source for legacy cases | Data source for AMA cases
---|---|---
Veteran name | VACOLS | BGS
Veteran ID | VACOLS | Caseflow
Veteran address | VACOLS | BGS
Veteran DOB | BGS | BGS
Veteran gender pronoun | VACOLS |
Docket number | VACOLS | Caseflow<br>`receipt_date` + database ID
Appellant | VACOLS | BGS
Appellant address | VACOLS | BGS
Power of Attorney | VACOLS + BGS | BGS
Power of Attorney address | VACOLS + BGS | BGS
Issues | VACOLS | Caseflow
Issue dispositions | VACOLS | Caseflow
Appeal type (e.g. AOD) | VACOLS | Caseflow
Hearing type | VACOLS | Caseflow
Hearing date | VACOLS | Caseflow
Hearing disposition | VACOLS | Caseflow
Hearing judge | VACOLS | Caseflow
Regional office | VACOLS | N/A for now

---

# Case snapshot

### About the case
- Type
- Docket
- Document ID (as a copy-able component)
- Total days waiting (if you currently have a task associated with this case)

### Task information
*Why are we doing it this way? see [slack conversation](https://dsva.slack.com/archives/C6E41RE92/p1536344818000100) and [#6015](https://github.com/department-of-veterans-affairs/caseflow/issues/6015#issuecomment-405953742)*

Colocated, attorneys, judges (for legacy and AMA cases):
- "Task"
- "From"
- "Task instructions"

Unassigned:
- "Assigned to"

```
Task information (pre-October, pre-AMA)

Colocated:
- "Task"
- "From"
- "Task instructions"

Attorneys:
- "Task information"
- "Assigned to"
- "Assigned by"
- "Assigned on"

Judges (when they are reviewing an attorney's work):
- "Prepared by"
- "Document ID"
  - we will be moving this to "About the case" section within Case Snapshot, as a copy-able component
```

### Actions
- To be added