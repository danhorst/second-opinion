## Why

Two merge commits on main made the release history nonlinear.

## What Changes

Require linear history on GitHub and in the release checks. Preserve published tag objects.

## Capabilities

### Modified Capabilities
- `release-process` checks main for merge commits.

## Non-goals

Changing reviewer behavior, retagging releases or requiring squash for every PR.
