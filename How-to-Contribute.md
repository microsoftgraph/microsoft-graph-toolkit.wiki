# Contributing to Microsoft Graph Toolkit

There are many ways to contribute to the Microsoft Graph Toolkit project: logging bugs, submitting pull requests, reporting issues, and creating suggestions.

After cloning and building the repo, check out the issues list. Issues labeled [help wanted](https://github.com/microsoftgraph/microsoft-graph-toolkit/issues?q=is%3Aopen+is%3Aissue+label%3A%22help+wanted%22) are good issues to submit a PR for. Issues labeled [good first issue](https://github.com/microsoftgraph/microsoft-graph-toolkit/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22) are great candidates to pick up if you are in the code for the first time. If you are contributing significant changes, please discuss with the assignee of the issue first before starting to work on the issue.

## Prerequisites
In order to download necessary tools, clone the repository, and install dependencies via yarn you need network access.

You'll need the following tools:

* [Git](https://git-scm.com/)
* [Node.JS](https://nodejs.org/en/)
* [yarn](https://yarnpkg.com/)
* [VS Code](https://code.visualstudio.com/) (or your favorite code editor)

Install and build all of the dependencies using npm or your favorite package manager:

```bash
npm install
```
or
```bash
yarn
```

## Build and Run 

If you want to understand how the Microsoft Graph Toolkit works or want to debug an issue, you'll want to get the source, build it, and run the tool locally.

### Getting the source

If you do not have contributing access to the repository, you will need to first fork the repository so you can make a pull request. Then, clone your fork locally:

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

### Build
Go into the root of the project and install all dependencies:

```bash
cd microsoft-graph-toolkit
yarn
yarn build
```

### Scripts
**To start the project**
1. Simply run `yarn start`
2. Navigate to http://localhost:3000/
3. Update `index.html` in the root directory for desired HTML page

**To run storybook**
1. `yarn storybook:dev`
2. `yarn storybook`

### Debugging

[TODO] Debugging with VS Code

### Linting

### Prettier

### LitElement







