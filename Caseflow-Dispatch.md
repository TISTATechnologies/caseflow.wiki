
:exclamation: Not to be confused with: :exclamation:  
 - the [[AMA Dispatch]] code
 - [React Action Dispatching](https://react-redux.js.org/using-react-redux/connect-mapdispatch)
 - the [[BVA Dispatch]] Organization

## Overview

Caseflow Dispatch is the code that handles taking completed cases from VACOLS and creating End Products in VBMS. It sits at the same application level as Caseflow Hearings or Caseflow Queue. 

## Technical Implementation

### Creation
A nightly job [TODO fetch list] checks VACOLS for cases in a particular set of statuses:

**Full Grants**: VBMS cases in HIS status (BVA action completed) with allowed issue(s) and no remanded issue(s) since [TODO the param date]

Partial Grants: VBMS cases in Remand statue, sitting in location 97.

And creates a new EstablishClaim, if one doesn't already exist.

### Process

EstablishClaims are a type of Dispatch::Task, which controls the flow via a state engine (AASM). 

#### State Machine
```
:unprepared -> :unassigned -> :assigned -> :started -> :reviewed -> :completed
```

with `:reviewed` being optional depending on the dispatch process.

EstablishClaims are `:assigned` when a user clicked "Establish Claim" in Caseflow Dispatch

They are `:completed` after the EndProduct has been established in VBMS.

For the full state machine, reference the code.