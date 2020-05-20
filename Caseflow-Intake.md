## What is Caseflow Intake?
The **Caseflow Intake** feature facilitates data entry of AMA decision review requests, and converts them in to structured data that can be used to process and report on those decision reviews.

It also contains the many of the triggered data flows between different VA systems upon the completion of AMA reviews. For example, Caseflow Intake automatically creates a supplemental claim as a response to any duty to assist (DTA) error decisions.

## Why Caseflow Intake?
### 1. To collect comprehensive data for AMA decision reviews.

VACOLS is the system of record for the legacy appeals process. Architecturally, the VACOLS database exists on an island. It does not integrate to the VBA corporate database, and any data points shared between the two databases are synchronized manually, often incorrectly (see #2).

The parallel, issue-oriented nature of AMA decision reviews is far more complex than the serial legacy appeals process. There are also a number of complex metrics that are congressionally mandated to be reported on.

Any software tooling used to improve the processes of AMA or automate collection of many of these metrics is going to require a much more complex and integrated data model than VACOLS provides. Namely, one that can track individual issues as they are contested, decided, and potentially re-contested through different types of decision reviews. 

The data structure for Caseflow Intake does just this. It distinguishes between issues as they are requested by the veteran (request issues), and issues as they are decided by attorneys or case workers (decision issues). It accounts for a myriad of different possibilities, such as when one decision satisfies many request issues, or vice versa, when one request issue is decided by many decision issues. It creates data that can trace a claim through its initial decision, through any requests to contest that decision or subsequent decisions, all the way to the final decision(s).

Structuring the data in this way helps present data to veterans online in the same way they already view decision reviews, as an extension to their original claim. This was not possible with VACOLS.

### 2. To use automation to prevent as many errors as possible, and ensure trustworthy data throughout the entire AMA process.

Uncaught errors can cause major issues with how veterans' appeals are processed. They can cause veterans to not be notified of mistakes made on their form for weeks, months or years. They can cause decision reviews to wait in the wrong queue unnecessarily, or worse, never be processed at all.

Additionally, when building early Caseflow features, it quickly became apparent that our options for improving the appeals workflow were extremely limited without trustworthy data. Improving the correctness of data will open up options for process improvements in the future that were previously unviable.

We found that the best place to catch errors was at the very beginning of the process, the point at which claims assistants intake veteran form data. We use canonical VBA corporate data when possible to ensure consistency of data between the AMA and the rest of the VBA processes. We also perform a number of other automated form specific validations during this process.

### 3. To provide a logic core to enable veterans to submit decision review requests online and receive real time feedback.

Decision review requests can be difficult for veterans to fill out, and it's easy to make mistakes. It can be especially frustrating to only be notified of those mistakes after an entire round trip of paper mail and manual processing.

An online form could provide digital assistance for veterans attempting to submit a decision review. For example, it could show all reviewable VA decisions, so veterans would simply select from a list, instead of having to write each disagreement down, which opens the door for misinterpretations. It could also immediately tell the veteran if the decision is ineligible for review in the selected lane, and why. Additionally, if the data appears to be incorrect, it could empower the veteran to notify the VA in a much more informed way, noting exactly how the VA's data differs from what they expected. 

The current core of logic used to process intake of paper forms could be easily adapted into an API, used to power such an online form.

### 4. To have a single application manage and distribute AMA tasks 
AMA decision reviews can be requested of almost every business line at the VA. Also, an appeal to the Board can contain issues contesting decisions from multiple different business lines. Coordinating the tasks and data of these issues that span different organizational boundaries of the VA can be challenging, and requires a central software system.

## Accessing Caseflow Intake
- Please contact your supervisor for instructions on access.

## Starting an Intake
When processing an form using Caseflow Intake, it is expected that the user has access to both the form they are going to intake, the receipt date of that form, and either the VBA file number or the SSN for that veteran. For Compensation and Pension lines of business, the **Mail Portal** is used to queue and display incoming mail. Business lines with smaller volumes sometimes have more manual processes for managing incoming mail.

*NOTE:* The Mail Portal is also responsible for uploading the document to the veteran's VBMS eFolder. For this reason, intake does not handle uploading the document to the eFolder or any other document store.

In order to start an intake, the user can visit https://appeals.cf.ds.va.gov/intake where they can select the form they will be intaking. Then, they will type in the user's SSN or VBA file number to begin the intake.

Before the intake is started, Caseflow Intake performs a handful of automated checks:
1) It validates that there is a veteran that matches the SSN or file number entered
2) It validates that the user performing the intake has the appropriate access level for the veteran, based on the veteran's sensitivity.
3) It validates that no other user is currently performing an intake for the same type of form. In these cases, there is high risk of duplicate work being performed.

*NOTE:* If an intake stays open for longer than 24 hours, it is considered to be expired, and other users will be allowed to perform an intake for that veteran again.

If the search succeeds, Caseflow will record the user who started it, and when the intake was started. This data can be used to form a paper trail of actions performed related to a veteran's decision review forms, or collect data on how long it takes employees to process a form intake. It will also prevent that user from concurrently intaking any other form - they must either successfully complete this intake, or cancel it (see: "Canceling an intake").

## Performing an Intake
Once started, an intake is split into two steps requiring input, as well as a confirmation if the intake is completed successfully. The input required for these steps will vary based on the type of form being processed.

### RAMP Reviews
RAMP (Rapid Appeals Modernization Program), is a program that allowed veterans to participate in a simplified version of the AMA process more than a year before the AMA launched by converting eligible legacy appeals into supplemental claims or higher level reviews. Intake was originally built to orchestrate the actions required for processing a RAMP forms. The two types of RAMP forms are:

1) **RAMP Election** - This is the form used to opt-in _all_ eligible legacy appeals, and create either a supplemental claim or higher level review to process them. Additionally, it creates the appropriate EP in VBMS to process the supplemental claim or higher level review.
 
2) **RAMP Selection** - This is the name for the form used to contest decisions made as part of RAMP Election. "RAMP Selection" is the official for the form chosen by AMO, but because it's easily confused with "RAMP Election", we use the term "RAMP Refiling" in the codebase.  loads up any issues on past RAMP decisions that are selectable for review. Unlike RAMP Elections, RAMP Selections allow veterans to select the board appeal lane.
    Appeals requested via RAMP Selection forms are processed and stored identically to AMA appeals, for this reason, users perform two intakes for these forms. First, they must intake the RAMP Selection form, then they intake an AMA board appeal to construct the more complex issue data required to process AMA appeals.

*NOTE:* RAMP is intended to be a temporary pilot, and will sunset soon. For that reason we have chosen to deprioritize all but the most urgent development tasks associated with RAMP issues.

### AMA Decision Reviews
The three forms used to intake AMA decision reviews correspond to the three decision review lanes as described in the AMA: supplemental claims, higher level reviews, and board appeals. The flow for processing an intake in any of these three lanes is similar, because the most complex part, adding issues, is almost identical regardless of the lane.

On the review screen, the user will be asked to record the receipt date of the form, the claimant information, as well as any other selections made on the form (these vary per form). 

There are some automated checks to prevent typos from creating bad data. First, the receipt date must not be before the start date of AMA as this is impossible, and probably means there may be a typo in the date (i.e. "01/09/201"). Second, the receipt date cannot be in the future.

Additionally, the claimant must be selected from the list of potential claimants in the VBA corporate database. This is to ensure consistency of data between Caseflow and the VBA Corporate database. If the claimant recorded on the decision review is not recorded in the VBA corporate database, the user must add the claimant using VBMS or SHARE, or ask for assistance in adding it if they do not have access to either of these systems.

If all the data is validated on the review screen, then the user may advance to the **Add Issues** screen. On this screen, the user will input issues recorded on the veteran's decision review, attempting to match them to the decision they are contesting, or a potential duplicate issue in the legacy system. This is the crux of the Caseflow issue data model, and for that reason, it will be addressed in depth in the [AMA Issues](https://github.com/department-of-veterans-affairs/caseflow/wiki/Editing-AMA-Issues) section of the documentation.

## Completing an Intake
When an intake is completed, all data for that intake is saved in the Caseflow database and the user will be shown a confirmation screen which displays the outcome of the intake. The user may then take any follow up actions based on that result, such as mailing any required correspondence to the veteran. Caseflow will also begin to attempt to process any resulting actions in other VA systems.

- Creating one or more end products (EPs) in VBMS
- Creating contentions on each of those EPs
- Connecting those contentions to the rating issues they contest
- Closing one or more legacy appeal issues, and one or more legacy appeals.

These operations are complex and must be performed in a very specific order. They can also fail for a variety of system reasons. In order to maintain the integrity of these operations in spite of failures, retrying just the parts that failed and maintaining robust data about when they failed and for what reason, we process completed intakes as part of an asynchronous job. The full list of asynchronous jobs that have not successfully processed can be found at https://appeals.cf.ds.va.gov/jobs. An engineer should be monitoring and resolving these jobs daily. Additionally, any decision reviews that have not yet processed are visible on the the Caseflow search page.

## Canceling an intake
If the user deems the intake as not able to be completed for any reason, they can cancel the intake by selecting the "Cancel Intake" button at the bottom of the screen. Caseflow records the reason for canceling the intake, and this data can be used to better understand how Caseflow can be improved.

## Editing Issues
Even with the myriad of automated checks, it is still possible for users to make mistakes when adding issues for a decision review. Additionally, issues may need to be closed for a variety of reasons (i.e the veteran requested a withdrawal) In these situations, downstream attorneys, VSRs, DROs, or other VA employees can make adjustments to the issues by using the **Edit Issues** flow.

If the decision review is processed in VBMS. You can access the Edit Issues screen by clicking on the "Edit in Caseflow" button on the Claim Details page of VBMS. If the decision review is an processed in Caseflow, there are links on the decision review page that take you to the Edit Issues page.

On the Edit issues page, the user may add and remove issues additional issues just as they did in the original intake. There are some additional actions can only be performed on the edit page. Those actions are described below. When all changes have been made the user may save the changes. The saved changes are processed in a similar way to the initial intake. The details of the change set are saved in the Caseflow DB, along with who performed them. Then the appropriate external operations will be performed asynchronously as part of a separate job.

### Editing the Contention Title
_This feature is in development._
By default, the contention title for each issue on a decision review that's processed in VBMS is the text of the rating issue being contested. This is often not desirable, as the contention text is used to order exams, and automatically create correspondence. If a caseworker wishes to change the text to suite their needs they may do so by clicking the "Edit Contention Title" button below any issue.

### Withdrawing Issues
_This feature is in development._
Issues should be removed if they are found to be erroneous. However, a veteran can also request that their issues be withdrawn. In this case, we want to record that the issues were withdrawn by the veteran, along with the receipt date of the withdrawal request. A user may withdraw issues in the edit issue screen. If all issues on a decision review are withdrawn, then the entire decision review will be considered withdrawn.

## Queue for non-VBMS Supplemental Claims and Higher Level Reviews
Not all business lines use VBMS. For those that don't, they also need a way of processing decision reviews. All decision review tasks for non-VBMS business lines appear in priority order on the business line's queue. Each business line's queue has a separate url, for example https://appeals.cf.ds.va.gov/decision_reviews/insurance. The volume of decision review related work for these business lines was determined to be low enough to where this unified view of all work is expected to be manageable. There has been a "Caseflow Administer" appointed for each non-VBMS business line to manage incoming tasks, and if necessary enter them into the task management system specific to that business line.

*NOTE: This is the list of business lines that do and don't use VBMS:*  
Use VBMS: Compensation, Pension  
Don't use VBMS: NCA (National Cemetery Administration), Fiduciary, VHA (Veterans Health Administration), Loan Guaranty, Education, Insurance  

A user can click on any item in the queue and be taken to a screen where that item can be completed:

### Recording a Decision
For supplemental claims and higher level reviews, the decision for each issue must be recorded in Caseflow, along with the decision date. When the decision is saved, the higher level review or supplemental claim is considered to be complete.

### Confirming the Completion of a Record Request
When the Board receives an appeal related to the business line, it automatically generates a request for that business line to provide any relevant documents to the case, since those documents are likely to not be in the VBMS eFolder. Once the business line has provided those documents, they can confirm the completion in Caseflow.

### Confirming an Board Grant Effectuation
When the Board issues a grant related to the business line, the business line must be notified of this grant and make any changes for the decision to take effect. When those changes have been made, the business line can confirm that those changes have been made using Caseflow.

## Processing Decisions
There are a variety of actions that need to happen when a decision is made. Caseflow Intake is not just responsible for the creation of the initial data, but performs many cleanup tasks related to a decision review.

### Synchronizing Decision Reviews with VBMS
End products created by Caseflow are continuously polled for changes. When an EP becomes canceled, it indicates that Caseflow should automatically close the issues associated to that EP.

When an EP becomes cleared, it indicates that a decision has been made on the issues associated to that EP. Synchronizing the decisions made on a decision review EP is a complex operation managed by a job triggered by the clearing of the decision. Caseflow first finds the rating connected to the EP that was cleared. If it can't be found, the job will fail and retry again in hopes the rating will appear several hours later. Once the rating is found, Caseflow then requests the dispositions for each contention on the EP from VBMS.

Decision issues are created in the Caseflow DB for each request issue on the EP by combining data from the connected rating issue and the contention disposition. Each issue associated to the cleared EP should have a disposition recorded for it's VBMS contention. However, not each issue necessarily has a rating issue associated to it. These decision issues will be contestable in future decision reviews. 

*NOTE:* Rating data for the decision made on a cleared EP appears to take at least 24 hours to begin returning from the BGS service. So it will take at least that long for the decision synchronization, and any follow up effects such as the automatic creation of supplemental claims take effect.

### Automatic Creation of Supplemental Claims
When a decision is made either in VBMS or Caseflow, if the dispositions of any issues are Duty to Assist errors (DTA errors), then Caseflow automatically generates the follow up supplemental claim that will be used to resolve these DTA errors. Once created, the supplemental claim will be processed in the same way as if it was created via an intake.

### Board Grant Effectuations
The Board only makes decisions, it does not actually execute them. So when a decision for an appeal is outcoded, the appropriate business line must be notified of any granted issues, so the business line can take the appropriate actions for that grant to take effect. This is called an **effectuation**. If the business line uses VBMS, the effectuation is managed via an EP, which is automatically generated by Caseflow. If the EP resulted in a rating change, the resulting rating issues are connected to back to the granted decision issues that prompted them. If the business line does not use VBMS, the effectuation is managed using a Caseflow task (see: [Confirming an Board Grant Effectuation](https://github.com/department-of-veterans-affairs/caseflow/wiki/Caseflow-Intake#confirming-an-board-grant-effectuation))

### Intake Permissions
- [[Intake Permissions]]

### Eligibility rules
- [[Request issue eligibility requirements]]
- [[Legacy issue opt-in eligibility requirements]]

### Intake Integrations
- [[Intake Integrations]]