## What is Caseflow Intake?
The **Caseflow Intake** feature facilitates data entry of AMA decision review requests, and converts them in to structured data that can be used to process and report on those decision reviews.  It also contains triggered data flows between different VA systems upon the completion of AMA reviews.

## Before getting started
[[Why Caseflow Intake?]] - read more about the background and purpose of Intake

[[Intake Permissions]] - information about access and permissions

## [[Starting an Intake]]
Users can start new intakes at https://appeals.cf.ds.va.gov/intake

There are three types of AMA decision reviews:
* Appeals
* Higher level reviews
* Supplemental claims

Higher level reviews and supplemental claims can be referred to as Claim Reviews.

Read more about [[starting an intake]] including:
* AMA review types and intake forms
* Veteran search

## Performing an Intake
Once an Intake is started, there are two pages to complete, the review page and adding issues.

### [[Review Request]]
The user adds data about the decision review on the review request page at https://appeals.cf.ds.va.gov/intake/review_request

This step includes entering data from the AMA form, including:
* Receipt date
* Claimant
* Whether the veteran is opting to move their legacy issues to the AMA process
* Docket type (Appeals only)
* Benefit type / business line (Claim reviews only)
* Additional options
  * Selecting same station review (Higher-level review only)
  * Requesting an informal conference (Higher-level review only)

Read more about [[the review request step|review-request]]. 

### [[Adding request issues]]
Once the basic form data is entered, the user adds information about the issues that the veteran is contesting on the add issues page at https://appeals.cf.ds.va.gov/intake/add_issues

## [[Completing an intake]]
Once a user submits an intake, they'll be taken to the confirmation page at:
https://appeals.cf.ds.va.gov/intake/completed

The confirmation includes reminders about which issues are ineligible (in order for the intake user to notify the veteran), unidentified issues that need to be resolved, and other information about what happens when submitting the intake, such as:
* Creating end products
* Creating tasks
* Requesting same station review or an informal conference

Read more about [[what happens when an intake is submitted|completing-an-intake]].

## After an intake
After an intake is completed, it moves onto other processes where decisions are made on the issues.  During this process, the issues can still be edited.

[[Editing, removing or withdrawing a decision review|editing-a-decision-review]]

[[After a review is decided]]

## [[Rapid Appeals Modernization Program]]
Rapid Appeals Modernization Program (RAMP), is a program that allowed veterans to participate in a simplified version of the AMA process more than a year before the AMA launched by converting eligible legacy appeals into supplemental claims or higher level reviews. Intake was originally built to orchestrate the actions required for processing a RAMP forms. 

Read more about [[Rapid Appeals Modernization Program]].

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


### Eligibility rules
- [[Request issue eligibility requirements]]
- [[Legacy issue opt-in eligibility requirements]]

### Intake Integrations
- [[Intake Integrations]]