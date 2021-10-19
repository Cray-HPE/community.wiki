# Proposed process for how to conduct Fork PRs 

2021-10-19 | Andrew Nieuwsma 
Approval Pending

## Introduction

As an open source program we will have external contributors contribute.  The standard method of open source contributions is the FORK and PR method. This document will explain why the FORK and PR method is important. How the process should work and some of the very necessary guardrails that we need to maintain to protect our code base and our organization.

### Why FORK?

There are only a few methods of contribution to repositories beyond 'emailing changes' to a contributor and asking them nicely to include them in the next release.  
* `Direct contribution` where a user has authority to the repository and can make branches, open PRs, and participate in the approval process.
* `FORK contribution` where a user has the authority to fork the repository, make branches on their fork, open a PR back into the original project (should they desire).  

Fork contribution is the standard model because it allows contributions without un-necessarily expanding the privileges of the users to have authority to actually change the source code. Further more FORK's should NEVER be built directly on the internal build system, as this would be a direct injection mechanism into the build environment, and potentially the rest of the enterprise. If `Olivia` the outsider, who doesnt work for the company, could directly open a PR, and change the jenkinsfile so that it executes scripts on the build hosts; this is a serious attack vector that could lead to serious problems. D.O.S., violation of C.I.A., etc. 

The fork contribution model should be used 'inside the company' for teams that do not own the code base.  E.g. if team X wants to make a change to team Y's code, then they too should follow the fork model. Direct access to team Y's code base should not be permitted unless it is truly a shared code base.  Likely Team X will not take the triage responsibility for Team Y's code change, so they should not have the access.  This is not meant to be political, but is meant to preserve team autonomy. 

## Fork Model

There are a few main parts to this:

1. initial fork 
2. initial PR from fork
3. diversion of PR into a new branch
4. inclusion into mainline(s)

### 1. Initial Fork

Actor: The external contributor who wants to make a code change.

Overview: A contributor identifies they would like to make a code change, and its not in their ownership, so they need to make a fork.

Process: [Fork a Repo](https://docs.github.com/en/get-started/quickstart/fork-a-repo)

### 2. Initial Pull Request from Fork

Actor: the external contributor who made a code change.

Overview: Once the initial code change is done, the contributor needs to open a PR back to the upstream to integrate it.

Process: [Create a Pull Request from a Fork](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork)

### 3. Diversion of Pull Request into a New Branch

Actor: The team that OWNs the upstream code that has been forked FROM.

Overview: It is quite likely given our setup that a direct PR from FORK into a release branch will not work, because Jenkins will not build the PR or branch.  Furthermore we may have more extensive testing we would like to complete before we 'release'.  Therefore the team needs to divert the PR into a separate branch in the repository so they begin integration towards release. 

Process:  After the external contributor has opened the PR from fork the team reviews the changes.  There is a 'synchronization' that occurs in this phase.  Direct to 'release' branch merges are probably blocked by policy, so the team designee will need to create a NEW branch off of the PR.   Choose very wisely! Ideally the contributor knew what branch to target to begin with, but that may not be the case.     The team MUST know where they want to put the code.  Once the PR has been Diverted, merge it, then proceed onto the final step in the process.

#### Example Scenario

Imagine we have a fork of `PETSHOP` from `Oscar`. His repo is called: `Oscar/Petshop` and his branch is called: `feature/add-dogs`

Oscar opens a PR (# 238) from `Oscar/Petshop/feature/add-dogs` to `PETSHOP/1.0`

From the PR:

1.  Create a new branch (verify it is the correct source branch) & give it a meaningful name that will tie it to the FORK PR.  This should be a short lived branch.  EX. create: `integration/PR-238-targeting-1.0`
2. Edit the PR and change the destination from `1.0` to `integration/PR-238-targeting-1.0`
3. Complete the PR review, and when appropriate merge it.

You wont be able to build the branch or PR until it merges, and we should take care to make sure it is safe and lives up to our standards for contributions.

### 4. Inclusion in Mainline

Actor: The team that OWNs the upstream code that has been forked FROM.

Overview: Once the PR has been merged into a staging 'integration' branch, the team should make sure it meets the final checks necessary (like building, deployment, etc) then take care to merge the work into 'release' (or appropriate branch). If the work is not ready then the external contributor and team should work out how to reconcile those needed changes according to the repo policies; e.g. new PR by contributor or collaboration between code owners and collaborator.  This is up to the team policy.

Process: After the external PR has been merged into integration the team needs to complete final checks, or perform what ever other missing work needs completed, then be sure to make a new PR to push the code to its final destination.

#### Example Scenario

Building on our previous example, once Oscar's PR: #238 has been merged into `integration/PR-238-targeting-1.0` the team should:

1. ensure the code builds and meets any addition code merging gates (testing, QA, deployment, etc).
2. open a PR from the integration branch to the final destination branch: `PR #239 Merge integration/PR-238-targeting-1.0 into release/1.0`
3. merge PR #239 according to repo policy.
