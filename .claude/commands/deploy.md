---
description: Retired (MAT-T550) - use /release to build and deploy an app locally, /publish to put a website or mod online.
argument-hint: "(retired: see /release and /publish)"
allowed-tools: Read, Bash, PowerShell
---

`/deploy` is retired (MAT-T550). Tell the user in one line, then do what they meant: building and deploying this
repo's app on this machine is `/release` (the global command; for Cursory it runs `run.ps1 -Redeploy`, one flat
Release copy in `<Release folder>\Cursory\`, with the same arguments). The old Azure App Service deploy is gone with
Azure (2026-11-26); there is nothing to `/publish` online.
