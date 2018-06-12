To do:
- Tables
  - Attorneys
  - Judges
  - Co-located
  - AMA
- Case details - sources for data
- Backwards compatibility with VACOLS

# Table

Most Caseflow users' default view is to see cases assigned to them in a table. We have a few iterations of this table based on user type. 

### Base table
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

### Attorneys
Attorneys currently have the following columns:
- Case details: Veteran name | Veteran ID
- Type: AOD, CAVC, Original, Post-Remand, etc.
- Docket number:
- Days waiting:
- Claims folder docs: Link to Reader

### Task 
- Custom columns for unique users, like attorneys and judges, could be added to this base table. 
   - e.g. issues, document count, links to Reader
   - e.g. task type for co-located

**Current state:**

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

# Case details - sources for data
- [Constants](https://github.com/department-of-veterans-affairs/caseflow/tree/master/client/constants) (or data that is dependent on the Veteran's life/circumstance) includes:
  - Remand reasons
  - Co-located admin actions
  - Diagnostic code descriptions (for issues)
  - Dispositions (for issues)
  - Judge case evaluation options