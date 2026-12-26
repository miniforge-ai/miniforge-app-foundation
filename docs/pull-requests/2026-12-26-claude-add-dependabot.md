<!--
  Title: Miniforge App Foundation
  Author: Christopher Lester (christopher@miniforge.ai)
  Copyright 2025-2026 Christopher Lester. Licensed under Apache 2.0.
-->

# ci: Dependabot checks actions, crates and the standards submodule monthly

## Overview

Adds `.github/dependabot.yml`. Once a month Dependabot checks three
things for new versions: the GitHub Actions in CI, the Cargo crates and
the `standards/miniforge` submodule. It opens pull requests for them.

## Motivation

The actions were last moved by hand, in #6 and #7. The crates and the
submodule pin have no update path at all.

## Changes in Detail

- `github-actions` for `/`: monthly, every action in one group, so a
  month's action bumps arrive as one pull request. Dependabot keeps each
  reference's form, so `setup-clojure` stays pinned to a commit, with its
  version comment updated.
- `cargo` for `/`: the workspace root, which holds `Cargo.lock` for all
  three crates. Monthly, at most 3 open pull requests.
- `gitsubmodule` for `/`: the `standards/miniforge` pin. Monthly, at
  most 3 open pull requests.
- The file carries the Apache-2.0 header, as `CLAUDE.md` asks of every
  file.

## Testing Plan

1. The file validates against the SchemaStore Dependabot v2 schema.
2. The pre-commit hook ran on this commit: cargo fmt, clippy and tests,
   and the Clojure binding tests.
3. After merge, Insights > Dependency graph > Dependabot lists the three
   entries and their last check.

Expected red on some Dependabot pull requests: a major release of
`axum`, `thiserror` or `tower` changes its API. Clippy or the tests
then fail until someone updates the code, and CI catches that before
merge.

## Deployment Plan

Merge. Dependabot reads the file from the default branch. CI needs no
secrets, so Dependabot's pull requests run the same checks as anyone
else's.

## Related Issues/PRs

- #6 moved the actions to their Node.js 24 releases by hand, and #7
  pinned `setup-clojure` to the 13.8.0 commit.
- The same file is being added to the organization's other
  repositories, one pull request each.

## Checklist

- [x] Add `.github/dependabot.yml`
- [x] Add this PR doc
