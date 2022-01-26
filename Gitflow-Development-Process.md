# Introduction

Cray System Management (CSM) includes many individual components (e.g. microservices) that are released independently and rolled up into an overall CSM release through a [manifest](https://github.com/Cray-HPE/csm). CSM releases are long-lived, having a support window of many years. Therefore, individual CSM components need a development and release process that allows for new features to be added without interfering with support of previous component releases that are in use on customer systems.

In CSM release 1.2.x and previous, CSM components were managed through a Github organization-wide set of CSM versioned release branches in each repository (`release/csm-1.0`, etc). These monolith branches required all components to release new versions for a new version of the overall CSM release. While this made it simpler to gather artifacts into CSM release-specific buckets, creating new versions of CSM components even if they have no changes is antithetical to [semantic versioning](https://semver.org), which is the _de facto_ versioning standard for CSM components and APIs. The "bumping" of versions required a non-trivial amount of developer time for no realizable gain in software functionality.

## Component-specific Development and Release

To address the ability to support field releases as well as retain new feature velocity, CSM Technical Leadership has approved the practice of allowing CSM components to govern their own development and release workflows independent of overall CSM releases. This will allow CSM developers to maintain autonomy on a component-by-component (or repo-by-repo) basis. With CSM's manifest-driven approach, components are now able to release per their semantic differences (only) and include new component releases as determined by need.

## Opt-in Workflow: git-flow

After reviewing several development workflows, [git-flow](https://nvie.com/posts/a-successful-git-branching-model/) appears to be a model that works well for CSM components. As CSM is open source software, it also makes sense to pursue a well-known workflow that contributors can educate themselves on through a public body of knowledge. git-flow has been in use since 2010 and is mature in its use, understanding, and supporting tools.

While some repositories may benefit from transitioning to a git-flow model, each component should be evaluated for git-flow's usefulness to the development and release of the component. If git-flow is a good match, this document provides a guide for CSM contributors to work through  transitioning to and using git-flow for development, release, and support of components.

# Developer Guide

## Tools to install