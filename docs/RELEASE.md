---
layer: release
status: living
---
# Cursory — Release charter

> The one finish line this repo is working toward. Every open ticket in this repo sits under one of the epics
> below, and every epic is part of the milestone. Work that does not fit is out of scope until this milestone is
> reached (owner, 2026-11-27, MAT-T319).

## 1. What this is
Cursory is the browser version (Blazor Server, SignalR, Aether.Physics2D) of the wordless co-op cursor puzzle:
every player's cursor shares one world, and heavy blocks, shapes and circuits move only when players pull together.

## 2. The milestone: none — archive candidate {#milestone}
- **Milestone:** none. This repo is **Out of scope**.
- **Canonical version:** [Unity.Cursory](https://github.com/mindattic/Unity.Cursory) is the maintained Cursory.
  It ports all 14 levels one for one, carries the v1.0.0 status, is the first example game of the Unity.Multiplayer
  kit, and is where the recent design work landed (the physical rope tether UC-T33, the tether camera UC-T34). Its
  finish line is in Unity.Cursory's `docs/RELEASE.md` (MS-34).
- **Published means:** not shipped. The Azure App Service target is stopped and Azure is decommissioned
  (2026-11-26). The last build is the one flat Release copy in `<Release folder>\Cursory\` (`Cursory.Blazor.exe`).
- **The natural stopping point:** it has been reached. The web prototype proved the mechanic and seeded the Unity
  port; further work here would maintain a second copy of the same game.

## 3. Done when (acceptance checks)
No checks: there is no milestone. The owner decides whether to archive the GitHub repo (recommended).

## 4. Epics, in priority order
None. No open tickets remain.

## 5. Out of scope (not before this milestone)
Everything in this repo. A new request for Cursory is filed in Unity.Cursory, or `proposed` here and never
approved automatically.
- More tests, cleanup, README refreshes and bughunts for the web stack — the game is maintained in Unity.
- Reviving the Azure deploy — Azure is gone; local SQL/R: only.

## 6. Current verified state
- 14 engine-backed levels, three renderers (Canvas2D, Three.js, Babylon.js), cookie sign-in, votes and whistles
  (README). Last bug fixes: CUR-T31 to CUR-T34 (c59b5ce).
- Shared run menu adopted (a05c145, MAT-T306); its one deploy is the flat Release build in `<Release folder>\Cursory` (`/release`).
- Unity.Cursory's `Tests/Core.Tests` already cover the rules the remaining web test tickets asked for (votes via
  Unity.Multiplayer's votes kit, goals, circuit, grab geometry, solvability), so nothing was re-filed there.

## 7. Decision record
- 2026-11-27 — charter drafted from README/BIBLE/docs/tickets (CUR-T36); Unity.Cursory chosen as canonical.
  Legion vote: **Approve**, plurality quorum, 5 of 5 answering voters (4 providers had no API key); no dissent.
- Triage: 12 open → done 1 (CUR-T35), duplicate 0, wont-do 11 (CUR-T4–T9, T13–T15, T30), kept 0.
