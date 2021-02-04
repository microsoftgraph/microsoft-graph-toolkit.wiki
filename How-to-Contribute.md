# Contributing to Microsoft Graph Toolkit

There are many ways to contribute to the Microsoft Graph Toolkit project: logging bugs, submitting pull requests, reporting issues, and creating suggestions.

After cloning and building the repo, check out the issues list. Issues labeled [help wanted](https://github.com/microsoftgraph/microsoft-graph-toolkit/issues?q=is%3Aopen+is%3Aissue+label%3A%22help+wanted%22) are good issues to submit a PR for. Issues labeled [good first issue](https://github.com/microsoftgraph/microsoft-graph-toolkit/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22) are great candidates to pick up if you are in the code for the first time. If you are contributing significant changes, please discuss with the assignee of the issue first before starting to work on the issue.


## Start by forking the repo

If you do not have contributing access to the repository, you will need to first fork the repository so you can make a pull request.

Once you've forked the repo, clone your fork locally:

```bash
git clone https://github.com/<<<your-github-account>>>/microsoft-graph-toolkit.git
```

Occasionally you will want to merge changes in the upstream repository (the official code repo) with your fork.

```bash
cd microsoft-graph-toolkit
git checkout main
git pull https://github.com/microsoftgraph/microsoft-graph-toolkit.git main
```

Manage any merge conflicts, commit them, and then push them to your fork.

### Getting the source (contributors)

If you have contributor permissions to the repository, you can create a branch in the main repository so that you can make a pull request. Clone the main repo locally and create a new branch following the `<github-username>/<branch-name>`:

```bash
git clone https://github.com/microsoftgraph/microsoft-graph-toolkit.git
cd microsoft-graph-toolkit
git checkout -b nmetulev/my-branch
```

Occasionally you will want to merge changes in the upstream repository (the official code repo) with your fork.

```bash
cd microsoft-graph-toolkit
git fetch
git merge origin/main
```

Manage any merge conflicts, commit them, and then push them to a remote branch.

```bash
git push -u origin nmetulev/my-branch
```




<!-- ### Linting

### Prettier

### LitElement -->







