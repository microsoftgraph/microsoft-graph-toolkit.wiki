# Welcome

Welcome to the Microsoft Graph Toolkit Wiki. These pages are primarily intended for those who wish to contribute to the project by submitting bug reports, suggesting new features, building extensions, commenting on new ideas, or even by submitting pull requests. We love community contributions so please do get involved.

Please refer to the sidebar (on the right) for details on Contributing.

If you are looking for more information on using Microsoft Graph Toolkit, please visit our [Documentation](https://aka.ms/mgt-docs) and [Component Playground](https://mgt.dev)!

## Code of Conduct

This project has adopted the [Microsoft Open Source Code of Conduct](https://opensource.microsoft.com/codeofconduct/). For more information see the [Code of Conduct FAQ](https://opensource.microsoft.com/codeofconduct/faq/) or contact [opencode@microsoft.com](mailto:opencode@microsoft.com) with any additional questions or comments.

## Contributing to Microsoft Graph Toolkit

If you are not sure how you can contribute to the toolkit, start with our issues. Issues labeled [help wanted](https://github.com/microsoftgraph/microsoft-graph-toolkit/issues?q=is%3Aopen+is%3Aissue+label%3A%22help+wanted%22) are good issues to submit a PR for. Issues labeled [good first issue](https://github.com/microsoftgraph/microsoft-graph-toolkit/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22) are great candidates to pick up if you are in the code for the first time. If you are contributing significant changes, please discuss with the assignee of the issue first before starting to work on the issue.

Once you are ready to do your first contribution, follow these steps to get setup for contributing code to the Microsoft Graph Toolkit!

- [Setup the development environment](#Setup-the-development-environment)
- [Clone and build the project](#Clone-and-build-the-project)
- [Develop](#Developing)
- [Git workflow](#Git-workflow)
- [Submitting a pull request and participating in code review](#Submitting-a-pull-request-and-participating-in-code-review)
- [Quality assurance for new features](#Quality-assurance-for-new-features)

For more advanced topic, see the nav bar on the right.

If you have a really big idea, it would be best to raise an issue to discuss the idea before jumping straight to writing code.

## Setup the development environment

Before cloning the repository, make sure you've installed the following prerequisites

### Required (in this order)

1. [Git (latest version)](https://git-scm.com/)

1. [Node.js](https://nodejs.org) (`Node.js 18` is supported)

1. [yarn](https://yarnpkg.com/) is used as a package manager, to ensure this works run `corepack enable`

### Recommended

- [VS Code](https://code.visualstudio.com/) (or your favorite code editor)

  We also recommend to install the [workplace recommended extensions](https://github.com/microsoftgraph/microsoft-graph-toolkit/blob/main/.vscode/extensions.json) once you've opened the cloned project in vscode.

## Clone and build the project

1. Clone the repository and navigate to the project root.

   ```bash
   git clone https://github.com/microsoftgraph/microsoft-graph-toolkit

   cd microsoft-graph-toolkit
   ```

1. Install all dependencies

   ```bash
   yarn
   ```

1. Build the project

   ```bash
   yarn build
   ```

> **NOTE** it will take few minutes to install all dependencies and build the project

## Developing

There are several ways to "run" the project and test your changes. All have pros and cons and you might find using a combination of these as you are developing and testing changes.

### 1. `yarn start`

```bash
yarn start
```

The main start script will spin up a basic web server and open the browser pointing to the _index.html_ in the root of the repo. This script will also start up the typescript compiler in watch mode which will reload the page as you are changing the code.

You can use _index.html_ while developing and this is, for most scenarios, the fastest way to see your changes. However, please **DO NOT** commit any changes to this file unless you've already discussed this with the maintainers. We'd like to keep the _index.html_ file simple and clean which makes it easier to use for debugging.

### 2. `yarn start:storybook`

```bash
> yarn start:storybook
```

This script will launch storybook, the local version of mgt.dev. It will also watch for any changes to the source files and reload the story as you are working. See [Storybook](./Storybook) for how to use storybook for development.

### 3. Running samples

The repository also contains one in-depth sample that makes it easier to developer and test specific features. The _react-contoso_ sample is useful when building components and ensuring full compatibility with the `@microsoft/mgt-react` package.

```bash
cd ./samples/react-contoso
yarn start
```

## Git workflow

The Microsoft Graph Toolkit uses the [GitHub flow](https://guides.github.com/introduction/flow/) where most development happens directly on the `main` branch. The `main` branch should always be in a healthy state which is ready for release. In general, you will use the `main` branch as the base for your Pull Requests unless a maintainer has specified a different branch.

If your change is complex, please clean up the branch history before submitting a pull request.
You can use [git rebase](https://docs.microsoft.com/en-us/azure/devops/repos/git/rebase#squash-local-commits) to group your changes into a small number of commits which we can review one at a time.

When completing a pull request, we will generally squash your changes into a single commit. Please let us know if your pull request needs to be merged as separate commits.

## Submitting a pull request and participating in code review

Writing a good description for your pull request is crucial to help reviewers and future maintainers understand your change. Make sure to complete the pull request template to avoid delays. More detail is better.

- [Link the issue you're addressing in the pull request](https://github.com/blog/957-introducing-issue-mentions). Each pull request must be linked to an issue.
- Describe _why_ the change is being made and _why_ you've chosen a particular solution.
- Describe any manual testing you performed to validate your change.
- Ensure the appropriate [documentation](./Documentation) has been added and linked to the Pull Request
- Write [stories](./Storybook#writing-stories) to demonstrate and help test your changes. The stories will be part of [mgt.dev](https://mgt.dev)

Please submit one pull request per issue. Large pull requests which have unrelated changes can be difficult to review.

After submitting a pull request, core members of the project will review your code.

Often, multiple iterations will be needed to responding to feedback from reviewers.

## Quality assurance for new features

When submitting a new Pull Request, we will be looking for the following items and may ask you to complete them before we can do a full review:

1. Run `yarn build` locally to make sure the build will not fail and any autogenerated code has been committed
1. Write [stories](./Storybook#writing-stories) to demonstrate and help test your changes. Verify your changes have not broken any existing stories
1. Test your feature in at least two browsers (Edge + 1 non-Chromium based browser)
1. Ensure the code is properly documented following the [jsdoc](https://www.typescriptlang.org/docs/handbook/jsdoc-supported-types.html) syntax. We expect all public APIs to be fully documented
1. Update the [documentation](./Documentation) when necessary and link a documentation PR
1. Follow the [accessibility guidance](https://developer.mozilla.org/en-US/docs/Web/Accessibility) for web development, and please refer to our specific [accessibility guidance for component work](./Accessibility-in-components.md)
1. If introducing breaking changes, make sure to document those and describe why they are necessary. Keep in mind, any breaking changes will delay your feature until the next major release.
1. Use [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/) to describe your changes. The git history on this project is used to automate release generation including version increments and updating the changelog.
