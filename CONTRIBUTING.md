# Contributing to Formula 1 – Azure Data Engineering

## Git Branching Strategy

This project follows the GitHub Flow branching strategy.

### Main Branch

The `main` branch contains the stable version of the project.

All changes are developed and tested on separate branches.
Changes are merged into `main` through pull requests after review.

### Branch Naming Convention

All working branches follow the naming convention below.

`<type>/f1-<task-number>-<short-description>`

Branch names must use lowercase letters and hyphens
to separate words in the description.

| Type | Purpose |
|------|---------|
| feature | New functionality |
| fix | Bug fixes |
| docs | Documentation updates |
| chore | Configuration and maintenance |
| test | Automated tests |

#### Examples

- `feature/f1-020-bronze-ingestion`
- `fix/f1-030-duplicate-drivers`
- `docs/f1-004-branching-strategy`
- `chore/f1-006-gitignore`
- `test/f1-040-data-quality`

### Commit Message Convention

This project follows the Conventional Commits specification.

#### Format

`<type>: <description>`

`<type>(<scope>): <description>`

The scope is optional and identifies the affected
component or area of the project.

#### Commit Types

| Type | Purpose |
|------|---------|
| feat | New functionality |
| fix | Bug fixes |
| docs | Documentation changes |
| refactor | Code restructuring without changing behaviour |
| test | Adding or updating tests |
| chore | Maintenance and configuration |
| ci | CI/CD configuration |
| perf | Performance improvements |

#### Guidelines

- Write commit messages in English.
- Use the imperative mood.
- Start the description with a lowercase letter.
- Do not end the subject line with a period.
- Keep commit messages clear and concise.
- Each commit should represent one logical change.

#### Examples

- `feat(silver): add data quality checks`
- `fix: prevent duplicate driver records`
- `docs: update the project architecture diagram`
- `test: add unit tests for data ingestion`

### Pull Request Workflow

All changes must be submitted through pull requests
before being merged into the main branch.

#### Development Process

1. Define the acceptance criteria in Backlog and convert
   the draft into a GitHub Issue.
2. Move the issue to Ready once all dependencies are
   resolved, then to In Progress when work begins.
3. Update the local `main` branch and create a dedicated
   working branch from it.
4. Implement and validate the changes.
5. Review the local changes and stage the intended files.
6. Review the staged changes and create a commit.
7. Push the working branch to GitHub.
8. Open a pull request targeting the main branch.
9. Link the pull request to the corresponding GitHub Issue.
10. Move the issue to In Review.

#### Pull Request Requirements

Each pull request should include:

- A clear and descriptive title.
- A summary of the changes.
- The reason for the changes.
- A reference to the related GitHub Issue.
- A description of the validation performed.

#### Issue Linking

Use GitHub closing keywords in the pull request
description to automatically close the related issue
when the pull request is merged into the default branch.

Example:

`Closes #123`

### Code Review and Merge

All pull requests must be reviewed before being merged into `main`.

#### Review Checklist

- Verify that the changes meet the acceptance criteria.
- Check code readability and naming conventions.
- Verify business logic and data quality rules.
- Check for potential performance issues.
- Verify that repeated execution does not produce unintended duplicates.
- Ensure that no credentials or sensitive information are exposed.
- Verify that applicable tests and checks pass.
- Review documentation and formatting.

For individual development, perform a self-review using
the Files changed tab before merging.

#### Merge Strategy

This project uses the Squash and merge strategy.

Each pull request should represent one logical change
and result in a single commit on the `main` branch.

The squash commit message must follow the Conventional
Commits specification.

### Branch Cleanup

After successfully merging a pull request:

1. Verify that the changes are available on `main`.
2. Verify that the related issue is closed and marked as Done.
3. Delete the remote working branch if it still exists.
4. Switch to the local `main` branch.
5. Pull the latest changes from the remote repository.
6. Verify that no additional local work needs to be preserved.
7. Delete the local working branch.

New working branches must be created from the updated
`main` branch.