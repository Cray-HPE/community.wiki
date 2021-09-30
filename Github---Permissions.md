# Github Permissions and Governance

At the time of this writing (2021Q3) Cray-HPE is in a rapid transition from internally hosted stash.us.cray.com to github.com/Cray-HPE. Most repos have not yet been made public open source, yet; though it is our intention to do so as we put our governance components into place. 

There are a handful of teams represented in CSM: 

- `metal`
- `net`
- `cloud`
- `hms`
- `cms`
- `pet`
- `sec`

There might technically be a few other teams, and some hybrid teams, but this is pretty much our current composition.  Each team has a set of repositories that they are responsible for; they own the full development pipeline for the repo.  e.g. `hardware-management` team is responsible for the `hms-firmware-action` repo, and it's artifacts: `cray-fas` docker image, `cray-fas` helm chart.  There are also documentation considerations and manifests, these are not owned by any one team but are shared by many teams. From this we can derive some principles:

### Principle 1 -> where possible avoid 'individual' repo access.

Individuals will come and go over time.  We should never add an individual to a repository (there might be some possible exceptions).  This un-necessarily increases the administration overhead.  Instead, if an individual is the member of a team, say `hms` they should be added to the `hardware-management` team. The `hardware-management` team should be given permissions to a repo if its in their portfolio.

### Principle 2 -> assign teams to repo access according to team portfolio.

There are only two reasons why a team needs to be added to a repo: 

1.  The repo is part of the teams portfolio. e.g. `hms-capmc` is part of the `hms` portfolio so `hardware-management` should be given authority to the repo. 
2. **RARE**: The repo is part of the shared ownership between multiple teams. i.e. no singular team has the repo as part of its portfolio. Instead see principle 3 

### Principle 3 -> Leverage 'shared CSM teams' for joint ownership repos.
 
Instead of adding 'teams' to repos like docs-csm or the manifest repos we should leverage a common team (e.g. `Shasta-CSM`) where all CSM developers have access to the joint ownership repos.   There might need to be a few 'privilege bands' of teams: ex: `CSM_Admins`, vs `Shasta-CSM`: `CSM_Admins`, have `admin` authority to all repos, `Shasta-CSM` has `write` authority to shared ownership repos only.

### Principle 4 -> Create `admin` teams that retain administrative function, otherwise restrict permission to the least privilege needed. 

In hms we have many developers.  Not all of them need admin authority to the `hardware-management` portfolio repositories.  The correct privilege level is most likely write or maintain (they are very similar). However at least one developer needs to have administrative authority; rather than adding them individually to the repositories, create a `{team}-admin` team that the admin personnel can be assigned to.  This team should be given admin authority to the team portfolio.  e.g. `hardware-management-admin` is the `admin` companion to `hardware-management` team.

### Principle 5 -> Leverage FORK and PR for all authorities outside a team boundary.

If an external collaborator, or external to CSM, but HPE personnel, wants to contribute to a repo they should generally be encouraged to FORK the repo and open a PR.  They should not be added directly to the repo (violates principle 1), nor should they be added to the team (violates principle 2) as this would give that person authority to many more repos than intended.   It is possible that in some cases we might consider adding them to a shared CSM team (in the example of contributing to `docs-csm`), but this is the exception to the rule.   

If you are not part of the team who owns the repo, and its not appropriate for you to be added to that team, you MUST FORK!


## FAQ

1. I need to create a github account and be enrolled in the Cray-HPE organization, how do I do that?
    1. [create a github.com account](https://www.wikihow.com/Create-an-Account-on-GitHub)
    2. [enable two-factor authentication](https://docs.github.com/en/authentication/securing-your-account-with-two-factor-authentication-2fa/configuring-two-factor-authentication)
    3.  IF you are in the `cray` slack workspace; use the `create github account` workflow on the `#casm-oss-transition` page; 
    4.  ELSE you probably already know how to get in touch with us.
2. Why do I need a Cray-HPE github account?
    * any user account on github.com can be added to the Cray-HPE organization at our discretion.  
    * You may need to be added to the organization if:
        * you are part of the Open Source Software (OSS) initiative and would not otherwise have access to 'private' repositories in github.
        * you need to contribute back to the OSS program.
3. How do I get access to repo XXXX?
    * Assuming you have a Cray-HPE github account, you should be able to have `read` access to all repositories. 
    * If you need more specific access we have a few specific patterns: ([based on this policy](https://github.com/Cray-HPE/community/discussions/24)).  There are a few exceptions to these principles, but not many.
        1. `shared CSM teams` - This is for repos all `shasta-csm` contributors need privileges to
            * The [`shasta-csm`](https://github.com/orgs/Cray-HPE/teams/shasta-csm/repositories) team, has the following repository permissions. This is a work in progress so its possible that:
            *  YOU may need to be added to this team
            *  a repo may need to be added to this list (but it shouldn't be a repo that is part of a `team portfolio`)
            *  a permission level may need to be adjusted, but we wont set a permission level higher than `maintain` (`write` and `maintain` are almost identical - we will NOT EVER make a repo `admin` authority to this team.) 
        2. `team portfolio` - This is for direct team level contributions
        3. `fork & pr` - this is for all other contributions
            * If you are not part of the `shasta-csm` team, and shouldn't be; AND if you are not part of `portfolio team` then you should use the `fork and PR` method.  Fork the repository and submit a PR.  This is the standard OSS pattern. [See an example of how to do this.](https://mattstauffer.com/blog/how-to-contribute-to-an-open-source-github-project-using-your-own-fork/)
    1. Figure out which pattern you fit into> Generally you will either need to have a modification of `shasta-csm` or need a `team portfolio` modification. Follow the workflow. If you dont fit one of the workflows, reach out in `#casm-oss-transition`.
 1. Which workflow is right for me? (See `#casm-oss-transition` on `cray` workspace)
    1. `Add repo to Shasta-CSM team` - ask a repo to be enrolled or permissioned changed on a repo for `shasta-csm` team.
    2. `Add person to Shasta-CSM team` - ask a person to be added to `shasta-csm` team.
    3. `Add team to repo` - ask a team to be added to a repo as part of their 'portfolio'.
    4. `Create github account` - ask to enroll a person into Cray-HPE github organization.
