:exclamation: `Issue` is an overloaded keyword :exclamation: Not to be confused with: :exclamation:  
 - Decision Issues  - decisions on contentions for a case
 - Request Issues - the contentions on consideration for a case
 - GitHub Issues - [our ticketing system](https://github.com/department-of-veterans-affairs/caseflow/issues)

**AKA** Special Contentions
 
## History

Special Issues were implemented initially for use in [[Caseflow Dispatch]], specifically to handle special routing rules for legacy cases with specific implementations. Some cases would have to go to specific regional offices, specific departments, etc. When selected these Special Issues affect how Caseflow Dispatch flows and what instructions must be followed to dispatch the case.

Other Special Issues do not affect dispatch routing, and are there only for reporting purposes.

In 2018 we decided to [test allowing Judges & Attorneys to select Special Issues](https://github.com/department-of-veterans-affairs/caseflow/issues/6854) in Caseflow Queue, and created a second, distinct impelementation of Special Issues as a SpecialIssuesList object to test this. The two implementations (special issues on `LegacyAppeal` and `SpecialIssueLists`) do not interact. This was originally enabled for both Legacy & AMA, but later special issues was disabled for AMA such that no special issues can be selected for AMA appeals. 

In 2020 we extended the available special issues with four more reporting-only special issues, and an explicit No Special Issues option. All cases going forward would need at least one Special Issue selected. At this point we enabled the Queue Special Issues for AMA with only the four new options.

## Current Usage
See https://github.com/department-of-veterans-affairs/dsva-vacols/issues/126#issuecomment-703949279

### Caseflow Queue

### Caseflow Dispatch

## Implementation(s)

### Legacy Appeals

### Special Issues List

### React