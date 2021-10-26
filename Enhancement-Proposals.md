Authors: Randy Kleinman, Andrew Nieuwsma
Date: 2021-10-26 | Approved

# Overview:
This document describes two change management processes that CSM will rely on.  `Enhancement Proposals` and `Solution Interoperability Team` notifications.  This document describes when and how to follow each process and why it is important to be followed.

# Enhancement Proposals (EP)

## What is an EP

An enhancement proposal (EP) is a document that summarizes a proposed, substantial change to the existing CSM product. Localized changes to individual CSM components are handled through processes specific to those components, but may be handled as an EP if requested. EPs detail architectural changes that involve:

  1. multiple CSM components or Special Interest Groups (SIGs) working together in a new way,
  1. complex customer workflows (e.g. install/upgrade/backup/rollback/restore),
  1. substantial modification to APIs, data models, configuration, or blocks of information CSM depends on,
  1. significant effort or result in significant changes to any CSM component (e.g. deprecation/replacement),
  1. UX or operational changes such that CSM users would require retraining to use the feature.

If doubt remains regarding the scope of the change, create an EP.

## When to Create an EP

Create an EP once the design has been written down and vetted by the team that will implement the proposed changes. The CASM technical leadership reviews the design once it is complete, and before it is approved for implementation. If a prototype has been completed, a demonstration of that should be included in the EP.

## Where to Submit an EP

EPs are submitted as GitHub issues in the Cray-HPE/community repository. [Create a new issue](https://github.com/Cray-HPE/community/issues/new/choose) and choose "Get Started" on the Enhancement Proposal link. Use the template to fill out the proposal.

A [dashboard](https://github.com/Cray-HPE/community/projects/2) in the Cray-HPE/community repository shows all of the EPs.

Remember that the EP is not a re-hash of the design or a place to design by committee. Instead it provides information to CASM technical leadership about the change and where they can find more information about the proposed changes.

## Who Creates an EP

Anyone can create an EP. CASM technical leaders choose to approve or reject individual EPs.

## EP Process

1. Capture customer requirements and enhancements and design a solution.
1. Socialize the solution and capture feedback to ensure the design's fidelity is high. Do this with the teams that will eventually implement the change and the CSM SIG membership.
1. Create an Enhancement Proposal and get it approved by the CASM tech leadership. They review new proposals each week on Thursdays.
1. Follow the CSM feature proposal process in Jira (CASMFEAT project) to get the change planned on the CSM project timelines.
1. Implement the change and get it released to users.
1. Celebrate and do it again!

# Solution Interoperability Team (SIT) engagement.

Once the EP change has been reviewed and approved by the CSM tech leads, it may also need to be assessed for submission through the SIT (Solution Interoperability Team) process.  The SIT process has a Slack channel on the main Cray workspace: [`#solution-interoperability-team`](https://cray.slack.com/archives/C028132JK88). It is required that an EP go through SIT if the change is reasonably anticipated to change: 

* published API of CSM
* known published artifact
* known published process

The purpose of this review is to not be overly restrictive but to ensure that all aspects of our technical leadership across the business are aware of changes that would impact their architecture and operations. We maintain the liberty to change our software as our business needs evolve, but this process is used to help keep other teams (outside CSM) in sync with our changes.

## SIT Overview:

The Solution Interoperability Team (SIT) was formed to address topics that affect multiple products.  It provides an official and public forum that anyone can use to bring topics to the attention of product technical representatives for discussion and resolution.  This includes forward-looking topics as well as short-term issues.  Each designated product representative is responsible for reviewing incoming topics in a timely manner and working with the other representatives to document an agreed-upon solution if the topic affects their product.  

To enable quick response, the team will primarily utilize [this Confluence page - Internal to Cray ONLY](https://connect.us.cray.com/confluence/display/HPCSWPM/Solution+Interoperability+Team) and the [`#solution-interoperability-team`](https://cray.slack.com/archives/C028132JK88) Slack channel to discuss topics and record results.  When necessary, meetings will be scheduled to discuss topics with the affected product representatives and interested parties.

### SIT Process
1. A submitter adds a new topic to the Topics table on this page and fills in as much information as possible.  All topics should ideally have a corresponding Jira issue to track detailed discussion and to link to existing or future related Jira issues.
1. Once the topic has been added to the Confluence page, the submitter sends email to the solution-interoperability-team mailing list announcing the topic and providing details.
1. Team representatives must monitor the mailing list.  When a new issue is announced, team representatives should review/discuss ASAP.  This can be done via the corresponding Jira and the #solution-interoperability-team Slack channel.  The product representative most closely related to the issue should help drive the discussion.  Product representatives are responsible for including additional subject matter experts in the discussion.  Dean Roe will monitor topics and prod team representatives if discussion stalls.
1. If discussion via Jira and the Slack channel is not sufficient to drive the topic to resolution, the submitter and their product representative should schedule a meeting with the affect product team representatives and subject matter experts.
1. Results of the team review should be summarized in the corresponding Jira issue by the submitter and their product representative and also recorded in the table below. 
1. A product representative from each product must record their approval of the topic in the table.