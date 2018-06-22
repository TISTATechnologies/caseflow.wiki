## About Queue
Caseflow Queue is a workflow management tool that will allow BVA employees process legacy and AMA appeals at the Board. 

To do:
- Backwards compatibility with VACOLS

It contains the following high level features:
- [Table](#table): Allowing users to view their work (cases assigned to them) in a table form
- [Case details](#case-details]: Allowing users to view data about the appeal and Veteran
- [Assigning](#assigning): Allowing users to assign cases to other users at the Board
- [Finalizing](#finalizing): Allowing users to finalize issue dispositions, signaling that the case has a decision and is ready to leave BVA

# Case details - sources for data
- [Constants](https://github.com/department-of-veterans-affairs/caseflow/tree/master/client/constants) (or data that is dependent on the Veteran's life/circumstance) includes:
  - Remand reasons
  - Co-located admin actions
  - Diagnostic code descriptions (for issues)
  - Dispositions (for issues)
  - Judge case evaluation options