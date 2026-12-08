# ApexAim Pro - Development Handover

This file is the handover point for future development sessions and Claude accounts. GitHub is the single source of truth.

## Project identity

- Project: ApexAim Pro
- Repository: https://github.com/Keanenffr-04/ApexAimPro
- Platform: Windows 11 desktop
- Language: C#
- Framework: .NET 10
- UI: Windows Presentation Foundation (WPF)
- Current stage: Application foundation
- Current planned version: 0.1.0
- Release status: Not released
- Active development branch: `develop`

ApexAim Pro is a standalone desktop aim-training application. It must not interact with live games or anti-cheat systems.

## Current project status

The initial WPF application shell has been created.

Completed and verified:
- Created the .NET 10 solution.
- Created the WPF application project.
- Created the Core class library.
- Created the xUnit test project.
- Added project references from App to Core and Tests to Core.
- Created the initial dark charcoal interface with orange accents.
- Added ApexAim Pro branding.
- Added sidebar navigation.
- Added placeholder destinations for Dashboard, Training, Session History and Settings.
- Confirmed that the application launches.
- Confirmed that the solution builds successfully with zero build errors.

Important limitations:
- Sidebar destinations are currently visual placeholders; navigation functionality has not been implemented.
- The Static Target Trainer has not been implemented.
- Session History and JSON storage have not been implemented.
- No meaningful automated tests have been added yet.
- The latest test run discovered zero tests. This does not mean the application functionality has passed automated tests.
- Application foundation was committed locally as `5ef6d55`.
- The feature branch `feature/application-foundation` was pushed to GitHub.
- The pull request into `develop` was successfully squash-merged.
- The resulting `develop` commit is `e553f88`.
- The local `develop` branch was synchronised with `origin/develop`.
- PR #5, containing the v0.1.0 handover update, was successfully squash-merged into `develop` on 2026-12-08. The resulting commit was `47d1993`.

## Current version plan

Version 0.1.0 is planned to contain exactly two features:

1. Static Target Trainer.
2. Session History.

The application shell is foundation work, not a third feature.

The user explicitly approved the v0.1.0 implementation plan and its specifications on 2026-12-08. Pre-implementation verification was subsequently authorised and completed. Implementation has NOT started. A separate explicit approval is still required before implementation begins.

### Static Target Trainer - proposed behaviour

- Standalone 1000 x 600 device-independent-pixel training area.
- One circular target visible at a time.
- Target diameter: 60 pixels.
- Session duration: 30 seconds.
- Target must remain fully inside the training area.
- Target centre must remain within the valid bounds.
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
- Results should include hits, misses, accuracy and average time-to-hit.
- Results should offer Play Again, View History and Main Menu actions.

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
- If the history file is corrupt, preserve it with a timestamped `.corrupt` filename and notify the user.
- If saving fails, show the session results and warn the user without crashing.
- Display saved sessions newest first.
- Display local date/time, hits, misses, accuracy and average time-to-hit.
- Provide an empty state when no history exists.
- No history deletion feature in 0.1.0.

Known storage limitation:
- Whole-file JSON storage is acceptable initially.
- If documented in code, use:
  `shortcut: whole-file JSON, upgrade if history grows past a few thousand sessions`

## Current solution structure

The solution has been created:

```text
ApexAimPro/
├── src/
│   ├── ApexAimPro.App/
│   │   └── WPF desktop application
│   └── ApexAimPro.Core/
│       └── Core application logic
├── tests/
│   └── ApexAimPro.Tests/
│       └── xUnit tests
├── ApexAimPro.slnx
├── AGENTS.md
├── BACKLOG.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── HANDOVER.md
└── README.md
```

Architecture decisions:
- `ApexAimPro.App`: WPF desktop application.
- `ApexAimPro.Core`: plain C# project containing training and storage logic.
- `ApexAimPro.Tests`: automated tests for Core.
- Keep Core independent of WPF.
- Prefer built-in .NET functionality.
- Use xUnit for automated tests.
- Avoid unnecessary frameworks and dependencies.
- WPF is the chosen starting point for the initial 2D trainer. Do not introduce a game engine unless measured performance demonstrates a need.

## Application shell

The main window is implemented in:

`src\ApexAimPro.App\MainWindow.xaml`

The shell currently includes:
- Dark charcoal styling.
- Orange accent colours.
- ApexAim Pro branding.
- Sidebar with Dashboard, Training, Session History and Settings.
- Static dashboard content and placeholder cards.

The shell is visual foundation work only. Do not mistake placeholder screens for completed features.

## Development environment verified

On the user's Windows 11 PC:

- Git: 2.56.0.windows.4
- .NET SDK: 10.0.404
- WPF project templates: available
- Windows PowerShell: 5.1
- Local repository:
  `C:\Users\keane\Downloads\ApexAimPro`

The solution was built using:

```powershell
dotnet build .\ApexAimPro.slnx
```

The application was launched using:

```powershell
dotnet run --project .\src\ApexAimPro.App\ApexAimPro.App.csproj
```

Tests can be run using:

```powershell
dotnet test .\ApexAimPro.slnx
```

At the current foundation stage, the test project contains no meaningful tests. Add tests alongside the actual functionality.

## Git status and branches

Repository:
`https://github.com/Keanenffr-04/ApexAimPro.git`

Branch strategy:
- `main`: stable approved releases.
- `develop`: active development and integration.
- `feature/<name>`: feature work.
- `fix/<name>`: bug fixes.
- `docs/<name>`: documentation work.

Documentation foundation:
- `docs/project-foundation` was used for the initial documentation work.
- Commit `406fa09`: `docs: add ApexAim Pro project foundation`
- Commit `c93c91d`: `docs: update project handover status`
- Pull request into `develop` was merged.
- Merge commit on `develop`: `a5bf563`
- The local `develop` branch was updated from `origin/develop`.

Application foundation:
- Original implementation branch: `feature/application-foundation`
- Local implementation commit: `5ef6d55`
- Commit message: `feat: establish ApexAim Pro application foundation`
- The feature branch was pushed to GitHub.
- The pull request into `develop` was successfully squash-merged.
- Resulting `develop` commit: `e553f88`
- Local `develop` was updated using `git pull --ff-only origin develop`.
- PR #6, correcting the v0.1.0 development handover, was successfully squash-merged into `develop` on 2026-12-08. The resulting commit is `95f5ea5`.
- The latest verified `develop` commit after PR #6 is `95f5ea5` (`docs: correct v0.1.0 development handover`).
- The local `develop` branch was synchronised with `origin/develop`; its working tree was clean before this documentation-only update began.

Before continuing, run these commands to verify the actual repository state:

```powershell
git status
git branch -a
git log -5 --oneline --decorate
```

Do not assume this handover is newer than the repository. If the actual Git state differs, investigate before proceeding.

## Important working rules

1. Read `AGENTS.md`, `README.md`, `CHANGELOG.md`, `BACKLOG.md` and this file before continuing development.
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
13. Preserve existing project decisions unless the user explicitly approves a change.
14. Keep changes small and avoid unrequested features or dependencies.

## Pre-implementation verification

The following checks were completed on 2026-12-08 before implementation:

- Confirmed the working branch was `develop` and the working tree was clean.
- Confirmed the latest commit was `2f70e10`.
- Confirmed the solution contains the WPF App, Core and xUnit Tests projects.
- Confirmed `.NET SDK 10.0.404` is installed.
- Ran `dotnet build .\ApexAimPro.slnx`; all three projects built successfully with zero errors.
- Ran `dotnet test .\ApexAimPro.slnx --no-build`; zero tests were discovered because no meaningful test files currently exist. This is a coverage limitation, not a successful functional test run.
- Reviewed AGENTS.md, README.md, CHANGELOG.md and BACKLOG.md.
- Confirmed the approved v0.1.0 scope remains exactly two features.
- No feature implementation was started during verification.

## Immediate next steps

1. Complete review of this documentation-only handover correction and confirm that only `HANDOVER.md` changed.
2. Obtain explicit approval before committing the documentation correction.
3. Obtain explicit approval before pushing the documentation branch.
4. Open and review the pull request into `develop`, checking its target branch and changed files.
5. Obtain explicit approval before merging the documentation pull request.
6. After the correction is merged, synchronise local `develop` with `origin/develop` and verify a clean working tree.
7. Prepare the approved v0.1.0 implementation only after separate, explicit user approval to begin implementation.
8. Keep v0.1.0 limited to Static Target Trainer and Session History, add meaningful automated tests, and verify the build before proposing any implementation commit.

## Safety boundary

ApexAim Pro is a legitimate standalone training application.

It must never read from, modify, inject into, automate or otherwise interact with a live game or anti-cheat system. All training activities must take place independently inside ApexAim Pro.
