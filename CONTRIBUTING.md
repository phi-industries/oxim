# Contributing to Oxim

Thanks for your interest in contributing to Oxim! This guide explains how to set up the project locally and run its checks.

## Using AI

AI tools are welcome as assistants for exploring the codebase, investigating errors, brainstorming approaches, or drafting code and tests. They can speed up your work, but their output is only a suggestion; you remain responsible for the contribution.

### Write your PR yourself

**Do not have AI write your PR description for you.** Maintainers rely on it to understand your work, so explain the problem, your approach, trade-offs, and test results in your own words. You may use AI to proofread or clarify a draft, but verify every claim and make sure the final description reflects what you actually did and believe. Apply the same care to issue reports and review replies.

### Understand and verify changes

Before submitting AI-assisted work:

- Read through the changes and make sure you can explain how they work and why they are appropriate.
- Check assumptions against the existing code and project conventions; don't rely on an AI response as evidence that a behavior or API exists.
- Review generated tests to ensure they exercise the intended behavior, and run the relevant checks yourself.
- Revise or remove output that is incorrect, unnecessary, or broader than the issue requires.

You are accountable for the final code and should be prepared to discuss your implementation and trade-offs with reviewers.

## Development setup

### Install Vite+

Install the global Vite+ CLI (`vp`), which manages Node.js and the package manager for you. Follow the [Vite+ installation guide](https://viteplus.dev/guide/), or use the installer for your platform:

### Clone and install

```sh
git clone https://github.com/phi-industries/oxim.git
cd oxim
vp install
```

### Build packages and run checks

From the repository root, build the packages first, then run the full checks:

```sh
vp run build
vp run ready
```

`vp run ready` runs the project checks, tests across the workspace, and package builds. You can also start the documentation site while working on it:

```sh
vp run @oxim/docs#dev
```

## Repository layout

- `apps/vite` — Vite plugin
- `packages/core` — image optimization core
- `packages/utils` — shared utilities
- `apps/docs` — documentation site
- `playgrounds` — example integrations

## Submitting a pull request

For a substantial feature or a change that affects public behavior, open an issue first to discuss the problem and proposed approach with the maintainers. This helps confirm the change fits Oxim before you invest time implementing it. Small fixes and documentation improvements can usually go straight to a pull request.

### Commit and PR title conventions

Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages and PR titles. Format them as `<type>(<optional-scope>): <description>`, for example:

```text
feat(vite): add AVIF output support
fix(core): preserve image metadata
docs: clarify development setup
```

Use `!` after the type or scope for a breaking change, and include a `BREAKING CHANGE:` footer when more detail is needed.

Before opening a PR:

- Keep the change focused, and include or update tests and documentation where appropriate.
- Build the packages and run the project checks from the repository root:

  ```sh
  vp run build
  vp run ready
  ```

- In the description, explain the problem and solution in your own words, note relevant design choices, and report the checks you ran.
- Link any related issue; use a closing keyword such as `Closes #123` when the PR resolves it.

Be responsive to review feedback and update the PR until the change is ready to merge.
