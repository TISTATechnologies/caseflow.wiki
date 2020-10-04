This page provides information about Caseflow's data model, data dictionary, and resources to help understand Caseflow's database contents ([definitions](https://dataedo.com/blog/data-model-data-dictionary-database-schema-erd) and [examples](https://www.usgs.gov/products/data-and-tools/data-management/data-dictionaries)).

Also check out [[Caseflow Database Schema Documentation]].

# Most relevant database tables (or Active Models)

## By product

### Caseflow Queue
* Task
* User, OrganizationsUser, Organization for permissions, task actions, JudgeTeam organizations
* Appeal
* [tables diagram](https://dbdiagram.io/d/5f790a8f3a78976d7b763c61)

### Caseflow Reader

* [tables diagram](https://dbdiagram.io/d/5ed6793d39d18f5553002077)

### Caseflow Dispatch
* LegacyAppeal
* Dispatch::Task
* User
* [tables diagram](https://dbdiagram.io/d/5f790ba03a78976d7b763c6d)

### E-Folder Express

* [tables diagram](https://dbdiagram.io/d/5ed6741c39d18f555300202a)

## By workflow

### Case Distribution workflow
* Distribution, CaseDistribution
* Task
* [tables diagram](https://dbdiagram.io/d/5f7928353a78976d7b763d6d)

### Judge and Attorney Checkout workflow
* RequestIssue, DecisionIssue, RequestDecisionIssue
* SpecialIssuesList
* JudgeCaseReview, AttorneyCaseReview
* [tables diagram](https://dbdiagram.io/d/5f790c8f3a78976d7b763c75)

## By page

### Case Details page


# Data Dictionary

(TBD)
