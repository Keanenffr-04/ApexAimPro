# Contributing to ApexAim Pro

ApexAim Pro is developed with a careful, beginner-friendly workflow. These
rules apply to the user, Claude and anyone contributing to the repository.

## Before making changes

1. Read `AGENTS.md`.
2. Read `README.md`, `CHANGELOG.md`, `BACKLOG.md` and `HANDOVER.md`.
3. Check the current branch and working tree.
4. Inspect the existing code and the callers, tests and configuration affected.
5. Explain the proposed changes and wait for explicit user approval.

## Version scope

- Each software version may contain at most two small features.
- Agree on the version scope before implementation.
- Put additional ideas in `BACKLOG.md`.
- Documentation-only preparation does not count as a software feature.
- Do not silently expand an approved scope.

## Branch strategy

- `main`: stable, approved releases.
- `develop`: active integration branch.
- `feature/<short-description>`: individual application features.
- `fix/<short-description>`: individual bug fixes.
- `docs/<short-description>`: documentation-only work.

Create feature and documentation branches from `develop`, unless the user
explicitly approves a different base.

Use pull requests to review changes before merging into `develop` or `main`.

## Git approval rules

Never perform any of the following without explicit user approval:

- Commit.
- Push.
- Merge or squash and merge.
- Publish or release.
- Delete a branch or rewrite shared history.

Explain each proposed Git operation in plain language before asking for
approval. Do not treat approval to edit files as approval to commit or push.

## Code quality

- Prefer the smallest complete solution.
- Reuse existing code and built-in .NET functionality.
- Avoid unnecessary abstractions, frameworks and dependencies.
- Fix root causes rather than hiding symptoms.
- Preserve validation, error handling and data safety.
- Add focused automated tests for non-trivial logic.
- Keep the Core project independent of WPF.
- Do not add speculative features for future use.

## Testing and verification

Before proposing a commit:

1. Build the affected projects.
2. Run relevant automated tests.
3. Report the actual results.
4. Identify anything not tested.
5. Provide manual verification steps where appropriate.

Never claim a test passed unless it was actually run and passed.

## User guidance

The user is a beginner programmer.

- Provide exact Windows PowerShell commands.
- Explain where to run commands and what they do.
- Work one step at a time.
- Include verification commands and explain expected output.
- Avoid requiring VS Code.
- Do not make destructive changes without explaining the risk and obtaining
  approval.

## Account handovers

GitHub is the single source of truth.

- Keep `HANDOVER.md` current.
- Do not have two Claude accounts edit the same branch simultaneously.
- Before handing over, ensure the current state and uncommitted changes are
  clearly documented.
- The next account must inspect the repository rather than assume the handover
  describes the latest state.

## Project safety boundary

ApexAim Pro is a standalone aim trainer. It must not interact with live games.
Game injection, memory manipulation, recoil automation, aim assistance,
triggerbots, wallhacks, anti-cheat bypasses and live-game input automation are
out of scope.
