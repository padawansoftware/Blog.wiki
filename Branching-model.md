# Repository

Here is a description of the repository details.

## Branches

Repository has 3 branches. Each one has a purpose in the development of the project:

* **master**: Is the **stable branch**. It contains the last release of the project. This branch must only contain stable code and not code in development state.

* **preproduction**: Is a **pre-stable branch**. It contains the next release of the project. This branch is used as validation purposes before release the code to master. It should contain only stable code, but may not in any states.

* **development**: Is an **unestable branch**. It contains the latest changes coded, but not yet included in a new release.

## Labels

In order to tag correctly all the PRs, here is a list of labels defined:

* **feature**: The PR implements a new functionality.
* **fixture**: The PR fixes a bug in the code.

# Code flow

In order to ilustrate the flow of the code in the repository here is an schema:

<p align="center">
  <img src="./images/branching-model/code-flow.svg">
</p>

1. New code is created in a new branch, in a repository fork.
2. Code from the fork branch is added to *development branch* via Pull Request. In this branch, it can be tested along with other PRs and checked for errors.
3. When the PR is validated free of errors, it is merged to *preprodution branch*, where is again tested along with other PRs.
4. If it is correct, the code is finally merged to *master branch* and released to production.

# Development guide

This guide defines the steps that must be followed regarding to branching managing during development.

In order not to mess up the master repository with multiple branches, pushing new branches to the repository is not permitted. If you want to contribute follow these steps:

1. Create a fork of the repository in your account.
2. Create a new branch starting from master and include your code there.
3. Open a new Pull Request with your changes that points to development branch.
   * Pull request must be tagged correctly acording to the [labels defined](#labels).
   * Pull request must be squashed in one unique commit.