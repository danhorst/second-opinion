## ADDED Requirements

### Requirement: Linear main history
Main SHALL accept only linear history. Release preparation and publication SHALL reject shallow repositories and merge commits reachable from fetched main.

#### Scenario: Merge commit in history
- **WHEN** a merge is an ancestor of main despite the GitHub rule
- **THEN** both release gates fail even if the tip has a single parent

#### Scenario: Shallow checkout
- **WHEN** history is incomplete in a shallow repository
- **THEN** both gates require a full checkout
