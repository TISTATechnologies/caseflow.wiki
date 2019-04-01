## Knowledge Base

The **Caseflow Intake** application facilitates the data entry of forms, and management of the issues contained in those forms, specific to Appeals Modernization Act and Rapid Appeals Modernization Project at the VA.


## What is Caseflow Intake?
The **Caseflow Intake** feature facilitates data entry of AMA decision review requests, and converts them in to structured data that can be used to process and report on those decision reviews.

It also contains the many of the triggered data flows between different VA systems upon the completion of AMA reviews. For example, Caseflow Intake automatically creates a supplemental claim as a response to any duty to assist (DTA) error decisions.

## Why Caseflow Intake?
### 1. To collect comprehensive data for AMA decision reviews.

VACOLS is the system of record for the legacy appeals process. Architecturally, the VACOLS database exists on an island. There is no digital connection to the VBA corporate database, and any data points shared between the two databases are synchronized manually, often incorrectly (see #2).

The parallel, issue-oriented nature of AMA decision reviews is far more complex than the serial legacy appeals process. There are also a number of complex metrics that are congressionally mandated to be reported on.

Any software tooling used to improve the processes of AMA or automate collection of many of these metrics is going to require a much more complex and integrated data model than VACOLS provides. Namely, one that can tracks individual issues as they are contested, decided, and potentially re-contested through different types of decision reviews. 

The data structure for Caseflow Intake does just this. It distinguishes between issues as they are requested by the veteran (request issues), and issues as they are decided by attorneys or case workers (decision issues). It accounts for a myriad of different possibilities, such as when one decision satisfies many request issues, or vis versa, when one request issue is decided by many decision issues. It creates data that can trace the initial claim for a disability, through the initial decision, through any requests to contest that decision or subsequent decisions, all the way to the final decision(s).

Structuring the data in this way helps present data to veterans online in the same way they already view decision reviews, as an extension to their original claim. This was not possible with VACOLS.

### 2. To use automation to prevent as many errors as possible, and ensure trustworthy data throughout the entire AMA process.

Uncaught errors can cause major issues with how veterans' appeals are processed. They can cause veterans to not be notified of mistakes made on their form for weeks, months or years. They can cause decision reviews to wait in the wrong queue unnecessarily, or worse, never be processed at all.

Additionally, when building early Caseflow features, it quickly became apparent that our options for improving the appeals workflow were extremely limited without trustworthy data. Improving the correctness of data will open up options for process improvements that were previously unviable.

We found that the best place to catch errors was at the very beginning of the process, the point at which claims assistants intake Veteran decision review request forms. We use canonical VBA corporate data when possible to ensure consistency of data between the AMA and the rest of the VBA processes.

### 3. To provide a logic core to enable Veterans to submit decision review requests online and receive real time feedback.

Decision review requests can be difficult for Veterans to fill out, and it's easy to make mistakes. It can be especially frustrating to only be notified of those mistakes after an entire round trip of paper mail and manual processing.

An online form could provide digital assistance for Veterans attempting to submit a decision review. For example, it could show all reviewable VA decisions, so Veterans would simply select from a list, instead of having to write each disagreement down, which opens the door for misinterpretations. It could also immediately tell the veteran if the decision is eligible to be reviewed in the selected lane, and why. Additionally, if the data appears to be incorrect, the veteran could notify the VA in a much more informed way, noting exactly how the VA's data differs from what they expected. 

### 4. To have a single application manage and distribute AMA tasks 
AMA decision reviews can be requested of almost every business line at the VA. Also, an appeal to the Board can contain issues contesting decisions from multiple different business lines. Coordinating the tasks and data of these issues that span different organizational boundaries of the VA can be challenging, and requires a central software system.

## Accessing
- Please contact your supervisor for instructions on access.

## How to Intake a Form

### RAMP forms
- RAMP Election Opt-In Form
- RAMP VA Form 21-4183 Statement In Support of Claim
_They are going away soon._

### AMA decision review forms
- VA Form 20-0996 Request for Higher Level Review
- VA Form 20-0995 Supplemental Claim Application
- VA Form 10182 Notice of Disagreement

## [AMA Issues](https://github.com/department-of-veterans-affairs/caseflow/wiki/AMA-Issues)
- Definitions of request issues, decision issues, etc. and why
  - Note: link Wisdom Wednesday presentation
- How to Add Issues
- Issue validations
- How to Edit Issues

