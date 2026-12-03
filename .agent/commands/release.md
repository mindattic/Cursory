---
description: "Build this repo's Release version and deploy it to <Release folder>\<repo> (R:\Apps\<repo>), the one local copy of each app; \"/release all\" does every app, \"/release dry run\" only prints. Putting things online is /publish."
argument-hint: "[all] [dry run] [run] [android]"
allowed-tools: Read, Bash, PowerShell
---

Global MindAttic command: the one local deploy (MAT-T550). Every app has one deployed copy, its Release build, flat
in `<Release folder>\<repo>\` (chosen at setup: `%MINDATTIC_RELEASE%`, else `ReleaseFolder` in
`%LOCALAPPDATA%\MindAttic\Setup\setup.json`, else `<Temp folder>\Apps`; `R:\Apps\<repo>\` on this rig). There is
no Debug copy: Debug runs from the repo (the run menu's `2) Run Debug` builds it and runs it from the repo's `bin`
folder, or opens a Unity/Unreal project in its editor). Online releases (websites, mods) are `/publish`, not this.

Run `MindAttic.Agency\shared\release-app.ps1` (else `mindattic-agent-standard\shared\release-app.ps1`) with
`powershell -NoProfile -ExecutionPolicy Bypass -File <path> ...`, mapping the arguments:

| Typed | Runs |
|---|---|
| `/release` | `release-app.ps1` (this repo; add `-Repo <name>` when the shell isn't inside it) |
| `/release all` | `release-app.ps1 -All` (every deployable repo in `docs\workspace-repos.json`) |
| `/release dry run` | add `-DryRun`: print what would be built and where, build nothing |
| `/release android` | add `-Android`: a Unity repo's Android APK with `play.bat` (Android.Emulator.Suite's device menu) instead of the Windows player |
| `/release run` | after a successful release, start it: `run.ps1 -RunRelease` (or `-Redeploy -RunRelease` in one go) |

What it does: a repo whose `run.ps1` uses the shared run menu is deployed by its own `run.ps1 -Redeploy`, so the
repo's override block applies; anything else goes through `deploy-lib.ps1`'s `Publish-AppConfig`. Either way the
Release build goes to a staging folder first, then replaces the build files in `<Temp folder>\Apps\<repo>\` while
the state the app keeps there (`DataProtection-Keys`, `Run`, `Installer`, logs, settings, the repo's `Keep` list)
is left alone, and `.publish.json` records the commit and time. Report the closing table as printed.

Never run the generated `run.bat`, or `run.ps1` with no switch: both open a numbered menu and wait for a key.

## Always

- Never force-push, skip hooks, or bypass a failing build to "just get it deployed."
- Surface whatever the script prints; don't summarize away a failure.
- A repo with nothing to build (a library, a mod, a docs repo) comes back `skipped`: say so, don't invent a build.
