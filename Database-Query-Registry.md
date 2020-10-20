This page lists database queries used to address [data and metric requests](https://github.com/department-of-veterans-affairs/caseflow/wiki/Data-and-Metric-Request-Workflow). 

To facilitate search, cross-referencing, and reuse, items on this page should have:
- description 
- link to related GitHub tickets or PRs
- link to Gist containing SQL or query code
- link to dashboards

## BVA Annual Report Metrics
Metrics from [BVA's FY19 Annual Report](https://www.bva.va.gov/docs/Chairmans_Annual_Rpts/BVA2019AR.pdf)

* [Metabase collection 24](https://query.prod.appeals.va.gov/collection/24)
* 1.1 Dispatched AMA Appeals
  * calculation: BvaDispatchTask completion date grouped by month
  * [Metabase dashboard 13](https://query.prod.appeals.va.gov/dashboard/13)
  * [queries](https://gist.github.com/yoomlam/bf720a75fad832d934323a6e09654eb1)
* 1.2 Appeals worked Overtime vs. Regular
  * [Metabase dashboard 13](https://query.prod.appeals.va.gov/dashboard/13)
* 1.3 Scheduled hearings
  * [Metabase dashboard 13](https://query.prod.appeals.va.gov/dashboard/13)


## OIT Metrics
* Reader Adoption - [#12556](https://github.com/department-of-veterans-affairs/caseflow/issues/12556)
  * percentage of unique users who have used Reader during the calendar year
  * A user is considered to have "used Reader" if that user opened at least 5 different documents during the month.
  * count of unique users (and their role: VLJ vs attorney) using Reader per month
  * [Metabase dashboard 14](https://query.prod.appeals.va.gov/dashboard/14)
  * [queries](https://gist.github.com/yoomlam/485285c97e0a1039a8855a0c73431b59)
  * [Jupyter Dashboard](https://10.247.40.83/ReaderAdoption)


## Feature work

### AOD Motions
* [Metabase collection 27](https://query.prod.appeals.va.gov/collection/27)

### Case Distribution
* [Metabase collection 26](https://query.prod.appeals.va.gov/collection/26)
* [Metabase dashboard 15](https://query.prod.appeals.va.gov/dashboard/15)
* [Metabase dashboard 7](https://query.prod.appeals.va.gov/dashboard/7)
* [Querying for case distribution numbers #149](https://github.com/department-of-veterans-affairs/dsva-vacols/issues/149)
  * Distributed _priority_ cases: [queries](https://gist.github.com/yoomlam/551f418bd3af015c79823be6eb4ae28e)

### Hearings
* [Metabase collection 30](https://query.prod.appeals.va.gov/collection/30)
* [Metabase dashboard 5](https://query.prod.appeals.va.gov/dashboard/5)

### Motions to Vacate
* [Metabase collection 26](https://query.prod.appeals.va.gov/collection/26)
* [Metabase dashboard 7](https://query.prod.appeals.va.gov/dashboard/7)

### New Contentions Tracking
* [Metabase collection 29](https://query.prod.appeals.va.gov/collection/29)
* [Metabase dashboard 9](https://query.prod.appeals.va.gov/dashboard/9)

### Regional Offices
* [Metabase collection 31](https://query.prod.appeals.va.gov/collection/31)

### Time spent on ...

#### Time spent on AMA appeals
* [Days to dispatch AMA appeals](https://query.prod.appeals.va.gov/question/127)

#### Time spent on IHP tasks
* [Metabase collection 25](https://query.prod.appeals.va.gov/collection/25)

### Stuck Appeals

#### Tasks assigned to/by inactive users
* [Task types and counts](https://query.prod.appeals.va.gov/question/122)
* [Tasks and inactive users](https://query.prod.appeals.va.gov/question/123)

### Attorneys and VLJs using Caseflow
* [Metabase dashboard 15](https://query.prod.appeals.va.gov/dashboard/15)
* [JudgeTeam user count and appeal_views count of Caseflow usage](https://query.prod.appeals.va.gov/question/124)
* [Infrequent Caseflow non-users among JudgeTeam](https://query.prod.appeals.va.gov/question/125)
