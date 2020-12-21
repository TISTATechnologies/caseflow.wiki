# Table 

Most Caseflow users' default view is to see cases assigned to them in a table. We have a few iterations of this table based on user type. 
- [Attorneys](#attorneys)
- [Judges](#judges)
- [Co-located](#co-located)

All users should have the following:
- Veteran identifiers:
  - Veteran name
  - Veteran ID ( == VBMS ID, Claim number, SSN)
- Urgency indicators:
  - Appeal type (e.g. AOD)
  - Docket number
- Legislative / procedural indicators:
  - AMA vs. legacy docket - appended to docket number
Timeliness nudges:
  - Days waiting = days since the case was assigned or reassigned to a judge
     - Calculation: https://github.com/department-of-veterans-affairs/caseflow/blob/e31116bfb7d19954418ddf12f027f6a712e9bf80/app/models/legacy_tasks/judge_legacy_task.rb#L5

## Attorneys
Attorneys currently have the following columns:
- Case details: Veteran name | Veteran ID
- Type: AOD, CAVC, Original, Post-Remand, etc.
- Docket number: 
- Days waiting:
- Veteran documents: Link to Reader

## Judges

### Review Cases (X)
This view allows judges to see cases assigned to them to review and sign.
- Case details: Veteran name | Veteran ID
- Document ID: Document ID and attorney who assigned the case to the judge
- Type: AOD, CAVC, Original, Post-Remand, etc.
- Docket number: 
- Days waiting:
- Veteran documents: Link to Reader

## Co-located

### New cases tab
- Case details: Veteran name | Veteran ID
- Task Type: Admin action type
- Type: AOD, CAVC, Original, Post-Remand, etc.
- Docket number: 
- Days waiting:
- Veteran documents: Link to Reader

## Current state: (can probably delete this)

Field | Attorney | Judge cases to sign | Judge cases to assign/attorney queues | Co-located|
---|---|---|---|---|
Veteran name (ID)| x | x | x | x |
Appeal type (e.g. AOD) | x | x | x | x |
Docket number | x | x | x | x |
Task type | | x | | x |
Number of issues | x | x | x | |
Number of documents | x | | x | |
Document ID | | x | | |
Evaluation of waiting / assigned (x days ago, date assigned) | | x |  | x | 
Due date | x | | | |
Assigned from an attorney | | x | | |

## Tasks

These cases are paginated on the back end. This means the initial request to load a user's queue will only pull and show the first 15 tasks in their assigned tab based on the standard case sort order (high priority first, then oldest). Any subsequent navigation to other tabs, filtering, or sorting of tasks will make requests to the back end for these appeals to keep the initial load time of queues down.