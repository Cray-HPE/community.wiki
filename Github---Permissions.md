### FAQ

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
