# Proposed process for how to conduct Fork PRs 

2021-10-19 | Andrew Nieuwsma 
Approval Pending

## Introduction

As an open source program we will have external contributors contribute.  The standard method of open source contributions is the FORK and PR method. This document will explain why the FORK and PR method is important. How the process should work and some of the very necessary guardrails that we need to maintain to protect our code base and our organization.

### Why FORK?

There are only a few methods of contribution to repositories beyond 'emailing changes' to a contributor and asking them nicely to include them in the next release.  `Direct contribution` where a user has authority to the repository and can make branches, open PRs, and participate in the approval process. `FORK contribution` where a user has the authority to fork the repository, make branches on their fork, open a PR back into the original project (should they desire).  

Fork contribution is the standard model because it allows contributions without un-necessarily expanding the privileges of the users to have authority to actually change the source code. Further more FORK's should NEVER be built directly on the internal build system, as this would be a direct injection mechanism into the build environment, and potentially the rest of the enterprise. If `Olivia` the outsider, who doesnt work for the company, could directly open a PR, and change the jenkinsfile so that it executes scripts on the build hosts; this is a serious attack vector that could lead to serious problems. D.O.S., violation of C.I.A., etc. 

The fork contribution model should be used 'inside the company' for teams that do not own the code base.  E.g. if team X wants to make a change to team Y's code, then they too should follow the fork model. Direct access to team Y's code base should not be permitted unless it is truly a shared code base.  Likely Team X will not take the triage responsibility for Team Y's code change, so they should not have the access.  This is not meant to be political, but is meant to preserve team autonomy. 

## Fork Model

There are a few main parts to this:

1. initial fork 
2. initial PR from fork
3. diversion of PR into a new branch
4. inclusion into mainline(s)

### Initial Fork

Actor: The external contributor who wants to make a code change.

Overview: A contributor identifies they would like to make a code change, and its not in their ownership, so they need to make a fork.

Process: [Fork a Repo](https://docs.github.com/en/get-started/quickstart/fork-a-repo)

### Initial Pull Request from Fork

Actor: the external contributor who made a code change.

Overview: Once the initial code change is done, the contributor needs to open a PR back to the upstream to integrate it.

Process: [Create a Pull Request from a Fork](https://docs.github.com/en/github/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork)

