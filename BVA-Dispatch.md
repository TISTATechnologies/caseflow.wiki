## Overview

BVA Dispatch is an administrative team at the Board of Veteran's Appeals. They are responsible for mailing BVA decision letters to the Veteran, their representative, or congress member (if applicable). They also perform quality and accuracy checks on the data in Caseflow/VACOLS before the letter leaves the Board and is in the Veteran's hands. The team also includes one individual whose job is to handle returned mail (specifically, decision letters). 

The Board built an Interactive Decision Template (IDT) that populates Veteran data from VACOLS/Caseflow, text from the CFR, and other language "snippets" in MS Word. It's essentially a letter generation tool. All attorneys and judges use the IDT. BVA Dispatch employees also use the IDT to review and print the decision letter.

As a note, the term BVA Dispatch is often confused with the "Dispatch" tool. BVA Dispatch is the name of a team at the Board. The "Dispatch" tool is a tool that routes decisions after the case leaves the Board. BVA Dispatch doesn't work with the Dispatch tool. 

## Purpose

We started this work in June 2018 so that we could support the BVA Dispatch process in an AMA world. We also wanted to pilot Caseflow with the BVA Dispatch team. While we could've just integrated Caseflow and the IDT to support RAMP/AMA decisions, we wanted to more deeply understand their workflow and any inefficiencies and pain points they currently experience and how Caseflow could address this.

## How we got started

1. We created a [research brief](https://github.com/department-of-veterans-affairs/appeals-design-research/blob/master/Projects/Caseflow%20Queue/Research/BVA-Dispatch/Research%20Brief.md) to outline our goals. 
1. We talked to judges, attorneys, the reporting team (Maria Braswell), and the BVA Dispatch team to understand the journey of a case and decision letter from person to person. Below are our research scripts: 
  - [Attorney research script](https://github.com/department-of-veterans-affairs/appeals-design-research/blob/master/Projects/Caseflow%20Queue/Research/BVA-Dispatch/Interview%20Questions-Attorneys.md)
  - [Judge research script](https://github.com/department-of-veterans-affairs/appeals-design-research/blob/master/Projects/Caseflow%20Queue/Research/BVA-Dispatch/Interview%20Questions-Judge.md)
  - [BVA Dispatch research script](https://github.com/department-of-veterans-affairs/appeals-design-research/blob/master/Projects/Caseflow%20Queue/Research/BVA-Dispatch/Interview%20Questions-Dispatch.md)
  - [Reporting research script](https://github.com/department-of-veterans-affairs/appeals-design-research/blob/master/Projects/Caseflow%20Queue/Research/BVA-Dispatch/Interview%20Questions-Reporting.md)
1. We documented current state workflows for the BVA Dispatch team; specifically, for their legacy process (before the had the IDT), for their "new" process (using the IDT with VACOLS), and for handling returned mail. To see these workflows, go to the BVA Dispatch Room in Mural and/or search "BVA Dispatch Current State Workflows". 
1. We also created an Actor Map to document the structure of the team and the way they work. To see this, search "BVA Dispatch Team - Actor Map" in Mural. 
1. We synthesized our research. To see insights and observations, search "BVA Dispatch Research Synthesis" in Mural. 
1. We created some "How Might We" statements and brainstormed around how we could solve them. This helped us remain aspiration and define our ideal state vision.
1. After this brainstorming session, we created and ideal state flow and "extra ideal" state flow. Since we couldn't do everything for an initial release, we aligned around an MVP scope of work that we would pilot in October. To see these flows, search "Ideal State Flows - BVA Dispatch" in Mural. 
1. We created user stories for our MVP scope. See #5590 for user stories.
1. We created a prototype and conducted usability testing with the BVA Dispatch team. The sessions were guided by a [usability testing script](https://github.com/department-of-veterans-affairs/appeals-design-research/blob/master/Projects/Caseflow%20Queue/Research/BVA-Dispatch/Usability%20Testing/Testing%20Protocol.md). 
1. We rolled the functionality out to two BVA Dispatchers to pilot. We shared [this deck](https://github.com/department-of-veterans-affairs/appeals-design-research/blob/master/Projects/Caseflow%20Queue/Research/BVA-Dispatch/BVA%20Dispatch%20-%20Pilot%20Training.pdf) with them when we did training. 

## Goals

When we started this project, our goals were:
- Reduce processing time from judge signing decisions to outcoding the decision
- Facilitate upload of decisions to VBMS more quickly
- Support AMA legislation and the ability for Dispatchers to outcode AMA appeals
- Increase accuracy of addresses (veteran and attorney) to decrease the amount of returned mail
- Redesign the attorney-judge-BVA Dispatch-Dispatch process by front-loading tasks that attorneys are better equipped to handle and automating manual parts of the process.

## Who was involved

- Allyce (design), Alex Prokop, Mark Benjamin, and Anya Roltsch (engineering), Lauren Peterson (product)
- Rolandus Branch (former branch cheif), Corey Benjamin, Randall (Will) Davis (pilot user), and Elizabeth (Libby) James (pilot user)
- Paul Saindon (IDT integrations)

## User stories

See #5590 for user stories that were in scope.

## Current status

Caseflow and the IDT is still being used by our two pilot users, Will and Libby. Due to the lower volume of RAMP and AMA appeals, we haven't rolled the functionality out to more users. Corey, Will, and Libby will notify us when they need to onboard another BVA Dispatch user to support them.

Before we roll out to more BVA Dispatch users or allow them to use Caseflow and the IDT for legacy appeals, Caseflow should support (or have fields for) contested claimants (#8660) and congressional inquiry information (#8424). During out pilot phase before AMA went into effect, BVA Dispatchers used a workaround to learn about contested claimants and congressional inquiries. We need to add this information to Caseflow (and pull it into the IDT) so that BVA Dispatch can mail copies of decision letters to contested claimants or congress people. 

BVA Dispatch would like the ability to send cases back to judges if they need to revise the decision letter. This work is current in progress in #8693. We can also give them the ability to send the case to VLJ Support Staff (#7601) in the event that the case needs to be modified prior to mailing the decision.

BVA Dispatch pilot users also expressed interest in simplifying the prompts in the IDT. Currently, they must click through a series of prompts to review and print the letter. They feel that these prompts are repetitive and that we can remove them. More research is needed to understand what level of prompting would still be helpful and what feels like instructional overload. 

## Potential risks

In June 2018, BVA Dispatch was receiving and processing 40-60 of returned mail per day. We should monitor the amount of returned mail for AMA cases. Since Vet360 was implemented, veteran addresses are supposed to be more accurate in Caseflow. We should see if this data is contributing to a decrease in returned mail and increased cost and time savings. 

BVA Dispatchers (and others at BVA) are mailing letters to the Veteran's rep using a database of VSO and attorney addresses that lived in VACOLS. We should monitor the amount of returned mail to determine if this is a reliable source. 

BVA Dispatchers need a reliable, up-to-date list of congresspeople and addresses so that decision letters aren't returned to BVA. Caseflow can consider using an API for this information rather than maintaining a list that changes every few years. We should monitor the amount of returned congressional mail to ensure that our list is reliable. 

While contested claims are rare, Caseflow will eventually support them. BVA Dispatchers need this information so that they can mail copies of the decision letter to contested claimants and their rep(s). When we add contested claimant and congressional data fields to Caseflow, BVA Dispatch needs to be alerted so that they can update their SOPs for their department and Paul should be alerted to that the IDT can automatically generate these letters.