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
This is the [epic ticket](https://github.com/department-of-veterans-affairs/caseflow/issues/5961) for this work (where we developed user stories and discussed thew work).
Once our user stories were final, we translated them into separate tickets for the engineering team: 
1. [Viewing issues in Case Details](https://github.com/department-of-veterans-affairs/caseflow/issues/7957)
1. Adding decision issues to a case: [Part 1](https://github.com/department-of-veterans-affairs/caseflow/issues/7958) and [part 2](https://github.com/department-of-veterans-affairs/caseflow/issues/7963)
1. [Editing/remove decision issues](https://github.com/department-of-veterans-affairs/caseflow/issues/7966)
1. [Correcting clerical errors from Intake](https://github.com/department-of-veterans-affairs/caseflow/issues/7920)

Resources

To learn more about definitions, different user flows, scenarios we outlined when we first started this work in June, see this [Mural](https://app.mural.co/t/workqueue2001/m/workqueue2001/1530197104426/ad25f0911c9e16551dbef41615fbd70c96c91f27)

To view the progression of our research, usability testing synthesis, and design, see this [Mural room](https://app.mural.co/t/workqueue2001/r/1538145329940).