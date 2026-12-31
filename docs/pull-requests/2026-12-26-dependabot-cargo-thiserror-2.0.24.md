<!--
  Title: Miniforge App Foundation
  Author: Christopher Lester (christopher@miniforge.ai)
  Copyright 2025-2026 Christopher Lester. Licensed under Apache 2.0.
-->

# chore(deps) Remove unused thiserror

## Overview

This branch starts from main. It removes thiserror from the workspace and the data plane.

## Motivation

Dependabot proposed an upgrade to thiserror 2. Cargo reports that the data plane never uses this dependency. The provider already uses strings for errors. No other crate in the workspace declares thiserror.

## Changes in Detail

Remove both declarations. Cargo drops thiserror and thiserror-impl from the lock file. The Rust API, response bodies and fixtures stay the same.

## Testing Plan

Check the locked dependency graph for both packages. Run the pre-commit hook to check formatting, Clippy, router behavior, Rust contracts and Clojure fixtures.

## Deployment Plan

No migration. The next build uses the smaller dependency graph.

## Related Issues/PRs

[Dependency review #11](https://github.com/miniforge-ai/miniforge-app-foundation/pull/11)

## Checklist

- [x] Search all workspace sources and manifests for callers.
- [x] Check that no other package changed version.
