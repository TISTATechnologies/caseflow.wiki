# About Queue
Caseflow Queue is a workflow management tool that will allow BVA employees process legacy and AMA appeals at the Board. 

To do:
- Backwards compatibility with VACOLS

## [Data elements and definitions](https://github.com/department-of-veterans-affairs/caseflow/wiki/Queue-data-dictionary)

## Features
It contains the following high level features:
- [Table](https://github.com/department-of-veterans-affairs/caseflow/wiki/Table): Allowing users to view their work (cases assigned to them) in a table form
- [Case details](https://github.com/department-of-veterans-affairs/caseflow/wiki/Case-details): Allowing users to view data about the appeal and Veteran
- [Assigning]: Allowing users to assign cases to other users at the Board
- [Finalizing]: Allowing users to finalize issue dispositions, signaling that the case has a decision and is ready to leave BVA


# Case details - sources for data
- [Constants](https://github.com/department-of-veterans-affairs/caseflow/tree/master/client/constants) (or data that is dependent on the Veteran's life/circumstance) includes:
  - Remand reasons
  - Co-located admin actions
  - Diagnostic code descriptions (for issues)
  - Dispositions (for issues)
  - Judge case evaluation options