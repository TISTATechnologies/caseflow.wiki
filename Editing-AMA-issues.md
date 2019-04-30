## Overview
Before the Appeals Modernization Act (AMA) went into effect, the Caseflow-Queue team was tasked with researching, designing, and implementing a process for attorneys and judges to log decisions on AMA cases. We started this work in June 2018. We piloted the new AMA issues process with a small group of attorneys and judges in early February 2019. On February 19, 2019, all attorneys and judges who had RAMP or AMA cases assigned to them were using the functionality.

## Purpose
**Or, why we designed a new interface and process for issues on AMA cases.**

Before AMA went into effect, attorneys and judges (along with other pilot groups of BVA employees) worked legacy cases in Caseflow. Caseflow was/is also backwards compatible with the issues that are listed in VACOLS. Any modifications that were made to issues in VACOLS would result in modifications to the issues listed in Caseflow. While this gave attorneys and judges a great level of flexibility in adding, removing, or changing the wording of issues on appeal, the "VACOLS-way" doesn't allow BVA or Congress to track issues in a meaningful way. Under section ____ of the Appeals Modernization Act, Congress needs to track _________. 

## How we got started
With this section of the law top of mind, we started our work. A few of our main considerations were: 
- BVA Decisions that attorneys and judges log in Caseflow need to be connected to a previous VBA claim decision
- If attorneys want to add an issue to an appeal to better reflect what the Veteran is appealing (also known as "attorney magic), those issues also need to be connected to a previous VBA claim decision

The Caseflow Intake tool is the front door for all decision reviews. We worked closely with the Caseflow-Intake team to understand how Veterans requested a decision review, how their appeal was written on the NOD form, how the Intake staff would accurately select the issues on appeal, and what the case would look like when it finally landed with an attorney. It was important for us to understand the "journey of an issue" from person to person and system to system. 

## Goals
**Or, what Caseflow needed to support.**

1. Attorneys and judges need the ability to correct clerical errors. Or, when the Intake user makes a mistake when selecting the issues the Veteran is appealing in the Intake too. 
2. Attorneys and judges need the flexibility to modify the wording of issues or add new issues ("attorney magic") to an appeal to best reflect what the Veteran is appealing. 
3. On rarer occurrences, attorneys and judges need to add the same decision to multiple issues on appeal if they feel that the issues warrant one decision rather than separate decisions. 
4. Require all Caseflow users to link BVA decisions (including additional decision issues) to prior VA decisions so that we can track the journey of an issue from its inception. And, we need to adhere to section 5 reporting requirements.
5. If an Intake user doesn't understand what the Veteran is appealing, they can mark it as an "unknown issue" for an attorney or judge to review. Attorneys and judges needs the ability to select the correct issue on appeal when unknown issues are present. 

## Who was involved
- The Intake team designed and developed functionality for correcting the issues on appeal
- The Queue team designed and developed the UI that attorneys and judges see when viewing issues on the Case Details page and adding decision issues to a case. 

## User Stories
This is the epic ticket for this work (where we developed user stories and discussed thew work).
Once our user stories were final, we translated them into separate tickets for the engineering team: 
1. Viewing issues in Case Details
1. Adding decision issues to a case
1. Adding the same decision to more than one request issue
1. Editing decision issues
1. Correcting clerical errors from Intake

*Viewing Issues in Case Details: Attorneys (and all other BVA users)* 
- https://github.com/department-of-veterans-affairs/caseflow/issues/7957 - As an attorney, I want to see a veteran's request issues in Case Details as they are displayed in Caseflow intake so that I can understand what the veteran is appealing. - 
Two formats:
    - One field, a narrative description, like:
       - Service connection for Emphysema is granted with an evaluation of 100 percent effective June 1, 2013
       - Basic eligibility to Dependents' Educational Assistance is established from October 1, 2017
       - The claimant is not competent to handle disbursement of funds
       - Evaluation of right hip condition, which is currently 30 percent disabling, is increased to 40 percent effective February 15, 2018.
   - Two fields, for non-rated issues, `Issue category` and `Issue description`, like:
       - Dependency, Spouse seeking benefits
- As an attorney, I need to see the latest issues on appeal (including decision issues I've added) so that I can understand what's on appeal, how the issues have evolved (if applicable), and connections between request issues and new decision issues. 

*Adding Decision Issues*
- https://github.com/department-of-veterans-affairs/caseflow/issues/7958, https://github.com/department-of-veterans-affairs/caseflow/issues/7965 - **When attorneys are checking cases out to their judges**, they want to decide issues on appeal by adding decision issues. (This is where attorneys currently add decisions/dispositions for legacy cases, so we're repeating the pattern here.)
- https://github.com/department-of-veterans-affairs/caseflow/issues/7963 - As an attorney, I need to **add one or more decisions to each request issue** that the Veteran listed on their NOD, so that the decision I am drafting best reflects what the Veteran is appealing. We are defining a decision in this case to be an issue + disposition connected back to a request issue.
   - This includes staged ratings - As an attorney, I need the ability to indicate a staged rating in decision issues so that I can grant the veteran a particular rating for one time period and a different rating for another time period. Ex: 10% from Jan 2001-2005. 20% from 2005-2018. 
- As an attorney, I need the ability to select the Benefit Type when I am adding a decision issue. 
    - Acceptance criteria: 
       - When a user adds a decision, Caseflow pre-populates the same benefit type as the request issue. 

*"Merging" request issues one decision issue*
- As an attorney, I need the ability to add the same decision to another request issue to better reflect what the veteran is appealing. This is the scenario where two request issues align with one decision issue. 
    - Real life scenario from Rachel: I think the most common example would be psych. We get a two issue appeal - depression and PTSD, and we determine that the diagnosis is depression so we merge them.
  - Acceptance criteria: 
       - When a user adds a decision, they are only able to add the decision to request issues that don't already have a decision attached.
       - When a user adds a decision and all request issues already have decisions attached, we don't display the "issues" dropdown in the modal. 
- As an attorney, I need the ability to add more than one decision to two or more request issues. 
    - Example: The attorney adds the same decision (depression) to two request issues (depression and PTSD). They also need to add an additional decision to those issues (TDIU). 
    - Note: After the same decision has been added to multiple request issues, the attorney is unable to add decisions to individual request issues. They must add them to the group of request issues they've "merged". 

*Editing decision issues*
- https://github.com/department-of-veterans-affairs/caseflow/issues/7966 - As an attorney, I need the ability to **delete/remove a new decision issue** that I've added by mistake so that I can fix any accidental errors. 
  - Acceptance criteria: 
    - Removing the last decision from a group of two or more request issues "un-merges" the request issues. Issues are displayed as two separate issues on the attorney checkout page. 
- https://github.com/department-of-veterans-affairs/caseflow/issues/7966 - As an attorney, I need the ability to **edit a new decision issue** that I've created so that I can fix any accidental errors. 
- As an attorney, I need the ability to remove a decision from 2 or more contested issues after I've already added a decision (in case I make an error). 
- As an attorney, I need the ability to add the decision to additional contested issues after I've already added the decision (in case I make an error). 
    - Acceptance criteria: 
       - Display request "issues" in the drop down that don't have a decision added to them. 

*Connecting Decision Issues to Request Issues*
Note: Depending on how the designs evolve, attorneys may not need to manually connect issues, and we can do it for them. TBD. 
- As an attorney, I need to connect new decision issues to request issues so that I can ensure that the Board meet their AMA reporting requirements. 
  - Acceptance criteria: 
    - Users are only able to connect new issues to request issues. New decision issues are not presented in the list. 
- As an attorney, I need the ability to edit the connection between request issues and new decision issues I've added so that I can fix any human error or connections I made by mistake.

*Correcting Clerical Errors* 
- https://github.com/department-of-veterans-affairs/caseflow/issues/7920 - When attorneys are viewing issues in Case details and they recognize that issues listed are not what the Veteran listed on the NOD, they need to fix those mistakes from the Case details page. They need the ability to fix clerical mistakes made by Intake so that I can accurately reflect what the veteran is appealing. (uses the flow already developed by the Intake team)
- As an attorney, I need the ability to select the correct request issues if Intake could not determine which issues to select. 

Resources

To learn more about definitions, different user flows, scenarios we outlined when we first started this work in June, see this [Mural](https://app.mural.co/t/workqueue2001/m/workqueue2001/1530197104426/ad25f0911c9e16551dbef41615fbd70c96c91f27)

To view the progression of our research, usability testing synthesis, and design, see this [Mural room](https://app.mural.co/t/workqueue2001/r/1538145329940).