# ApexAim Pro - Development Handover

This file is the handover point for future development sessions and Claude
accounts. GitHub is the single source of truth.

## Project identity

- Project: ApexAim Pro
- Repository: https://github.com/Keanenffr-04/ApexAimPro
- Platform: Windows desktop
- Language: C#
- Framework: .NET 10
- UI direction: WPF
- Current stage: Project setup and documentation
- Current planned version: 0.1.0
- Release status: Not released

## Current version plan

Version 0.1.0 is planned to contain exactly two features:

1. Static Target Trainer.
2. Session History.

The scope has been discussed, but implementation must not begin until the
user explicitly approves the implementation plan.

### Static Target Trainer - proposed behaviour

- Standalone 1000 x 600 device-independent-pixel training area.
- One circular target visible at a time.
- Target diameter: 60 pixels.
- Session duration: 30 seconds.
- Target must remain fully inside the training area.
- A hit removes the target and immediately creates the next target.
- A miss inside the training area counts as a miss; the target remains.
- Clicks outside the training area do nothing.
- Escape cancels the session.
- Cancelled sessions are not saved.
- Clicks at or after the session end are ignored.
- A hit is registered when the click is within or on the target radius.
- Accuracy is hits divided by total hits and misses, multiplied by 100.
- Zero clicks produces 0% accuracy.
- Average time-to-hit is null/not applicable when there are no hits.
- Time-to-hit is measured from target placement to the successful click.
- Display rounded values, but retain unrounded values internally.

Known timing limitation:
- Timing begins at target placement, not measured display latency.
- If this limitation is documented in code, use:
  `shortcut: measured from target placement, not display latency, upgrade only if lab-grade timing is ever needed`

### Session History - proposed behaviour

- Save completed sessions locally.
- Do not save cancelled sessions.
- Storage location:
  `%AppData%\ApexAimPro\sessions.json`
- Store UTC date/time, hits, misses and average time-to-hit.
- Store a schema version.
- Derive accuracy from hits and misses.
- Write safely using a temporary file before replacing the stored file.
- If the history file is corrupt, preserve it with a timestamped `.corrupt`
  filename and notify the user.
- If saving fails, show the session results and warn the user without crashing.
- Display saved sessions newest first.
- No history deletion feature in 0.1.0.

Known storage limitation:
- Whole-file JSON storage is acceptable initially.
- If documented in code, use:
  `shortcut: whole-file JSON, upgrade if history grows past a few thousand sessions`

## Proposed architecture

- `ApexAimPro.App`: WPF desktop application.
- `ApexAimPro.Core`: plain C# project containing training and storage logic.
- `ApexAimPro.Tests`: automated tests for Core.
- Keep Core independent of WPF.
- Prefer built-in .NET functionality.
- Use xUnit for automated tests if confirmed during implementation planning.
- Avoid unnecessary frameworks and dependencies.

The final solution structure has not yet been created. Verify the repository
before creating it.

## Development environment verified

On the user's Windows 11 PC:

- Git: 2.56.0.windows.4
- .NET SDK: 10.0.404
- WPF project templates: available
- Windows PowerShell: 5.1

The local repository was cloned to:
`C:\Users\keane\Downloads\ApexAimPro`

## Git status and branches

The following remote branches were verified on 2026-12-08:

- `main`
- `develop`
- `docs/add-ponytail-guidelines`

A local branch was created:
- `docs/project-foundation`

The local documentation branch was created from `develop`.
The documentation foundation was committed as 406fa09 (docs: add ApexAim Pro project foundation) and pushed to origin/docs/project-foundation. A pull request into develop is open and awaiting review and merge.

Before continuing, run `git status` and `git branch -a` to verify the
actual state. Do not assume this handover is newer than the repository.

## Important working rules

1. Read `AGENTS.md`, `README.md`, `CHANGELOG.md`, `BACKLOG.md` and this file
   before continuing development.
2. GitHub is the single source of truth.
3. Maximum two small features per software version.
4. Propose scope and wait for explicit user approval before implementation.
5. Put extra ideas in `BACKLOG.md`.
6. Never commit, push, merge, publish or release without explicit approval.
7. Explain Git commands and their effects to the beginner user.
8. Give exact, copy-and-paste Windows PowerShell instructions.
9. Verify changes and tests before proposing a commit.
10. Never have two Claude accounts edit the same branch simultaneously.
11. Update this handover when meaningful project state changes.
12. Do not claim that work has been completed unless it has been verified.

## Immediate next steps

1. Finish and review the documentation foundation.
2. Verify all five new documentation files.
3. Ask for approval before committing or pushing documentation.
4. After documentation is safely merged into `develop`, prepare the
   application solution and project structure.
5. Present the detailed 0.1.0 implementation plan and wait for approval.
6. Implement and test only the approved features.

## Safety boundary

ApexAim Pro is a legitimate standalone training application. It must never
read from, modify, inject into, automate or otherwise interact with a live
game or anti-cheat system.
