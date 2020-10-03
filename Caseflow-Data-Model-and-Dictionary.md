This page provides information about Caseflow's data model, data dictionary, and resources to help understand Caseflow's database contents ([definitions](https://dataedo.com/blog/data-model-data-dictionary-database-schema-erd) and [examples](https://www.usgs.gov/products/data-and-tools/data-management/data-dictionaries)).

Also check out [[Caseflow Database Schema Documentation]].

## Most relevant database tables (or models) for each Caseflow product, workflow, or page

### Caseflow Queue
* Task
* User, OrganizationsUser, Organization for permissions, task actions, JudgeTeam organizations
* Appeal

### Caseflow Reader

### Caseflow Dispatch
* LegacyAppeal
* Dispatch::Task
* User

### Judge and Attorney Checkout workflow
* RequestIssue, DecisionIssue
* SpecialIssuesList
* JudgeCaseReview, AttorneyCaseReview

### Case details page

