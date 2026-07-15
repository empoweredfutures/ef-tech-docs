# Contributing

This page explains how to set up your local environment, pick up work, create a
branch, open a pull request, and review changes.

## Projects

See [Projects](./projects.md) for a list and summary of current projects being
worked on by the tech committee. You may contribute to one or more projects.

## Planning Work

EF uses Let's Go as the internal task-tracking tool and links it with GitHub
Issues, Projects, and Milestones through the GitHub API. See
[GitHub Issues, Projects, and Milestones](./github-planning.md) for the full
workflow.

Before starting a change:

- Find or create the work item in Let's Go or GitHub, depending on where the
  project lead is planning the work.
- Make sure the Let's Go task is linked to the related GitHub Issue when both
  records exist.
- Confirm the issue has acceptance criteria.
- Assign yourself when you start.
- Add or sync the issue to the relevant GitHub Project.
- Add a milestone if the work belongs to a release, sprint, launch, or project
  phase.
- Ask in the project Slack channel before taking work already assigned to
  someone else.

## Setup Your Local Development Environment

Please see the initial setup guide [here](./edu/local-env-guides.md).

## Editor Config

VSCode is the editor most developers on the team use, so these instructions
assume VSCode.

You are welcome to use another editor, but you will need equivalent formatting,
linting, GitHub, Docker, and GraphQL support.

### Extensions

- [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)

  - Provides a consistent code style for the project
  - Once installed edit your VSCode settings to format on save
  - `settings.json`:

  ```json
  {
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
  ```

- [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

  - Provides additional intelligence to VSCode
  - Can find errors and enforces best practices
  - Some EF repos enforce that your code meet eslint and prettier checks to be committed, please ensure you follow what the linter recommends to you

- [Docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker)

  - You'll need to run a postgres db for both the MP and the TMA. Docker is the easiest way to do that
  - Instructions for installing docker can be found on [docker's official docs](https://docs.docker.com/get-docker/)

- [GraphQL](https://marketplace.visualstudio.com/items?itemName=GraphQL.vscode-graphql)

  - Provides intelligence for graphql queries and mutations

- [TailWindCSS](https://marketplace.visualstudio.com/items?itemName=bradlc.vscode-tailwindcss)

  - Provides auto-complete and linting for css classnames

- [GitHub PR's](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-pull-request-github)
  - Makes it very easy to work with PR's, provides the ability to submit reviews and suggestions from within VSCode

## Interacting with GitHub

### Cloning

Once you have access to a repo, you can clone it locally and start coding.
Cloning can be done with `git clone`, GitHub Desktop, or VSCode.

Most application repos require a `.env` file. You can find shared environment
files in EF Google Drive under:

```text
Shared Drives > Technology & Innovation > Technology & Innovation Shared Space > env
```

After downloading the right environment file, place it in the project root and
rename it to `.env`.

### Branching

EF uses Gitflow. Read [Gitflow Workflow](./gitflow.md) before creating your
branch.

Start routine work from `staging`:

```bash
git switch staging
git pull origin staging
git switch -c feature/123-add-mentor-search
```

Use these branch prefixes:

- `feature/<issue-number>-<short-description>`
- `bugfix/<issue-number>-<short-description>`
- `docs/<short-description>`
- `hotfix/<issue-number>-<short-description>`

Never commit directly to `prod` or `staging`.

When you are ready to push your code, use:

```bash
git push origin feature/123-add-mentor-search
```

### Making a PR

When your branch is ready, open a pull request on GitHub.

Pull request targets:

- Feature, bugfix, and routine docs branches target `staging`.
- Production updates target `prod` from `staging`.
- Hotfix branches target `prod`.

Your pull request should include:

- A summary of what changed.
- A linked issue, such as `Closes #123`.
- Screenshots or recordings for UI changes.
- Testing notes.
- Any dependencies, follow-up work, or known limitations.

Use draft pull requests for work that is not ready for review yet. Once the
pull request is ready, request reviewers and move the issue to `In Review` on
the GitHub Project.

### Merging a PR

If your branch is out of date or has conflicts, update it from the target
branch and resolve conflicts carefully.

For routine work, the target branch is usually `staging`:

```bash
git switch staging
git pull origin staging
git switch feature/123-add-mentor-search
git merge staging
```

Pay close attention when resolving conflicts because it is possible to overwrite
or undo a teammate's work.

Default merge expectations:

- The pull request has the required approvals.
- Required checks pass.
- The pull request is linked to an issue when applicable.
- The issue status is updated after merge.
- Squash and merge is preferred unless the repo maintainers choose a different
  strategy.

### Reviewing a PR

Please help us progress with development by reviewing pull requests from other
team members. Generally, we aim to have at least two people look over a PR and
provide feedback and/or approval before merging.

It is essential for everyone to review teammates' pull requests. Reviews often
pile up for team leads, so this is a shared responsibility.

To review an open PR:

- Go to the GitHub repository and select the Pull Requests tab.
- Select a PR that needs more reviewers.
- Read the linked issue and acceptance criteria.
- Check out the PR's branch and install and run the application.
- Test if the PR meets the ticket's expectations for functionality and design.
- Look into the code changes. Is it well implemented, understandable, and good
  quality code? See Google's guide on
  [what to look for in a review](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
  for inspiration.

After your inspection, provide feedback in the PR by leaving comments. If you
find bugs, inconsistencies, problems, or implementation concerns, describe your
findings clearly. When you are satisfied with the implementation, approve the PR
through GitHub's review functionality.
