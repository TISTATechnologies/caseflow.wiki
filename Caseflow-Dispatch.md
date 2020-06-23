:exclamation: Not to be confused with: :exclamation:  
 - the [[AMA Dispatch]] code
 - [React Action Dispatching](https://react-redux.js.org/using-react-redux/connect-mapdispatch)
 - the [[BVA Dispatch]] Organization

## Overview

### System Architecture

Caseflow Dispatch is the code that handles taking completed cases from VACOLS and creating End Products in VBMS. It sits at the same application level as Caseflow Hearings or Caseflow Queue. 

### Process

A nightly job checks for cases ready for Full or Partial Grants, and creates the EstablishClaim object for it in Caseflow. Establish Claims collect, awaiting processing. 

Processing is initiated in the Caseflow Dispatch application when a user with either the `Establish Claim` or `Manage Claim Establishment` role selects the "Establish Claim" button at `/dispatch/establish-claim`. 
[todo, screenshot stage1]

Next at Review Decision the user is prompted to review a document (open question: which doc?) and select any applicable Special Issues for the case. Some special issues create special routing steps later in the process, while others are informational.
[todo, screenshot stage2]

In the default routing path, the user then reviews their selection before creating the end product. 
[todo, screenshot stage3]

Some Special Issues may trigger alernative routes
[todo, screenshots alt_routes]

### Special Issues Alternate Routing

TODO which SI trigger a new route, which new route, etc

## Technical Implementation

TODO draw the obj model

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

### End Product

The final output of Caseflow Dispatch is the End Product being created in VBMS

TODO: caseflow models around End Product