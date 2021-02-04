# Welcome

Welcome to the Microsoft Graph Toolkit Wiki. These pages are primarily intended for those who wish to contribute to the project by submitting bug reports, suggesting new features, building extensions, commenting on new ideas, or even by submitting pull requests.

Please refer to the sidebar (on the right) for details on Contributing.

If you are looking for more information on using Microsoft Graph Toolkit, please visit our [Documentation](https://aka.ms/mgt-docs) and [Component Playground](https://mgt.dev)!

## Contributing to Microsoft Graph Toolkit

There are many ways to contribute to the Microsoft Graph Toolkit project: logging bugs, submitting pull requests, reporting issues, and creating suggestions.

After cloning and building the repo, check out the issues list. Issues labeled [help wanted](https://github.com/microsoftgraph/microsoft-graph-toolkit/issues?q=is%3Aopen+is%3Aissue+label%3A%22help+wanted%22) are good issues to submit a PR for. Issues labeled [good first issue](https://github.com/microsoftgraph/microsoft-graph-toolkit/issues?q=is%3Aopen+is%3Aissue+label%3A%22good+first+issue%22) are great candidates to pick up if you are in the code for the first time. If you are contributing significant changes, please discuss with the assignee of the issue first before starting to work on the issue.

Keep reading to get setup for contributing code to the Microsoft Graph Toolkit!

* [Setup the development environment](#Setup-the-development-environment)
* [Clone and build the project](#Clone-and-build-the-project)
* [Developing](#Developing)

For more advanced topic, see the nav bar on the right.

## Setup the development environment

Before cloning the repository, make sure you've installed the following prerequisites

### Required (in this order)

1. [Git (latest version)](https://git-scm.com/)

1. [Node.JS](https://nodejs.org)

    If planing to work on the *@microsoft/mgt-sharepoint* or *@microsoft/mgt-spfx* packages, please use `nodejs v10`.

    Otherwise, you should be able to use `nodejs v12` or `nodejs v14`.

1. [yarn](https://yarnpkg.com/)

  in your favorite shell, run `npm install -g yarn`

### Recommended
* [VS Code](https://code.visualstudio.com/) (or your favorite code editor)

    We also recommend to install the [workplace recommended extensions](https://github.com/microsoftgraph/microsoft-graph-toolkit/blob/main/.vscode/extensions.json) once you've opened the cloned project in vscode.


## Clone and build the project

1. Clone the repository and navigate to the project root.

    ```bash
    > git clone https://github.com/microsoftgraph/microsoft-graph-toolkit

    > cd microsoft-graph-toolkit
    ```

1. Install all dependencies

    ```bash
    > yarn
    ```

1. Build the project

    ```bash
    > yarn build
    ```

> **NOTE** it will take few minutes to install all dependencies and build the project

## Developing

There are several ways to "run" the project and test your changes. All have pros and cons and you might find using a combination of these as you are developing and testing changes.

### 1. `yarn start`

```bash
> yarn start
``` 

The main start script will spin up a basic web server and open the browser pointing to the *index.html* in the root of the repo. This script also will start up the typescript compiler in watch mode which will reload the page as you are changing the code.

While you can use *index.html* while developing, please **DO NOT** commit changes to this file in your PR as this would make the file unusable for everyone. Because of this, we recommend using the `start:storybook` script and writing stories that you can use for testing and commit alongside your PR.

### 2. `yarn start:storybook` (RECOMMENDED)

```bash
> yarn start:storybook
```

This script will launch storybook, the local version of mgt.dev. It will also watch for any changes to the source files and reload the story as you are working. See [Storybook](./Storybook.md) for how to use storybook for development.

### 3. Running samples

The repository also contains several samples in the samples folder that make it easier to developer and test specific features. For example, the *react-app* sample is useful when working on the `@microsoft/mgt-react` package.

Each samples contains a readme with instructions on how to run it. In most cases, you will be able to navigate to the folder and run `start`. For example:

```bash
> cd ./samples/react-app

> yarn start
```