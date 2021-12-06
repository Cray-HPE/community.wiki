# process for how to conduct Fork PRs 

2021-10-25 | Andrew Nieuwsma | 
Approved.

## Introduction

As an open source program we will have external contributors contribute.  The standard method of open source contributions is the FORK and PR method. This document will explain why the FORK and PR method is important. How the process should work and some of the very necessary guardrails that we need to maintain to protect our code base and our organization.

### Why FORK?

There are only a few methods of contribution to repositories beyond 'emailing changes' to a contributor and asking them nicely to include them in the next release.  
* `Direct contribution` where a user has authority to the repository and can make branches, open PRs, and participate in the approval process.
* `FORK contribution` where a user has the authority to fork the repository, make branches on their fork, open a PR back into the original project (should they desire).  

Fork contribution is the standard model because it allows contributions without un-necessarily expanding the privileges of the users to have authority to actually change the source code. We have carefully set the execution permissions for Jenkins so that a ForkPR build will use the Target (what is merged INTO) as the base for its Jenkinsfile.  This eliminates a fair amount of risk from the outside actor modifying the direct build invocation script (the jenkinsfile) and causing it to do something malicious.  We have also applied similar settings to Github actions to protect them.  However, we must always be on guard for code changes into our repositories that onced merged would pose a security risk to our build hosts, environment, or product. 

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

### 3. Approval of Pull Request

Actor: The team that OWNs the upstream code that has been forked FROM.

Overview: 

1. The team the OWNs the upstream code must verify that the code change is functionally correct and is compliance with our internal standards.

1. Upon approval the code may be directly merged into the branch the team chooses.  
    
    1. This might be directly INTO a releasable branch, or 
    1. into a integration branch for further testing (based on repo/team policy).  

* There is a 'synchronization' that occurs in this phase. The team that OWNs the code will need to engage with the contributor who opened the PR to help them ensure the PR meets standards and is appropriate. 
* Important note, just because a PR meets internal quality standards is not a guarantee that the code will be accepted, each team retains the final authority to reject PRs from contributors as they are the maintainers of the source code. 
* The team that OWNs the code should set own of its members as the **assignee** who is delegated to shepherd this PR through the process.