# Introduction

Cray System Management (CSM) includes many individual components (e.g. microservices) that are released independently and rolled up into an overall CSM release through a [manifest](https://github.com/Cray-HPE/csm). CSM releases are long-lived, having a support window of many years, and multiple CSM releases are supported concurrently. As a result, individual CSM components need a development and release process that allows for new features to be added without interfering with support of previous component releases that are in use on customer systems.

In CSM release 1.2.x and previous, many CSM components were managed through a Github organization-wide set of CSM versioned release branches in each repository (`release/csm-1.0`, etc). These monolith branches required all components to release new versions for a new version of the overall CSM release. While this made it simpler to gather artifacts into CSM release-specific buckets, creating new versions of CSM components even if they have no changes is antithetical to [semantic versioning](https://semver.org), which is the _de facto_ versioning standard for CSM components and APIs. This "bumping" of versions required a non-trivial amount of developer time for no realizable gain in software functionality.

## Component-specific Development and Release

To address the ability to support field releases as well as maintain new feature velocity, CSM technical leadership has approved the practice of allowing CSM components to govern their own development and release workflows independent of overall CSM releases. This will allow CSM developers to maintain autonomy on a component-by-component (or repo-by-repo) basis. With CSM's manifest-driven approach, components are now able to release per their semantic differences (only) and include new component releases as determined by feature introduction and bug resolution instead of overall CSM release cadence.

## Opt-in Workflow: git-flow

After reviewing several development workflows, [git-flow](https://nvie.com/posts/a-successful-git-branching-model/) appears to be a model that may work well for a majority of CSM component repositories. As CSM is open-source software, it also makes sense to pursue a well-known workflow that contributors can educate themselves on through a public body of knowledge. git-flow was proposed in 2010 and is mature in community usage, understanding, and supporting tools.

While some repositories may benefit from transitioning to a git-flow model, each component should be evaluated for git-flow's usefulness to the development and release of the component. If git-flow is a good match, this document provides a guide for CSM contributors to work through  transitioning to and using git-flow for development, release, and support of components.

The rest of this document assumes you are familiar with git-flow and the branching, tagging, and overall workflow. See [the original blog post](https://nvie.com/posts/a-successful-git-branching-model/) for more information and refer to the image of the workflow below.

<img alt="Git-flow Branching Diagram" src="https://nvie.com/img/git-model@2x.png" width="540" />

# Developer Guide

<a name="developer-environment"></a>
## Developer Environment

The following tools are not required to follow a git-flow workflow, but will greatly enhance the experience. This guide will assume all of them are installed and configured. They are available for Mac, Windows, and Linux environments.

<a name="developer-environment-git-flow-plugin"></a>
### `git flow` Plugin

The `git flow` plugin provides short subcommands for creating and publishing branches used in the git-flow workflow.

* [gitflow](https://github.com/nvie/gitflow) repository
* [installation manual](https://github.com/nvie/gitflow/wiki/Installation)
* How-to pages:
  * Overview: https://jeffkreeftmeijer.com/git-flow/
  * Cheatsheet: https://danielkummer.github.io/git-flow-cheatsheet/

**WARNING**: Since CSM repositories rely on pull requests in GitHub to introduce changes, the `git flow [...] finish` subcommand should be avoided since it merges feature/release/hotfix branches into _local_ develop and main/master branches, which generally cannot be pushed to directly. The `start`, `pull`, and `publish` branches are the most useful in a pull request environment. 

<a name="developer-environment-gitversion"></a>
### GitVersion

GitVersion is a project that aims to simplify the process of code versioning based on [SemVer](https://semver.org) and git-flow. GitVersion has all kinds of integrations with different build systems, but can also be used locally. With just a config file in the repository, it autogenerates versions by inferring the branching model and parsing commit and tagging history.

* Documentation: https://gitversion.net/docs/
* Installation: https://gitversion.net/docs/usage/cli/installation
* Configuration Guide: https://gitversion.net/docs/reference/configuration
* How GitVersion calculates version on git-flow branches: https://gitversion.net/docs/learn/branching-strategies/gitflow/examples

GitVersion is optional if a component has its own custom means of determining versions. The [GitHub Actions workflows](#workflows-github-actions) used in this guide require it. See the [Branch Conventions](#branch-conventions) section for how GitVersion relates to git-flow branches.

<a name="developer-environment-github-cli"></a>
### GitHub CLI

The GitHub CLI is very useful for interacting with GitHub actions, GitHub release, and pull requests from the command line. Developers can increase their productivity by reducing switching back and forth between their terminal and the GitHub web to do simple tasks.

* [Main page](https://cli.github.com/) including installation instructions
* [Manual](https://cli.github.com/manual/gh)

<a name="branch-conventions"></a>
## Branch Conventions

Branching in the CSM environments using this workflow follows the recommended git-flow naming conventions:

* `master` (or `main`) as the production-ready release branch (this guide uses `master`, but `main` can be used interchangeably),
* `develop` as the latest development changes for the "next release", where the next release is a major or minor version increment (this is configurable in GitVersion) from the latest production release,
* `release/[X.Y.Z]` branches for upcoming (beta) releases that are ready for final testing and/or hardening,
* `feature/...` branches for new features, or upcoming bug fixes that are not critical patches, generally an issue number is recommended (e.g. `feature/CASMFEAT-1234`),
* `hotfix/[X.Y.Z]` branches for critical fixes to production releases.

Historic CSM monolith release branches (e.g. `release/csm-1.0`) should be ignored in the git-flow workflow. Backports and hotfixes to these branches should continue with the workflows associated with these branches.

<a name="branch-example-gitversion-yml"></a>
#### Example GitVersion.yml File

The following `GitVersion.yml` file serves as a basic configuration that more or less works in most CSM component repositories. 

```yaml
# Gitflow Configuration for this repository
mode: ContinuousDeployment
branches:
  main:
    regex: ^master$|^main$
    mode: ContinuousDelivery
  develop:
    regex: ^develop$
    increment: Minor           ## The NEXT release will be 1.2.0 if the latest production release is 1.1.x
    mode: ContinuousDeployment
  release:
    # Do not consider legacy release/[shasta,csm]-* branches as gitflow release branches
    regex: ^release\/[\d.]+
    mode: ContinuousDelivery
  feature:
    regex: ^features?[/-]
    mode: ContinuousDelivery
  pull-request:
    regex: ^(pull|pull\-requests|pr)[/-]
    mode: ContinuousDelivery
  hotfix:
    regex: ^hotfix(es)?[/-]
    tag: hotfix
    mode: ContinuousDelivery
  support:
    regex: ^support[/-]
    mode: ContinuousDelivery
ignore:
  sha: []
merge-message-formats: {}
```

It is **highly recommended** that you keep `increment: Minor` set for the `develop` branch. This means that backwards-compatible features are the default changes to the next production release. By setting the increment to `Minor` instead of `Patch`, that leaves room for hotfixes to use `Patch` versions to fix any issues to the new features that were introduced by the commits to develop and subsequently released on the production branch. See the [examples below](#workflows-incrementing-versions) for how to manage version changes using commit messages while in the process of development.

Other branches such as `support` and `pull-request` are GitVersion defaults and may or may not be used.

<a name="versioning"></a>
## Versioning

After installing the `gitversion` CLI tool, either run the `gitversion init` utility to set up the configuration file, or use the example file from above. GitVersion is highly configurable, and it is recommended to use the example file.

<a name="versioning-get-version"></a>
### Get the version

Run `gitversion` with no options to get full JSON versioning output:

```bash
joe@dev ~/repo (develop) $ gitversion
{
  "Major": 1,
  "Minor": 4,
  "Patch": 24,
  "PreReleaseTag": "alpha.16",
...
  "MajorMinorPatch": "1.4.24",
  "SemVer": "1.4.24-alpha.16",
...
}
```

GitVersion outputs more information than what is shown above and that may or may not be useful. All of the variables that are output are explained in the [GitVersion docs](https://gitversion.net/docs/reference/variables). Typically the `SemVer` field is the most useful and is used to determine versions in the developer workflows in this guide. For simplicity, add `jq` to just get the `SemVer` field or use the `showvariable` option:

```bash
joe@dev ~/repo (develop) $ gitversion | jq -r .SemVer
1.4.24-alpha.16
joe@dev ~/repo (develop) $ gitversion -showvariable SemVer
1.4.24-alpha.16
```

You may find it handy to just alias this in your shell's rc file. For instance:
```bash
joe@dev ~/repo (develop) $ alias semver='gitversion -showvariable SemVer'
joe@dev ~/repo (develop) $ semver
1.4.24-alpha.16
```

Here is a summary of the output above:

| Value | Field           | Description                                                                                              |
|-------|-----------------|----------------------------------------------------------------------------------------------------------|
| 1     | Major           | SemVer major version                                                                                     |
| 4     | Minor           | SemVer minor version                                                                                     |
| 24    | Patch           | SemVer patch version                                                                                     |
| alpha | PreReleaseLabel | Text identifier to delineate between production releases, and other pre-releases                         |
| 16    | PreReleaseTag   | Pre-release tag, usually denotes the number of commits since the last production release or branch event |

#### Release Labels

For the [branching convention](#branch-conventions) associated with the sample `GitVersion.yml` file, the `PreReleaseLabel`s are as follows:

| PreReleaseLabel   | Branch             | Release Type                 | Example          |
|-------------------|--------------------|------------------------------|------------------|
| alpha             | `develop`          | pre-release (unstable)       | 1.4.24-alpha.16  |
| beta              | `release/**`       | pre-release (stable)         | 1.5.0-beta.11    |
| hotfix            | `hotfix/**`        | pre-release (stable bugfix)  | 2.1.24-hotfix.4  |
| (empty)           | `main` or `master` | production release (stable)  | 1.6.0            |

For a stable/production release, no pre-release information is present.

<a name="keep-a-changelog"></a>
### Keep A Changelog

This developer guide assumes that the repository has its own `CHANGELOG.md` file and that the file follows the [Keep A Changelog](https://keepachangelog.com) format. Automated processes assume this file is in this format in order to produce release notes that are made available to CSM release managers when manifest pull requests are created.

By keeping a changelog and making updates to it as the changes are made, it makes it easier for release managers to make proper decisions on when and why to include a new component, and helps other developers who may be integrating with the component be apprised of the differences between versions.

The format is very simple. Unreleased changes go at the top, with released (or soon-to-be-released) changes following in order. Each section has one or more of the following subsections: `Added`, `Changed`, or `Removed` which are filled out as appropriate. Here is the basic file structure:

```
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Changed some thingy to the new thingy (CASMFEAT-1234)

## [1.0.0] - 2021-07-28

### Added

- Entries for new stuff
- Go here
- You can even take credit for your own changes by @'ing yourself: @rkleinman-hpe

### Changed

- Changed stuff
- Goes here
- And don't forget to reference an issue ticket like CASMFEAT-456, if relevant

### Removed

- Notes about removed stuff
- Go here
- But don't just copy git commit messages here
- People who want to know if they should take the changes are the audience

## [0.3.0] - 2020-07-28

### Added

- You get the idea.
...
```

**WARNING**: The spacing in this file is important for rendering, specifically after subheadings (`##` and `###`), cuz Markdown.

**NOTE**: The [Changelog Checker GitHub Action](#workflows-github-actions) will fail if a pull request does not contain a modified changelog file. Admittedly, this can be a pain because it forces a changelog entry for every pull request even if the request only contains insignificant changes. Regardless, the Changelog Checker's nagging does ensure that the changelog is updated, which is overall a beneficial thing.

## CSM Workflows

The following sections show CSM-specific git-flow workflows that add new features, fix code deficiencies, and prepare various code milestones for releases. Each section explains how to achieve the goal of the section with CLI commands and examples from the [cray-product-catalog](https://github.com/Cray-HPE/cray-product-catalog) repository.

These CSM git-flow workflow examples will utilize the CLI tools referenced in the [Developer Environment](#developer-environment) section, screenshots from the GitHub web (when applicable), and the GitHub Actions that exist in the repository that automate some of the processes.

<a name="workflows-csm-diagram"></a>
### CSM-specific Workflow Diagram

Below is a diagram based on the original git-flow workflow, but it includes CSM-specific instructions and GitHub Actions in place to help developers contribute and release their component.

* Text annotations in black are basic `git` commands used by the developer
* Text annotations in red are GitHub Actions workflows that are done on behalf of and as a result of actions taken by the developer and are summarized in [GitHub Actions Workflow Support](#workflows-github-actions).

![CSM Git-flow Workflow and Actions](https://github.com/Cray-HPE/community/blob/main/contributors/diagrams/CSM%20Gitflow.drawio.svg)

<a name="workflows-csm-gitflow-differences"></a>
### Differences with Original Git-flow

The CSM-specific workflow differs from the original git-flow workflow in one specific area. In the original git-flow, changes made to the release and hotfix branches are merged back to `develop` from those respective branches. This ensures that all commits that are in master are also in develop and can be incorporated with in-progress and future feature branches, even if they happen as a result of preparing releases (on release branches) or fixing already released code (on hotfix branches).

With the CSM-specific workflow, the `master` branch is merged back to `develop` after release and hotfix branches have been merged. There are two reasons this is done:

1. The commits made to release/hotfix branches will still be merged back to develop regardless of whether they come from those branches (in the original git-flow) or from `master` (with this CSM workflow). However, CSM repositories rely on pull requests to make changes to  `develop`. It is much less work to do this as a single pull request from `master` back to `develop` when multiple commits have been made that need to go back to `develop`. The original git-flow workflow does not take into account workflows that include pull requests. As a result of this decision, "merge back" PRs to `develop` are autogenerated when release and hotfix pull requests are merged to `master`. See the [Gitflow Merge Back GitHub Action](#workflows-github-actions) and the corresponding [developer workflow](#workflows-gitflow-merge-backs) for handling merge-backs.
1. When [creating a production release](#workflows-production-release), the commit that is tagged on the `master` branch is the most recent commit on the branch, which is the merge commit created when a release or hotfix branch is merged via PR. Therefore, the tagged commit only exists on the `master` branch. If only the commits from the release and hotfix branches were merged back to `develop`, the tag would not exist on the `develop` branch. GitVersion needs this tag on the `develop` branch to properly calculate versions for the feature and `develop` branches.

**Question**: What if in-progress features on feature branches need a fix that is currently only in a release or hotfix branch?

**Answer #1**: It is possible for a developer to cherry-pick a commit or set of commits from a release or hotfix branch, if they are careful and only take the changes they need. After the commit is added to their feature branch, it will eventually end up in `develop` through a feature pull request. If the commits have been merged back from `master` into `develop` because they made it into a production release, it may cause a merge conflict that needs to be manually rectified.

**Answer #2**: The developer may also to manually create a pull request from the release or hotfix branch to `develop` and get it merged, then they must rebase their feature branch on `develop`. If they cannot wait for the fix to be merged to `master` and back to `develop` and then rebase, they will have to ferry the missing commit(s) along by themselves (which is essentially just the original git-flow workflow with a pull request involved).

<a name="workflows-github-actions"></a>
### GitHub Actions Workflow Support

The following GitHub Actions workflows have been developed to support the CSM git-flow developer workflow through the development, build, and release process. The workflow code is not reusable within repos of the Cray-HPE GitHub organization because it is customized for one component. However, the overall workflow steps should be transferrable to any CSM component.

The following workflows have been added to the [Cray-HPE/cray-product-catalog](https://github.com/Cray-HPE/cray-product-catalog/actions) repository and can be copied and customized to other repositories as each converts to a git-flow methodology:

* [Build Artifacts](https://github.com/Cray-HPE/cray-product-catalog/actions/workflows/build-artifacts.yml) - Build the Docker image, Helm Charts, Python modules, etc for the component,
* [Changelog Checker](https://github.com/Cray-HPE/cray-product-catalog/actions/workflows/changelog-checker.yml) - Check pull requests for modified changelogs, ensuring that release managers understand the changes being made to the component,
* [Add Artifact Information to PR](https://github.com/Cray-HPE/cray-product-catalog/actions/workflows/pr-artifacts.yml) - Add artifact download links and deploy scripts to commits that are present in a given PR (if artifacts are directly deployable),
* [Create Release](https://github.com/Cray-HPE/cray-product-catalog/actions/workflows/create-release.yml) - Build artifacts for a tagged commit (where the tag has a `v` prefix and SemVer-compatible version) using the _Build Artifacts_ workflow and create a GitHub release or pre-release denoting the changes,
* [Update CSM Manifest](https://github.com/Cray-HPE/cray-product-catalog/actions/workflows/update-csm-manifest.yml) - Update the CSM manifest (if the component is directly referenced) and create a pull request using a release or pre-release version of a Helm Chart, if applicable.
* [Gitflow Merge Back](https://github.com/Cray-HPE/cray-product-catalog/actions/workflows/gitflow-mergeback.yml) - Autogenerate a PR from the `master` (or `main`) branch back to `develop` when a PR has been merged to `master` (or `main`) from a release or hotfix branch per the official git-flow workflow. This workflow automates merging back in a different way than the original git-flow workflow, but should achieve the same results. See why [here](#workflows-csm-gitflow-differences).

These workflows are denoted in the [diagram](#workflows-csm-diagram) above, and will be referenced in the developer workflows discussed below.

<a name="workflows-adding-a-feature"></a>
### Workflow: Adding a Feature/Fixing a Bug in a Future Release

**Used when:** Adding a major, minor, or patch-level feature or fix to a future release

**Diagram**: This workflow is represented by the magenta circles on the top left of the [CSM-specific Workflow Diagram](#workflows-csm-diagram).

**Prerequisites**:
1. The develop branch is available and up-to-date in the local repository.
    ```bash
    joe@dev ~/repo (master) $ git checkout develop
    Switched to branch 'develop'
    Your branch is up to date with 'origin/develop'.
    joe@dev ~/repo (develop) $ git pull
    Already up to date.
    ```

**Procedure**:
1. Create a feature branch. Typically the name of the branch describes the feature/bugfix or references an issue number. git-flow conventions lump features and bugfixes of this type in to a branch prefix of `feature/` only.
    ```bash
    joe@dev ~/repo (develop) $ git flow feature start CASMFEAT-1234
    Switched to a new branch 'feature/CASMFEAT-1234'
    
    Summary of actions:
    - A new branch 'feature/CASMFEAT-1234' was created, based on 'develop'
    - You are now on branch 'feature/CASMFEAT-1234'
    ```
1. Make the changes necessary to the code base. Don't forget to update the `CHANGELOG.md` file!
    ```bash
    joe@dev ~/repo (feature/CASMFEAT-1234) $ git status
    On branch feature/CASMFEAT-1234
    Changes not staged for commit:
      (use "git add <file>..." to update what will be committed)
      (use "git restore <file>..." to discard changes in working directory)
          modified:   CHANGELOG.md
          modified:   README.md
    
    joe@dev ~/repo (feature/CASMFEAT-1234) $ git diff CHANGELOG.md
    diff --git a/CHANGELOG.md b/CHANGELOG.md
    index f9a2024..90a3714 100644
    --- a/CHANGELOG.md
    +++ b/CHANGELOG.md
    @@ -7,6 +7,10 @@ and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0

    ## [Unreleased]
    
    +### Added
    +
    +- Added reference to Keep a Changelog format to README file
    +
    +### Removed
    +
    +- Remove redundant license/copyright info from README
    +
    ## [1.4.23] - 2022-01-27
    ```
1. Commit the changes and push them up to the remote.
    ```bash
    joe@dev ~/repo (feature/CASMFEAT-1234) $ git add -u

    joe@dev ~/repo (feature/CASMFEAT-1234) $ git commit -m "CASMFEAT-1234: update README to reference LICENSE FILE"
    [feature/CASMFEAT-1234 4f702e6] CASMFEAT-1234: update README to reference LICENSE FILE
     2 files changed, 6 insertions(+), 1 deletion(-)

    joe@dev ~/repo (feature/CASMFEAT-1234) $ git flow feature publish CASMFEAT-1234
    Enumerating objects: 7, done.
    Counting objects: 100% (7/7), done.
    Delta compression using up to 16 threads
    Compressing objects: 100% (4/4), done.
    Writing objects: 100% (4/4), 1.17 KiB | 398.00 KiB/s, done.
    Total 4 (delta 3), reused 0 (delta 0), pack-reused 0
    remote: Resolving deltas: 100% (3/3), completed with 3 local objects.
    remote:
    remote: Create a pull request for 'feature/CASMFEAT-1234' on GitHub by visiting:
    remote:      https://github.com/Cray-HPE/cray-product-catalog/pull/new/feature/CASMFEAT-1234
    remote:
    To github.com:Cray-HPE/cray-product-catalog.git
     * [new branch]      feature/CASMFEAT-1234 -> feature/CASMFEAT-1234
    Already on 'feature/CASMFEAT-1234'
    Your branch is up to date with 'origin/feature/CASMFEAT-1234'.
    
    Summary of actions:
    - A new remote branch 'feature/CASMFEAT-1234' was created
    - The local branch 'feature/CASMFEAT-1234' was configured to track the remote branch
    - You are now on branch 'feature/CASMFEAT-1234'
    ```
1. Create a pull request using the URL in the remote output above in a web browser, or use the GitHub CLI.
    ```bash
    joe@dev ~/repo (feature/CASMFEAT-1234) $ gh pr create --assignee @me --base develop --title "CASMFEAT-1234: Update License Text in README"
    
    Creating pull request for feature/CASMFEAT-1234 into develop in Cray-HPE/cray-product-catalog
    
    ? Body <Received>
    ? What's next? Submit
    https://github.com/Cray-HPE/cray-product-catalog/pull/89
    ```
    The GitHub CLI assumes the `head` branch is the currently checked out branch, so it was omitted from the command.
1. Note that `gitversion` has computed version this commit using the branch name and the number of commits since the branch was created. This version will be used to generate artifacts.
    ```bash
    joe@dev ~/repo (feature/CASMFEAT-1234) $ gitversion -showvariable SemVer
    1.4.24-CASMFEAT-1234.1
   ```
1. When this branch was pushed, the _Build Artifacts_ GitHub Actions workflow was triggered. You can view the results of this action by:
    1. Navigating to the "Actions" tab in the repository web interface, click on the "Build Artifacts" workflow link on the left sidebar, and then click on the workflow run for the `CASMFEAT-1234` branch, or
    1.  Use the GitHub CLI with `gh run list --workflow build-artifacts.yml` and view the logs of the workflow with `gh run view <workflow id>` where the workflow id is selected from the `gh run list` command. _PRO TIP_: You can also use `gh run watch` to view all workflows that are currently running in your terminal.
    1. Navigate to the pull request in the web interface and find the commit used to create the pull request. A bot has included a comment that references the artifacts, and in this case, a script to deploy the artifacts (shown minimized below). The bot did this using the _Add Artifact Information to PR_ GitHub Actions workflow. Follow the links in the comment to view the artifacts on Artifactory and copy/paste the script to a test system to get started using them. Sweet! 
  ![Build Artifacts PR Comment](https://github.com/Cray-HPE/community/blob/main/contributors/diagrams/pr-comment.png)
7. When the pull request is ready to merge, go ahead and do so in the web interface or use `gh pr merge` with the CLI.
8. The feature branch can now be removed, and you can verify the commit exists in the git log.
    ```bash
    joe@dev ~/repo (feature/CASMFEAT-1234) $ git checkout develop
    
    joe@dev ~/repo (develop) $ git branch -d feature/CASMFEAT-1234
    
    joe@dev ~/repo (develop) $ git pull
    
    joe@dev ~/repo (develop) $ git log --oneline --graph -3
    *   b743cc3 Merge pull request #89 from Cray-HPE/feature/CASMFEAT-1234
    |\ 
    | * 4f702e6 CASMFEAT-1234: update README to reference LICENSE FILE
    |/
    *   36caabf Merge pull request #88 from rkleinman-hpe/develop
    ```

<a name="workflows-download-artifacts"></a>
### Download Artifacts from a Build

Using the GitHub CLI, you can download the artifacts built by the _Build Artifacts_ GitHub Action directly to your workspace. These artifacts are stored as build artifacts from the GitHub Actions workflows, and are the same artifacts as those that are subsequently uploaded to Artifactory during the same workflow. Beware that artifacts uploaded to GitHub may expire and not be available at some point in the future.

**Used when:** You would like to inspect artifacts locally in your terminal without downloading them through web links.

**Prerequisites**:
1. The repository is available and the branch is checked out and up-to-date in the local repository.

**Procedure**:
1. When looking for the latest artifacts built on a branch, simply download the name of the artifact. For example, to get the JSON file listing the names and artifactory locations of the artifacts that were created in the latest build, run the following:
    ```bash
    joe@dev ~/repo (develop) $ gh run download -n artifacts.json

    joe@dev ~/repo (develop) $ jq -r . artifacts.json
    {
      "IMAGE": "cray-product-catalog-update:1.4.24-alpha.5.20220131214053.b743cc3",
      "IMAGE_TAG": "1.4.24-alpha.5.20220131214053.b743cc3",
      "IMAGE_URL": "https://artifactory.algol60.net/ui/repos/tree/General/csm-docker%2Funstable%2Fcray-product-catalog-update%2F1.4.24-alpha.5.20220131214053.b743cc3",
      "CHART": "cray-product-catalog-1.4.24-alpha.5+20220131214053.b743cc3",
      "CHART_VERSION": "1.4.24-alpha.5+20220131214053.b743cc3",
      "CHART_URL": "https://artifactory.algol60.net/ui/repos/tree/General/csm-helm-charts%2Funstable%2Fcray-product-catalog%2Fcray-product-catalog-1.4.24-alpha.5+20220131214053.b743cc3.tgz",
      "PYMOD": "cray-product-catalog-1.4.24.dev5",
      "PYMOD_URL": "https://artifactory.algol60.net/ui/repos/tree/General/csm-python-modules%2Fsimple%2Fcray-product-catalog%2Fcray_product_catalog-1.4.24.dev5-py3-none-any.whl"
    }
    ```
1. Other artifacts can also be downloaded by name:
    ```bash
    joe@dev ~/repo (develop) $ gh run download -n deploy-script.sh && ls -l deploy-script.sh
    -rw-r--r--  1 joe  staff  1898 Feb  1 11:18 deploy-script.sh
    ```
1. All artifacts for a run can be downloaded by issuing:
    ```bash
    joe@dev ~/repo (develop) $ gh run download
    ```
1. To download the artifacts from a different run on the current branch, or from a different run on a different branch, list the builds and select the run `ID`. Add that ID to the download command:
    ```bash
    joe@dev ~/repo (develop) $ $ gh run list -w build-artifacts.yml
    STATUS  NAME                                                                                 WORKFLOW         BRANCH                      EVENT  ID          ELAPSED  AGE
    ✓       Merge pull request #89 from Cray-HPE/feature/CASMFEAT-1234                           Build Artifacts  develop                     push   1775054286  3m28s    19h
    ✓       CASMFEAT-1234: update README to reference LICENSE FILE                               Build Artifacts  feature/CASMFEAT-1234       push   1774918367  3m24s    20h
    ✓       Merge pull request #88 from rkleinman-hpe/develop                                    Build Artifacts  develop                     push   1752607636  3m26s    5d

    joe@dev ~/repo (develop) $ gh run download -D artifacts 1774918367
    joe@dev ~/repo (develop) $  ls -l artifacts/
    total 0
    drwxr-xr-x  3 joe  staff   96 Feb  1 11:23 artifacts.json
    drwxr-xr-x  3 joe  staff   96 Feb  1 11:23 deploy-script.sh
    drwxr-xr-x  3 joe  staff   96 Feb  1 11:23 docker-image
    drwxr-xr-x  3 joe  staff   96 Feb  1 11:23 helm-chart
    drwxr-xr-x  4 joe  staff  128 Feb  1 11:23 pymod
    ```

<a name="workflows-incrementing-versions"></a>
### Incrementing Major Versions for a Future Release

The default [`GitVersion.yml` file](#branch-example-gitversion-yml) sets the `Increment` field in the `develop` branch to `Minor`. This means that the NEXT production release will be a minor version bump compared to the latest production release (i.e. latest tag on `master`).

GitVersion allows you to control version increments through the `GitVersion.yml` file, but also through specific tags in commit messages. See the [GitVersion docs](https://gitversion.net/docs/reference/version-increments) for more information about version incrementing.

Finally, GitVersion assumes you know what version you want when you create a release or hotfix branch. It will calculate versions based on the SemVer version _in the branch name_. So a release branch of `release/1.5.2` will tell GitVersion that this is the upcoming release version 1.5.2 and will compute versions like `1.5.2-beta.4`, and similarly for hotfix branches (`1.5.2-hotfix.4`).

**Used when:** You would like to control the version of the next release different than the automatic versioning provided by `GitVersion`.

**Prerequisites**:
1. The repository is available and a feature branch is checked out and up-to-date in the local repository.
    ```bash
    joe@dev ~/repo (develop) $ git flow feature start demo-increment
    Switched to a new branch 'feature/demo-increment'
    
    Summary of actions:
    - A new branch 'feature/demo-increment' was created, based on 'develop'
    - You are now on branch 'feature/demo-increment'
    
    Now, start committing on your feature. When done, use:
    
         git flow feature finish demo-increment

    joe@dev ~/repo (feature/demo-increment) $ gitversion -showvariable SemVer
    1.5.0-demo-increment.1
    ```

**Procedure**:
1. Commit a change to the repository that involves a backwards-incompatible change, and therefore a major version change. For demonstration purposes, we won't add anything that GitVersion recognizes to the commit message.
    ```bash
    joe@dev ~/repo (feature/demo-increment*) $ $ git commit -m "Update dependencies; add breaking change"
    [feature/demo-increment 67b6422] Update dependencies; add breaking change
     Date: Tue Feb 1 11:54:47 2022 -0600
     2 files changed, 5 insertions(+), 2 deletions(-)
    joe@dev ~/repo (feature/demo-increment) $ gitversion -showvariable SemVer
    1.5.0-demo-increment.1
    ```
1. At this point, the version is still `1.5.x`, but this is a breaking change. Coax GitVersion into making the version update by adding `+semver: major` or `+semver: breaking` to the commit message:
    ```bash
    joe@dev ~/repo (feature/demo-increment) $ git commit --amend -m "Update dependencies; add breaking change" -m "+semver: major"
    [feature/demo-increment 57e3d6f] Update dependencies; add breaking change
     Date: Tue Feb 1 11:54:47 2022 -0600
     2 files changed, 5 insertions(+), 2 deletions(-)
    joe@dev ~/repo (feature/demo-increment) $ gitversion -showvariable SemVer
    2.0.0-demo-increment.1
    ```
1. When this commit is merged to the `develop` branch, the version there will be incremented as well. The next release branch that is created from `develop` should be `release/2.0.0`.

<a name="workflows-alpha-prerelease"></a>
### Workflow: Creating an Alpha Pre-release

**Used when:** You would like to release an "alpha" version of software, which resides on the `develop` branch. Alpha versions may not be fully tested, or may not include all of the changes that are planned to be delivered.

**Diagram**: This workflow is represented by the yellow circles on the left half of the [CSM-specific Workflow Diagram](#workflows-csm-diagram). As alpha pre-releases are not considered common, the full workflow is not represented in the diagram, but the steps to create an alpha pre-release are shown below.

**Prerequisites**:
1. The develop branch is available and up-to-date in the local repository.
    ```bash
    joe@dev ~/repo (master) $ git checkout develop
    Switched to branch 'develop'
    Your branch is up to date with 'origin/develop'.
    joe@dev ~/repo (develop) $ git pull
    Already up to date.
    ```

**Procedure**:
1. Note the version provided by GitVersion on the develop branch. This will be the version of the alpha pre-release.
    ```bash
    joe@dev ~/repo (develop) $ gitversion -showvariable SemVer
    1.5.0-alpha.166
    ```
1. Tag and push the commit with the value of the `gitversion` output in the previous step to create an alpha release using the _Create Release_ GitHub Actions workflow.
    ```bash
    joe@dev ~/repo (develop) $ git tag v$(gitversion -showvariable SemVer) && git push origin v$(gitversion -showvariable SemVer)
    Total 0 (delta 0), reused 0 (delta 0), pack-reused 0
    To github.com:Cray-HPE/cray-product-catalog.git
     * [new tag]         v1.5.0-alpha.166 -> v1.5.0-alpha.166
    ```
1. To watch the _Create Release_ GitHub Actions workflow from your terminal, use the GitHub CLI and select the workflow run for the `v1.5.0-alpha.166` tag
    ```bash
    joe@dev ~/repo (develop) $ gh run watch
    ? Select a workflow run  [Use arrows to move, type to filter]
    > * Update changelog for README modifications, Create Release (v1.5.0-alpha.166) 1m11s ago
      * Update changelog for README modifications, Build Artifacts (develop) 2m30s ago
    
    ...
    
    ✓ Run Create Release (1780442186) completed with 'success'
    ```
   or navigate to the "Actions" tab in the repository web interface, click on the "Create Release" link on the left sidebar, and then click on the workflow run for the specific tag.
4. To download artifacts from the build of this alpha pre-release, checkout the tag in the repo, and use the GitHub CLI to download artifacts as shown in the [Download Artifacts from a Build](#workflows-download-artifacts) workflow. For example, download just the `artifacts.json` file.
    ```bash
    joe@dev ~/repo (develop) $ git checkout v$(gitversion -showvariable SemVer)
    Note: switching to 'v1.5.0-alpha.166'.
    
    joe@dev ~/repo (tags/v1.5.0-alpha.166) $ gh run download -n artifacts.json -D artifacts
    
    joe@dev ~/repo (tags/v1.5.0-alpha.166) $ jq -r . artifacts/artifacts.json
    {
      "IMAGE": "cray-product-catalog-update:1.5.0-alpha.166.20220201200436.f930cec",
      "IMAGE_TAG": "1.5.0-alpha.166.20220201200436.f930cec",
      ...
    }
    ```
    You can also download the `artifacts.json` file specifically from the GitHub release itself once it has been created, which is the same as the previously downloaded file:
    ```bash
    joe@dev ~/repo (tags/v1.5.0-alpha.166) $ gh release download v$(gitversion -showvariable SemVer) -p artifacts.json
    
    joe@dev ~/repo (tags/v1.5.0-alpha.166) $ diff -s artifacts.json artifacts/artifacts.json
    Files artifacts.json and artifacts/artifacts.json are identical
    ```
5. To view the GitHub pre-release, click on "Releases" in the right sidebar of the repository "Code" tab on GitHub, or view it with the CLI:
    ```bash
    joe@dev ~/repo (tags/v1.5.0-alpha.166) $ gh release view v$(gitversion -showvariable SemVer) | cat
    title:	v1.5.0-alpha.166
    tag:	v1.5.0-alpha.166
    draft:	false
    prerelease:	true
    author:	github-actions[bot]
    created:	2022-02-01T20:03:00Z
    published:	2022-02-01T20:08:10Z
    url:	https://github.com/Cray-HPE/cray-product-catalog/releases/tag/v1.5.0-alpha.166
    asset:	artifacts.json
    --
    ...
    ```

![Alpha Pre-release on GitHub Web](https://github.com/Cray-HPE/community/blob/main/contributors/diagrams/alpha-prerelease.png)

6. To use this alpha pre-release in the CSM product (which probably will be rare), add the pre-release artifacts to the CSM manifest using the [Auto-updating the CSM Manifest with a Release workflow](#workflows-update-csm-manifest).

<a name="workflows-beta-prerelease"></a>
### Workflow: Creating a Beta Pre-release

**Used when:** You would like to release a "beta" version of software, which starts with code on the `develop` branch and is used to do final testing and integration before becoming an official release. Beta releases are created from `release/X.Y.Z` branches branched from `develop`. Last minute fixes, changelog updates, and other versioning operations are the only changes allowed on release branches.

**Diagram**: This workflow is represented by the green circles in the bottom center of the [CSM-specific Workflow Diagram](#workflows-csm-diagram). The steps to create a beta pre-release are shown below.

**Prerequisites**:
1. The develop branch is available and up-to-date in the local repository.
    ```bash
    joe@dev ~/repo (master) $ git checkout develop
    Switched to branch 'develop'
    Your branch is up to date with 'origin/develop'.
    joe@dev ~/repo (develop) $ git pull
    Already up to date.
    ```

**Procedure**:
1. Set an environment variable RELEASE_VERSION equal to the release's version. This aids in cutting and pasting the following commands. This example uses
   ```bash
   joe@dev ~/repo (develop) $ export RELEASE_VERSION="1.5.0"
1. Create a release branch with the version you are attempting to release.
    ```bash
    joe@dev ~/repo (develop) $ git flow release start ${RELEASE_VERSION}
    Switched to a new branch 'release/1.5.0'
    
    Summary of actions:
    - A new branch 'release/1.5.0' was created, based on 'develop'
    - You are now on branch 'release/1.5.0'
    
    Follow-up actions:
    - Bump the version number now!
    - Start committing last-minute fixes in preparing your release
    - When done, run:
    
         git flow release finish '1.5.0'
    
    joe@dev ~/repo (release/1.5.0) $ gitversion -showvariable SemVer
    1.5.0-beta.1
    ```
    Note that GitVersion has taken notice of the release branch's version and updated the computed version with it.
1. Update the `CHANGELOG.md` file by moving the content in the `## [Unreleased]` section to a new header like this:
    ```
    ## [1.5.0] - 2022-07-28
    ```
    At this point, the unreleased section should still be at the top of the file and it should be empty.
1. Update the links at the bottom of the `CHANGELOG.md` file to point to the new release diff in GitHub. For example change this:
    ```
    [Unreleased]: https://github.com/Cray-HPE/cray-product-catalog/compare/1.4.23...HEAD
    
    [1.4.23]: https://github.com/Cray-HPE/cray-product-catalog/compare/1.4.22...1.4.23
    ```
    to this:
    ```
    [Unreleased]: https://github.com/Cray-HPE/cray-product-catalog/compare/1.5.0...HEAD

    [1.5.0]: https://github.com/Cray-HPE/cray-product-catalog/compare/1.4.23...1.5.0
    
    [1.4.23]: https://github.com/Cray-HPE/cray-product-catalog/compare/1.4.22...1.4.23
    ```
1. Commit the changes to the `CHANGELOG.md` file and include any other versioning changes necessary for the repository. In general, most if not all of these versioning changes can be automated in the _Create Release_ workflow for the repository. The changelog is an exception. Push the release branch to the remote repository.
    ```bash
    joe@dev ~/repo (release/1.5.0) $ git add CHANGELOG.md && git commit -m "Prepare release v${RELEASE_VERSION}" && git flow release publish ${RELEASE_VERSION}
    ```
1. Create a GitHub pre-release by tagging the latest commit on the branch with the value of the `gitversion` output.
    ```bash
    joe@dev ~/repo (develop) $ git tag v$(gitversion -showvariable SemVer) && git push origin v$(gitversion -showvariable SemVer)
    Total 0 (delta 0), reused 0 (delta 0), pack-reused 0
    To github.com:Cray-HPE/cray-product-catalog.git
     * [new tag]         v1.5.0-beta.1 -> v1.5.0-beta.1
    ```
1. As with the [Alpha Pre-release workflow](#workflows-alpha-prerelease), the _Create Release_ GitHub Actions workflow will build the beta artifacts and create a GitHub pre-release based on the tag. Download artifacts and/or review the release information after the workflow has finished with the GitHub CLI or via the GitHub web.
    ```bash
    joe@dev ~/repo (release/1.5.0) $ gh release view v$(gitversion -showvariable SemVer)
    title:	v1.5.0-beta.1
    tag:	v1.5.0-beta.1
    draft:	false
    prerelease:	true
    author:	github-actions[bot]
    created:	2022-02-01T21:05:29Z
    published:	2022-02-01T21:25:10Z
    url:	https://github.com/Cray-HPE/cray-product-catalog/releases/tag/v1.5.0-beta.1
    asset:	artifacts.json
    --
    ```
    ![Beta Pre-release on GitHub Web](https://github.com/Cray-HPE/community/blob/main/contributors/diagrams/beta-prerelease.png)
1. To make this beta pre-release a full production release, follow the [Preparing a Production/Stable Release workflow](#workflows-production-release).
1. To use this beta pre-release in the CSM product, add the release artifacts to the CSM manifest using the [Auto-updating the CSM Manifest with a Release workflow](#workflows-update-csm-manifest).
1. As bugs are found and fixed in the beta pre-release, commit the changes to the release branch. GitVersion will increment the `PreReleaseTag` so that the new beta pre-release is unique (e.g. `1.5.0-beta.2`). Update the changelog as necessary and tag the latest commit on the branch as in step #5. This will create a new pre-release and build new artifacts that can be tested in isolation or added to the CSM manifest for further testing.

<a name="workflows-hotfix-release"></a>
### Workflow: Fixing a Bug in a Production Release (hotfix)

**Used when:** You would like to fix a bug in a production release of software. Hotfixes start from a tag (i.e. production release) that exists on the `master` branch and are used to fix, test, and integrate an issue before becoming a new official production release. The production fix, a changelog update, and other versioning operations are the only changes allowed on hotfix branches. New features generally should not be included in hotfixes.

**Diagram**: This workflow is represented by the red circles in the top right of the [CSM-specific Workflow Diagram](#workflows-csm-diagram). The steps to create a hotfix pre-release are shown below.

**Prerequisites**:
1. The tag corresponding to the faulty production release is available and up-to-date in the local repository.
    ```bash
    joe@dev ~/repo (master) $ git checkout v1.5.0
    Note: switching to 'v1.5.0'.
    ...
    HEAD is now at e318352 Merge pull request #90 from Cray-HPE/release/1.5.0
    ```

**Procedure**:
1. Create a hotfix branch with the version that will contain the fix. Typically this will be a patch version. You can check out from master if the hotfix will address a problem in the most recent production release. Otherwise, you can specify the tag where the hotfix will be based on as in the command below (using tag `v1.5.0`).
    ```bash
    joe@dev ~/repo (master) $ git flow hotfix start 1.5.1 v1.5.0
    Switched to a new branch 'hotfix/1.5.1'
    
    Summary of actions:
    - A new branch 'hotfix/1.5.1' was created, based on 'v1.5.0'
    - You are now on branch 'hotfix/1.5.1'
    
    Follow-up actions:
    - Bump the version number now!
    - Start committing your hot fixes
    ```
1. Fix the bug and update the changelog per the [Keep a Changelog](#keep-a-changelog) guidelines. The changes should be similar to the updates made for a [beta pre-release](#workflows-beta-prerelease), except you will just add the changes to a new section (in this case version 1.5.1) instead of moving changes from an unreleased section. Commit the changes and push the branch to the remote. Note that GitVersion has updated the version once a commit has been made.
    ```bash
    joe@dev ~/repo (hotfix/1.5.1) $ git add -u && git commit -m "..."
    
    joe@dev ~/repo (hotfix/1.5.1) $ git push --set-upstream origin hotfix/1.5.1
    
    joe@dev ~/repo (hotfix/1.5.1) $ gitversion -showvariable SemVer
    1.5.1-hotfix.1
    ```
1. Create a Hotfix pre-release by tagging the latest commit on the branch with the value of the `gitversion` output.
    ```bash
    joe@dev ~/repo (develop) $ git tag v$(gitversion -showvariable SemVer) && git push origin v$(gitversion -showvariable SemVer)
    Total 0 (delta 0), reused 0 (delta 0), pack-reused 0
    To github.com:Cray-HPE/cray-product-catalog.git
     * [new tag]         v1.5.1-hotfix.1 -> v1.5.1-hotfix.1
    ```
1. As with the [Alpha](#workflows-alpha-prerelease) and [Beta](#workflows-beta-prerelease) pre-release workflows, the _Create Release_ GitHub Actions workflow will build the hotfix artifacts and create a GitHub pre-release based on the tag just created. Review the pre-release information after the workflow has finished with the GitHub CLI or via the GitHub web.
    ```bash
    joe@dev ~/repo (hotfix/1.5.1) $ gh release view v$(gitversion -showvariable SemVer)
    title:	v1.5.1-hotfix.1
    tag:	v1.5.1-hotfix.1
    draft:	false
    prerelease:	true
    author:	github-actions[bot]
    created:	2022-02-02T16:56:01Z
    published:	2022-02-02T18:13:28Z
    url:	https://github.com/Cray-HPE/cray-product-catalog/releases/tag/v1.5.1-hotfix.1
    asset:	artifacts.json
    --
    ```
    ![Hotfix Pre-release on GitHub Web](https://github.com/Cray-HPE/community/blob/main/contributors/diagrams/hotfix-prerelease.png)
1. To make this hotfix pre-release a full production release, follow the [Preparing a Production/Stable Release workflow](#workflows-production-release).
1. To use this hotfix pre-release in the CSM product, add the release artifacts to the CSM manifest using the [Auto-updating the CSM Manifest with a Release workflow](#workflows-update-csm-manifest).
1. If further bugs are found in the hotfix pre-release and are fixed, add the changes to the hotfix branch. GitVersion will increment the `PreReleaseTag` so that a new pre-release is unique (e.g. `1.5.1-hotfix.2`). Update the changelog as necessary and tag the latest commit on the branch as in step #3. This will create a new pre-release and build new artifacts that can be tested in isolation or added to the CSM manifest for further testing.

<a name="workflows-production-release"></a>
### Workflow: Preparing a Production/Stable Release

**Used when**: You have a beta or hotfix pre-release that has been adequately vetted to become a production/stable release.

**Diagram**: This workflow is represented by the green or red circles in the [CSM-specific Workflow Diagram](#workflows-csm-diagram) and the processes to create a production release (denoted as blue circles) from them.

**Prerequisites**: This section assumes you have created a [hotfix](#workflows-beta-prerelease) or [release](#workflows-beta-prerelease) branch to prepare for this upcoming production release. The steps below assume that a release branch (a beta pre-release) is being merged to master to create a production release, but the steps are the same for a hotfix branch.

**Procedure**:
1. Check out the release branch. Create a pull request for contributors to review the proposed release. Note that release and hotfix branches merge into `master` as a base.
    ```bash
    joe@dev ~/repo (develop) $ git checkout release/1.5.0
    
    joe@dev ~/repo (release/1.5.0) $ gh pr create --assignee @me --base master --title "Release 1.5.0"
    
    Creating pull request for release/1.5.0 into master in Cray-HPE/cray-product-catalog
    
    ? Body <Received>
    ? What's next? Submit
    https://github.com/Cray-HPE/cray-product-catalog/pull/90
    ```
1. When the PR has been approved, and any bugs have been patched with further beta/hotfix releases and tested, merge the PR to the `master` branch via the web or CLI (if you have permissions).
1. Create a release by tagging the latest commit on the `master` branch, which is the merge commit from the pull request. Since the PR that was merged in the example above was for version `1.5.0`, use `v1.5.0` as the tag. Do NOT use the generated version from GitVersion here, you must specify the version. (gitversion appends a '-rc' pre-release version to this. This may indicate that we have gitversion misconfigured.)
    ```bash
    joe@dev ~/repo (release/1.5.0) $ git checkout master
    ...
    joe@dev ~/repo (master) $ git pull
    ...
    joe@dev ~/repo (master) $ git tag v1.5.0 && git push origin v1.5.0
    Total 0 (delta 0), reused 0 (delta 0), pack-reused 0
    To github.com:Cray-HPE/cray-product-catalog.git
     * [new tag]         v1.5.0 -> v1.5.0
    
    joe@dev ~/repo (master) $ gitversion -showvariable SemVer
    1.5.0
    ```
1. As with the [Alpha](#workflows-alpha-prerelease), [Beta](#workflows-beta-prerelease), and [Hotfix](#workflows-hotfix-prerelease) pre-release workflows, the _Create Release_ GitHub Actions workflow will now build production/stable artifacts and create a GitHub release (not a pre-release!) based on the tag just created. Review the release information after the workflow has finished with the GitHub CLI or via the GitHub web.
    ```bash
    joe@dev ~/repo (master) $ gh release view v$(gitversion -showvariable SemVer)
    title:	v1.5.0
    tag:	v1.5.0
    draft:	false
    prerelease:	false
    author:	github-actions[bot]
    created:	2022-02-01T21:56:10Z
    published:	2022-02-01T22:08:25Z
    url:	https://github.com/Cray-HPE/cray-product-catalog/releases/tag/v1.5.0
    asset:	artifacts.json
    --
    ...
    ```
    ![Production release on GitHub Web](https://github.com/Cray-HPE/community/blob/main/contributors/diagrams/production-release.png)
1. To use this release in the CSM product, add the release artifacts to the CSM manifest using the [Auto-updating the CSM Manifest with a Release workflow](#workflows-update-csm-manifest).

<a name="creating-a-support-branch"></a>
### Workflow: Creating a Support branch

**Used when**: You need to continue adding changes (bugfixes, etc.) to a previously released version of the software. Because the HEAD of master has moved on past the previously released version, you need a new branch. If the master/main branch is still pointing at a version of software that is compatible with the release, then consider [hotfixing](#workflows-hotfix-release) the master/main branch instead.

**Prerequisites**: A previously released version of the software exists on the master/main branch.

**Procedure**:

1. Check out the master/main branch. Ensure that it is up to date.
    ```bash
    joe@dev ~/repo (master) $ git checkout master
    joe@dev ~/repo (master) $ git checkout pull
    ```
1. Create a support branch from tag X.Y.Z. The tag you check out will likely be the highest Z-increment for the X.Y release. For example, if there existed a v2.0.1 tag and a v2.0.2 tag, choose the v2.0.2 tag. The support branch is named support/X.Y. In this example, it would be named v2.0. The reason for this name is that it identifies the branch only down to the MINOR version number because the PATCH version will keep incrementing and there could be many PATCH versions on this branch.
    ```bash
    joe@dev ~/repo (master) $ git checkout <vX.Y.Z> -b support/X.Y
    ```

1. Push the support branch to the remote repository.
    ```bash
    joe@dev ~/repo (master) $ git push support/X.Y
    ```

1. Make changes to the support branch in the same fashion as you would to the master/main branch. 
    1. Create a release branch from the support branch and a resulting pull request to the support branch. See [here](#workflows-production-release).

1. Once the pull request is merged, pull the support/X.Y branch and tag it with the appropriate tag. The tag is what causes a stable artifact to be built. The tag should be one Z-increment higher than the last X.Y.Z tag on this branch. Continuing the earlier example, the new tag would v2.0.3.
    ```bash
    joe@dev ~/repo (master) $ git co support/X.Y
    joe@dev ~/repo (master) $ git pull
    joe@dev ~/repo (master) $ git tag vX.Y.Z && git push vX.Y.Z

1. Further fixes to the support branch will be treated like [hotfixes](#workflows-hotfix-release) with the support branch being used rather than the master/main branch.

**Note:** This fix may need to be manually cherry-picked back to other support branches or to the master branch, if the bug exists on one of those branches.

<a name="workflows-update-csm-manifest"></a>
### Workflow: Auto-updating the CSM Manifest with a Release

**Used when**: You have created an [alpha](#workflows-alpha-prerelease), [beta](#workflows-beta-prerelease), [hotfix](#workflows-hotfix-release), or [production](#workflows-production-release) release and would like to automate the update of the CSM manifest due to the new release artifacts that were generated.

**Prerequisites**: A GitHub release generated by the _Create Release_ GitHub Actions workflow exists in the repository.

This procedure assumes that the production release tagged with `v1.5.0` is being added to the CSM manifest. A pre-release can be used by specifying the corresponding tag used for that pre-release.

The logic for updating the CSM manifest is embedded within each repository's `update-csm-manifest.yml` workflow file.

**Procedure**:

The _Update CSM Manifest_ GitHub Actions workflow must be manually run for this procedure. It has three inputs:
* `version`: set this to the tag whose release artifacts will be changed to the CSM manifest,
* `csm-branch` (default: `main`): set this to the branch in the [Cray-HPE/csm repository](https://github.com/Cray-HPE/csm) that a pull request should be made to,
* `create-pr-draft` (default: `true`): if set to true, generate a draft pull request.

1. Run the _Update CSM Manifest_ GitHub Actions workflow via the GitHub web or the GitHub CLI.
    1. _via GitHub CLI_:
        1. Run the following command to manually dispatch the workflow with the inputs.
            ```bash
            joe@dev ~/repo (master) $ gh workflow run update-csm-manifest.yml --field version=v1.5.0 --field csm-branch=main --field create-pr-draft=true
            ```
        1. Find the currently running workflow and copy the workflow ID for the run.
            ```bash
            joe@dev ~/repo (master) $ gh run list --workflow=update-csm-manifest.yml
            ```
        1. View the logs of the workflow to find the PR that was created. First view the workflow to find the job, then view the job logs. The grep output will not show until the workflow has generated the pull request in the Cray-HPE/csm repository.
            ```bash
            joe@dev ~/repo (master) $ gh run view <workflow id>
            joe@dev ~/repo (master) $ gh run view --log --job=<job id> | grep "Pull Request Number"
             update-csm-manifest	Generated Pull Request Info	2022-02-01T23:02:48.7007789Z Pull Request Number - 431
            ```
        1. View the pull request.
            ```bash
            joe@dev ~/repo (master) $ gh pr view 431 -R Cray-HPE/csm --web
            Opening github.com/Cray-HPE/csm/pull/431 in your browser.
            ```
    1. _via GitHub web_:
        1. Navigate to the "Actions" tab of the repository and click on the "Update CSM Manifest" workflow in the left sidebar
            ![Update CSM Manifest Workflow on GitHub Web](https://github.com/Cray-HPE/community/blob/main/contributors/diagrams/action-sidebar-update-csm-manifest.png)
        1. Click on the "Run Workflow" dropdown menu on the right side, and fill out the fields. Click the green "Run Workflow" button to begin.
            ![Submit Update CSM Manifest Workflow on GitHub Web](https://github.com/Cray-HPE/community/blob/main/contributors/diagrams/update-csm-manifest-submit.png)
        1. When the web interface refreshes and shows the new workflow run, click on the title to view the jobs and logs. Review the logs to see the diff of the CSM manifest proposed by the pull request, and the pull request number/URL that was created.
            ![View Update CSM Manifest Workflow Logs on GitHub Web](https://github.com/Cray-HPE/community/blob/main/contributors/diagrams/update-csm-manifest-logs.png)
        1. View the pull request in the Cray-HPE/csm repository.
            ![View Update CSM Manifest Workflow Logs on GitHub Web](https://github.com/Cray-HPE/community/blob/main/contributors/diagrams/update-csm-manifest-csm-pr.png)

<a name="workflows-gitflow-merge-backs"></a>
### Workflow: Dealing with git-flow Merge Backs

**Used when**: You recently merged a release or hotfix branch to `master` via a pull request. Now you have to get the changes back to `develop` so future and current development can get in sync. See why this is done with `master` [here](#workflows-csm-gitflow-differences) instead of the way the original git-flow workflow does this.

**Prerequisites**: A pull request has recently successfully been merged to the `master` branch.

**Procedure**:

1. Navigate to the pull requests for the repository in the GitHub web. If the _Gitflow Merge Back_ GitHub Actions workflow ran successfully, a "chore" pull request should be in the list with the `gitflow-maintenance` label.
    ![View Gitflow Merge Back PR list on GitHub Web](https://github.com/Cray-HPE/community/blob/main/contributors/diagrams/gitflow-merge-back-pr-list.png)
1. Click on the pull request title and view the pull request. This should be a rather straightforward pull request and will be assigned to whomever merged the pull request to `master`.
    ![View Gitflow Merge Back PR Detail on GitHub Web](https://github.com/Cray-HPE/community/blob/main/contributors/diagrams/gitflow-merge-back-pr-detail.png)
1. Merge the pull request when the merge requirements have been met. If your repository is set to automerge pull requests, this will be done for you. Any feature branches should now rebase on the `develop` branch to stay in sync.
    ```bash
    joe@dev ~/repo (master) $ git checkout develop
    
    joe@dev ~/repo (develop) $ gitversion -showvariable SemVer
    1.5.0-alpha.166
    
    joe@dev ~/repo (develop) $ git pull
    remote: Enumerating objects: 1, done.
    remote: Counting objects: 100% (1/1), done.
    remote: Total 1 (delta 0), reused 0 (delta 0), pack-reused 0
    Unpacking objects: 100% (1/1), 686 bytes | 686.00 KiB/s, done.
    From github.com:Cray-HPE/cray-product-catalog
       f930cec..5175f8f  develop    -> origin/develop
    Updating f930cec..5175f8f
    Fast-forward
     CHANGELOG.md | 6 +++++-
     1 file changed, 5 insertions(+), 1 deletion(-)
    
    joe@dev ~/repo (develop) $ gitversion -showvariable SemVer
    1.6.0-alpha.1
    ```
    Note the version change on the `develop` branch once the pull request has been merged and the changes are pulled to the local branch. Since the `develop` branch defaults to minor version increment, the merge back has brought in the 1.5.0 release, so the develop branch now has incremented the minor version.