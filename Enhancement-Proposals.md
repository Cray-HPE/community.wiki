# CSM Enhancement Proposals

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