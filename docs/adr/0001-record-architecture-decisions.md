# ADR-0001: Record architecture decisions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context
The project has design choices that are not obvious from reading the code alone, such as why the API and the client are separate packages, why stock is handled the way it is, and how the app is deployed. The repository had no record of these choices. The root folder holds several short notes (`ARCHITECTURE.md`, `DEPLOY.md`, `CLAUDE.md`), but none of them records the reasons behind a decision.

## Decision
We record architecture decisions as numbered Markdown files in `docs/adr/`, using the template in [template.md](template.md). Each file is short and states its status and its alternatives.

## Alternatives Considered
### Alternative 1: Keep the notes in the root README and the root architecture file
- **Pros**: One place to look. No new folder.
- **Cons**: Decisions get mixed with setup steps. No status or history per decision.
- **Why not**: The root notes are for orientation. Decisions need their own files so that they can be superseded one at a time. (inferred)

### Alternative 2: Use a wiki outside the repository
- **Pros**: Easy to edit in a browser.
- **Cons**: Not reviewed with code changes. Can drift from the code.
- **Why not**: The repository does not say. (inferred) The docs-as-code rules keep docs in the same repository as the code.

## Consequences
### Positive
- Each decision has one file, a status and a place in the index.
- New decisions can be reviewed in the same pull request as the code.

### Negative
- Authors must write a new file for each decision. Small changes will not justify one.

### Risks
- Records may not be written for changes that are made in a hurry. The docs-as-code rules in [docs/README.md](../README.md) ask for them.
