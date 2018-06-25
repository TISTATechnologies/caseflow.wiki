# How will Caseflow Queue change with AMA?

This document answers this question for **[#905](https://github.com/department-of-veterans-affairs/appeals-design-research/issues/905) — Design & Research planning for AMA/future of Caseflow #905**

## Docket Number
We want to reflect all lanes of dockets when displaying docket number. 

### Users this will specifically affect
- This should appear for all users’ everywhere
- For example:
  - Judges' tables
    - cases to sign
    - cases to assign
    - attorney caseload
  - Judges' case details
    - Issues section

### Potential chanllenges
- Sorting (how we order cases) in tables will get complex
  - Are we sorting by pure dates (across all dockets) or docket dates within docket types?
- Filtering (ascending/descending) done by user
  - Engineering spike ticket for sorting - https://github.com/department-of-veterans-affairs/caseflow/issues/5951
    - Should add requirements asap so we can know what's feasible/desirable
- Table visual display
  - What will the new docket type + label look like?
    - Is it applicable across all products?
  - How much horizontal space will it take within the table
  - Should docket type and docket number be different columns (now that we've saved space by removing actions column)?
  - Impacts every product
- New norm
  - Will the new labels/cues be understood by the greater team? 
  - How will we describe and display what the new docket types are (in a quick way like tooltips)

--- 


