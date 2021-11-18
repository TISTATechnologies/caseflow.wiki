Caseflow has an `explain` page for administrative users, specifically those in the `CaseflowSupport` and `BoardProductOwners` organizations and Caseflow engineers. The page reveals the underlying data for an appeal and presents it using various visualizations, towards the goal of _data democracy_ (making data available to more users regardless of technical know-how) and _data self-service_ (empowering users to investigate problems themselves). The visualizations facilitate quick understanding of an appeal and reveal associated data that users may not be aware of.

There is no link from any Caseflow page to the Explain page. The Explain page for any appeal is accessed by replacing `queue` in the Case Details URL with `explain`, so the URL syntax is `https://appeals.cf.ds.va.gov/explain/appeals/<uuid>`. The page was implemented for AMA appeals; legacy appeals should also work but the presented data may be limited.

If you don't have the `uuid` (for AMA appeals) or `vacols_id` (for legacy appeals), use this URL syntax instead:
- for AMA appeals: `https://appeals.cf.ds.va.gov/explain/appeals/ama-<id>`
- for legacy appeals: `https://appeals.cf.ds.va.gov/explain/appeals/legacy-<id>`

The Explain page contains the following:
* links the appeal's Case Details page and related appeals
* Tree renderers: presents a tree view of the tasks, intake entities, and hearing entities. For more info about the task tree, see https://github.com/department-of-veterans-affairs/dsva-vacols/issues/166.
* Timeline Chart: presents a timeline of activity for the appeal
* Network Graph: presents an ERD (entity-relationship diagram) to reveal associated data. For more info about Caseflow's database schema, check out the ERDs at https://github.com/department-of-veterans-affairs/caseflow/wiki/Caseflow-Database-Schema-Documentation.
* Narrative Table: presents the activity associated with an appeal when investigating a problem, such as task assignments/cancellations, hearing type changes, and request issues modifications
* `sanitized json export`: for engineers -- see https://github.com/department-of-veterans-affairs/caseflow/wiki/Exporting-and-Importing-Appeals#exporting

## Screenshots

| Section | Screenshot |
| ------- | ---------- |
| Task Tree | ![image](https://user-images.githubusercontent.com/55255674/129585189-0477bbdc-51a7-4dc5-a28c-aa7cb577f9d3.png) |
| Intake Tree | ![image](https://user-images.githubusercontent.com/55255674/129585251-354b9f9c-e753-4ff0-b818-a3d3a06158a9.png) |
| Hearing Tree | ![image](https://user-images.githubusercontent.com/55255674/129585277-6081b0bb-6093-4b2a-93e0-9289589259a4.png) |
| Timeline Chart | ![image](https://user-images.githubusercontent.com/55255674/129584463-bb173bc3-d5f4-4a50-8117-bee5e7e1c202.png) |
| Network Graph | ![image](https://user-images.githubusercontent.com/55255674/129584657-470b830b-4c99-4959-8d88-e0cecbfeb500.png) |
| Narrative Table | ![image](https://user-images.githubusercontent.com/55255674/129584916-9404d025-42f5-4973-83c3-189848ab98cc.png) |

