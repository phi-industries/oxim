# Oxim

Oxim is a TypeScript image-optimization plugin for Vite and other modern web tooling. The repository is a pnpm workspace managed locally through the Vite+ `vp` CLI. Read [CONTRIBUTING.md](./CONTRIBUTING.md) for contributor expectations, AI-use guidance, and pull request instructions.

## Commands

Run commands from the repository root:

```sh
vp install
vp run build
vp run ready
```

Build the packages before running `vp run ready`. The `ready` script runs `vp check`, workspace tests, and workspace builds. For focused work, run the affected package's tests, for example:

```sh
vp run @oxim/core#test
vp run @oxim/utils#test
```

To work on the documentation site:

```sh
vp run @oxim/docs#dev
```

Use Vite+ commands for installing dependencies and running project tasks. Avoid invoking underlying package scripts through a different package manager.

## Repository map

```text
apps/
  docs/             Documentation site
  vite/             Vite plugin (@oxim/vite)
packages/
  core/             Image processing and format-specific compression (@oxim/core)
  utils/            Shared helpers (@oxim/utils)
playgrounds/
  vite/             Vite example app
scripts/
  tegami.ts         Release configuration
.tegami/            Pending and replayed release notes
```

The Vite plugin uses `@oxim/core` and `@oxim/utils`. Keep responsibilities in the appropriate package and follow existing package boundaries when changing code.

## Implementation conventions

- Follow the nearby implementation and existing helpers before introducing a new pattern or abstraction.
- Use TypeScript with the repository's existing Effect conventions. Preserve useful types and handle failures explicitly rather than hiding them with casts or silent fallbacks.
- Keep changes focused on the request. Avoid speculative options, unrelated refactors, and generated output changes.
- Keep public package entrypoints and `package.json` exports consistent when changing an API. Consider compatibility for existing consumers.
- Match the configured formatting: two-space indentation, single quotes, no semicolons, sorted imports, and a 100-character print width.
- Add comments only when they explain a constraint or decision that is not clear from the code.
- Update relevant user-facing documentation when behavior or configuration changes.

## Tests and checks

Tests for `@oxim/core` and `@oxim/utils` live in each package's `tests/` directory. Add or update a focused test for behavior changes, especially a regression test for a bug fix. Prefer testing observable behavior over implementation details.

Before considering a change complete:

1. Build the packages with `vp run build`.
2. Run `vp run ready`.
3. Review the final diff for unrelated changes and generated files.

CI checks formatting, linting, types, builds, and tests; tests run on Linux, Windows, and macOS. Report any checks that could not be run.
