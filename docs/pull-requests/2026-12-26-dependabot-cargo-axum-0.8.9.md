<!--
  Title: Miniforge App Foundation
  Author: Christopher Lester (christopher@miniforge.ai)
  Copyright 2025-2026 Christopher Lester. Licensed under Apache 2.0.
-->

# chore(deps) Move the data plane to axum 0.8

## Overview

This branch targets main. It upgrades axum to 0.8.9 and keeps the five HTTP routes and their response bodies stable.

## Motivation

The old route pattern made axum panic when an application built its router. No endpoint could serve a request.

## Changes in Detail

The router now registers `/v1/snapshots/{snapshot_id}` with the new capture syntax. The provider and error response helper come first, then the handlers, then the router that uses them.

The public `build_router` function returns an axum 0.8 Router. Rust consumers that combine this router with another one must use the same axum series. The wire contract stays at v1.

## Testing Plan

Run the seven router tests, the workspace tests and the Clojure fixtures. The new test checks that the router decodes a snapshot ID exactly once. The lookup test also checks the returned ID and the error message for a missing ID.

## Deployment Plan

Update consumers that use axum directly before combining routers. Clients can keep their existing URLs and JSON formats.

## Related Issues/PRs

[Dependency update #12](https://github.com/miniforge-ai/miniforge-app-foundation/pull/12)

## Checklist

- [x] Reproduce the panic before the fix.
- [x] Check the static routes and the lookup by ID.
