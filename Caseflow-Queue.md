## Table

We have a few iterations of the basic Queue table, where a user views a list of cases assigned to them.

- Base table includes:
   - Veteran identifiers:
      - Veteran name
      - Veteran ID ( == VBMS ID, Claim number, SSN)
   - Urgency indicators:
      - Appeal type (e.g. AOD)
      - Docket number
   - Legislative / procedural indicators:
      - AMA vs. legacy docket
   - Slight timeliness nudges:
      - Days in queue / days waiting = days since the case was assigned or reassigned to a judge
  - Calculation: https://github.com/department-of-veterans-affairs/caseflow/blob/e31116bfb7d19954418ddf12f027f6a712e9bf80/app/models/legacy_tasks/judge_legacy_task.rb#L5

   - Assigning cases to another user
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