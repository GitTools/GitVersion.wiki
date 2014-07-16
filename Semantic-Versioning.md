For the official Semantic Version docs head to [semver.org](http://semver.org), this is a quick guide for people  getting started and how SemVer is used in GitVersion.

## Why SemVer
Quick reason is to solve two problems, Version Lock and Version promiscuity. To explain these things lets imagine the scenario where I am building an app which authenticates with facebook (v1.0.0) and twitter (v1.0.0). Both the facebook and twitter libraries use a json library (v1.0.0).

Version lock is when we rely on absolute versions, both **FacebookApi** and **TwitterApi** rely on _v1.0.0_ of **JsonLibrary**. **JsonLibrary** _v1.1_ comes out and **FacebookApi** decides to upgrade. If our dependency management relies on exact versions we cannot upgrade our application to use **FacebookApi** because **TwitterApi** references _v1.0.0_. The only way we can upgrade is if **TwitterApi** also upgrades to _v1.0_ of **JsonLibrary**.

Version Promiscuity is the opposite problem, **JsonLibrary** releases _v1.1_ with some breaking changes then we will just upgrade an **TwitterApi** will break unexpectedly.

SemVer introduces conventions about breaking changes into our version numbers so we can safely upgrade dependencies without fear of unexpected breaking changes while still allowing us to upgrade downstream libraries to get new features and bug fixes.

## SemVer in GitVersion
GitVersion makes it easy to follow semantic versioning in your library by automatically calculating the next semantic version which your library/application is likely to use. In GitFlow the develop branch will bump the *minor* when master is tagged, while GitHubFlow will bump the *patch*. 

Because one side does not always fit all, GitVersion provides many [Variables](https://github.com/Particular/GitVersion/wiki/Variables) for you to use which contain different variations of the version. For example SemVer will be in the format {major}.{minor}.{patch}-{tag}, but FullSemVer will also include build metadata: {major}.{minor}.{patch}-{tag}+{buildmetadata}

To learn more about the conventions have a look at the examples for [GitFlow](https://github.com/Particular/GitVersion/wiki/GitFlowExamples) and [GitHubFlow](https://github.com/Particular/GitVersion/wiki/GitHubFlowExamples)