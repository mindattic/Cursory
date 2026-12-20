---
codex: 1
project: Cursory
code: CUR
layer: stories
status: living
updated: 2026-10-03
---
<!-- GENERATED from MindAttic.Tickets/data/Tickets.db by `tickets db render`. Do not edit: this file is rewritten from the database; change stories and tickets with the tickets CLI. -->

# Cursory — User Stories
> ✅ done (shipped & tested) · 🟡 partial · ⬜ planned. Every ✅ cites its verifying test.
> Test tokens are NUnit method names in `Cursory.Tests/`.

## Epic A — Membership & access
- **CUR-US-A1 ✅** As an operator, I can seed the two predetermined accounts so players can sign in
  without a signup flow. *Given the seed config, When the host boots, Then the accounts exist and
  authenticate, idempotently across restarts.* *(verified by `SeedUser_creates_account_on_first_call`,
  `SeedUser_is_idempotent_on_unchanged_config`.)*
- **CUR-US-A2 ✅** As an operator, I can rotate the seed password / normalise username case and have
  stored records migrate on the next boot. *(verified by `SeedUser_migrates_a_rotated_password`,
  `SeedUser_normalises_existing_username_case`, `SetAllPasswords_forces_every_account_and_is_idempotent`.)*
- **CUR-US-A3 ✅** As a player, I can sign in with my username case-insensitively, and a seeded
  weak password is accepted while a new account's must be strong. *(verified by
  `Authenticate_is_case_insensitive_on_username`, `Authenticate_succeeds_with_seeded_password_that_violates_policy`,
  `CreateUser_rejects_weak_password`, `CreateUser_accepts_strong_password`.)*
- **CUR-US-A4 ✅** As the system, I lock an account after repeated failures and never leak whether a
  username exists. *(verified by `Lockout_triggers_after_ten_failures_and_blocks_correct_password`,
  `Authenticate_returns_null_on_wrong_password`, `Authenticate_returns_null_on_unknown_user`.)*
- **CUR-US-A5 ✅** As the system, I reject open-redirect return URLs after login. *(verified by
  `IsLocalUrl_filters_open_redirect_attempts`.)*
- **CUR-US-A6 ✅** As the host, I refuse a blank users-file path up front instead of failing deep in
  the first save. *(verified by `Constructor_rejects_empty_path`.)*

## Epic B — Drag & cooperative physics
- **CUR-US-B1 ✅** As a player, I grab a body on its edge so where I grab decides its torque.
  *Given a click off-centre, When I grab, Then the anchor snaps to the nearest perimeter point (and
  clamps to the body if the click is outside).* *(verified by `Grab_anchors_at_nearest_edge`,
  `Grab_clamps_anchor_to_body`.)*
- **CUR-US-B2 ✅** As a player, I can drag a light block solo, but a heavy block won't budge for one
  cursor. *(verified by `Single_cursor_moves_light_block`, `Single_cursor_cannot_move_heavy_block`.)*
- **CUR-US-B3 ✅** As two players, we break a heavy block's friction by pulling together, and our
  pulls cancel when we pull opposite ways. *(verified by `Two_cursors_together_move_heavy_block`,
  `Opposing_cursors_cancel`.)*
- **CUR-US-B4 ✅** As two players on opposite corners, we form a couple that rotates the body to
  thread it through a gap. *(verified by `Offset_opposing_cursors_rotate_block`.)*
- **CUR-US-B5 ✅** As a player, my reported pull reads in mass-units against the body's printed Mass,
  capped at one grab's ceiling, and releasing stops driving the body. *(verified by
  `Grab_reports_pull_in_mass_units`, `Detach_removes_cursor_force`.)*
- **CUR-US-B6 ✅** As a player, my cursor is leashed within the max tether length of its anchor.
  *(verified by `Tethered_cursor_is_leashed_to_max_length`.)*
- **CUR-US-B7 ✅** As a player, I can grab and drag a compound shape on the edge of its nearest piece.
  *(verified by `Shape_grab_anchors_on_edge_and_light_shape_moves`.)*
- **CUR-US-B8 ✅** As a player, I can turn on the segmented tether and spin a body by orbiting/
  swinging behind it so the rope catches its corners. *(verified by
  `Segmented_tether_wrap_spins_the_body`, `Segmented_tether_catches_a_corner_behind_the_body`.)*
- **CUR-US-B9 ✅** As a player, I can toggle cursor-vs-wall collision: on, my cursor is nudged out of
  a wall; off, it passes through freely. *(verified by `Cursor_is_nudged_out_of_a_wall_when_collision_on`,
  `Cursor_passes_through_walls_when_collision_off`.)*

## Epic C — The room loop (levels, votes, robustness)
- **CUR-US-C1 ✅** As the room, I ship 14 engine-backed levels that each seed and step without
  throwing. *(verified by `LevelCount_is_fourteen`, `Every_level_seeds_and_steps`.)*
- **CUR-US-C2 ✅** As the team, every block level is solvable by two cooperating cursors, and the
  rotation/thread shape levels are at least provably movable toward the goal. *(verified by
  `Block_level_is_solvable_by_two_cursors`, `Shape_level_body_is_movable`.)*
- **CUR-US-C3 ✅** As a player, I can start a reset / level-switch vote that needs a 2/3 quorum;
  solo it resolves at once, a two-player room needs both, and it early-rejects when quorum is
  unreachable. *(verified by `Solo_room_reset_vote_passes_immediately`,
  `Two_voter_reset_needs_both_to_pass`, `Vote_rejected_when_quorum_unreachable`.)*
- **CUR-US-C4 ✅** As the room, a passed level-switch moves the current level and queues a geometry
  rebroadcast + level announcement; no-op and out-of-range targets are rejected. *(verified by
  `Level_switch_vote_moves_current_level`, `Level_vote_for_current_level_is_rejected`,
  `Out_of_range_level_vote_is_rejected`.)*
- **CUR-US-C5 ✅** As the system, static geometry rides its own channel, NaN input is dropped, and
  silent cursors are evicted. *(verified by `GeometryMessage_includes_default_level_label`,
  `NaN_input_is_dropped`, `EvictStaleCursors_drops_silent_cursors`.)*

## Epic D — Electronics (Level 14)
- **CUR-US-D1 ✅** As two players, we light the bulb by dragging wire ends onto terminals to form a
  closed series loop battery+ → resistor → bulb → battery−. *(verified by
  `Bulb_lights_on_complete_series_loop`.)*
- **CUR-US-D2 ✅** As the system, an open loop or a bypassed resistor keeps the bulb dark. *(verified
  by `Bulb_stays_dark_with_a_gap_in_the_loop`, `Bulb_stays_dark_when_resistor_is_bypassed`.)*

## Epic E — Realtime presence & feel (UI)
- **CUR-US-E1 🟡** As a player, I see every other player's cursor render and interpolate in real
  time, pan the world, and read the minimap. *Exercised by hand + the `GameLoopService`/`RoomHub`
  broadcast path; no automated browser assertion in `dotnet test`.*
- **CUR-US-E2 🟡** As a player, clicking empty space fires a whistle others see as a ripple and hear
  as a per-colour tone. *Server side (`RecordWhistle`, snapshot windowing) is covered indirectly;
  the client ripple + Web Audio tone are unverified by an automated gate.*
- **CUR-US-E3 🟡** As a player, the HUD shows a connection-status pill and SignalR auto-reconnects.
  *Hand-verified only; no automated browser gate.*

## Epic F — Deploy
- **CUR-US-F1 🟡** As an operator, every push to `main` deploys Cursory to an Azure App Service.
  *`.github/workflows/azure-deploy.yml` builds and publishes to the `cursory` App Service on every
  push (runs succeed, publish-profile secret set), but the App Service is stopped, so there is no
  running public instance. No automated test covers the deploy.*

## Priority backlog
Dependency-ordered toward a shippable shared instance:
1. 🟡 **CUR-US-F1** — start the stopped `cursory` App Service (unblocks a real shared URL).
2. ⬜ Per-room state persistence (so a restart doesn't wipe progress) — prerequisite for lobbies.
3. ⬜ Multiple rooms / a lobby (depends on persistence).
4. ⬜ Stand up an automated browser gate for Epic E so it can graduate from 🟡 → ✅.
5. 🟡 Adopt `MindAttic.Authentication` ([HOUSE-LAW-7]; deviation [CUR-LAW-9](BIBLE.md#CUR-LAW-9)).
6. ⬜ Mobile / touch input.
7. ⬜ Port switches + gated doors onto the engine (see [BIBLE §3](BIBLE.md#CUR-§3)).

## Tickets
> Permanent log of every change and fix — this repo's ticket system. Rows are append-only: never
> delete or reword one; only move its Status (open → closed / wont-do) and fill in Ref. Status is
> a word, not a glyph, so tickets don't count toward the story index. Keep this section last.

| ID | Date | Type | Status | Summary | Ref |
|---|---|---|---|---|---|
| CUR-T1 | 2026-10-12 | docs | closed | Start the permanent ticket log in USER_STORIES.md | — |
| CUR-T2 | 2026-10-14 | chore | closed | NUnit tests for UserRepository (Cursory.Core/Services/UserRepository.cs): only the empty-path ctor guard is tested. Cover missing file loads as empty, Add/Update/Delete persist and round-trip through a fresh instance on the same temp path, Update of an unknown Id is a no-op, Delete of unknown Id leaves others, GetByUsername is case-insensitive, GetAll/GetById/GetByUsername return defensive clones (mutating the result does not change the cache), Count, Save creates a missing parent directory and leaves no stray .tmp files. It is the only user store, so a regression loses or corrupts accounts. | 46321ac Cursory.Tests/UserRepositoryTests.cs |
| CUR-T3 | 2026-10-14 | chore | closed | NUnit tests for AuthService password change and validators (Cursory.Core/Services/AuthService.cs): ChangePassword hashes the new password, rotates SecurityStamp, clears MustChangePassword, throws for unknown user or weak password; ChangePasswordWithVerification rejects empty or wrong current password. GetPasswordError per rule (empty, too short, too long, NUL char, missing upper/lower/digit/special), ValidateUsername (blank, too long, bad chars, 3-char minimum), ValidateDisplayName (blank, too long, NUL), CreateUser rejects invalid role and duplicate username (case-insensitive), trims username and sanitizes display name. SecurityStamp rotation is what logs out old sessions. | 15fe2cd |
| CUR-T4 | 2026-10-14 | chore | wont-do | NUnit tests for AuthService sanitizers, lockout expiry and IsLocalUrl edge cases (AuthService.cs): SanitizeDisplayName strips tags, NUL and collapses whitespace, returns empty for blank; SanitizeForLog strips CR/LF/NUL and maps null to empty; a successful login clears the failed-attempt count; IsLockedOut is false below 10 failures and per-username. Extend IsLocalUrl cases: percent-encoded //, /%5Cevil, control chars, scheme-like colon in first segment (/javascript:x) vs colon after a slash (/a/b:c ok), colon or @ only in the query or fragment, # fragments. These guard login open-redirect and log injection. | portfolio reset: web stack archived (Unity.Cursory canonical, no accounts there) |
| CUR-T5 | 2026-10-14 | chore | wont-do | NUnit tests for RoomState vote lifecycle (Cursory.Core/Services/RoomState.cs StartVote/CastVote/ResolveVoteIfReady/TimeoutVoteIfExpired): a second vote while one is active is rejected; an unregistered starter is rejected; latecomers who joined after the vote started are ignored; re-voting flips yes to no and vice versa; 2/3 quorum math for 3, 4 and 5 voters; a vote expires after RoomVote.TimeoutTicks Steps; CurrentVote is a defensive copy; a passed Reset vote sets ConsumeGeometryRebroadcast but ConsumeLevelAnnouncement stays 0, and both consume calls clear their flag. Votes are how the room changes levels, so wrong quorum or a stuck vote blocks play. | portfolio reset: web stack archived; Unity.Cursory votes on Unity.Multiplayer votes kit, covered by LevelVotesTests |
| CUR-T6 | 2026-10-14 | chore | wont-do | NUnit tests for RoomState goal evaluation in Step (RoomState.cs Step goals/shapeGoals loops) using AddBlock/AddGoal/AddShape/AddShapeGoal: a GoalZone is solved only when the target block centre is strictly inside, unsolved when the block leaves or the target id is missing; a ShapeGoal is solved only when every rotated piece centre is inside (origin inside but one piece outside is unsolved, rotation is applied), and a shape with no pieces is never solved. Solvability tests only check the happy path, so boundary and rotation bugs in win detection go unnoticed. | portfolio reset: web stack archived; Unity.Cursory GoalProgressTests cover goal evaluation |
| CUR-T7 | 2026-10-14 | chore | wont-do | NUnit tests for RoomState wall grabs and wire handling (RoomState.cs TryAttachWall, TryAttachWireEnd, SnapWireEnd, DetachLocked): a wall grab anchors on the nearest wall edge, reports PullMass capped at SingleGrabMaxMass and keeps the anchor fixed; unknown wall/wire/block ids and NaN click coords return false; picking up a wire end unplugs it from its terminal; a released end snaps to the nearest terminal within WireSnapRadius and stays loose beyond it; the held end follows the cursor on Step; grabbing something new releases the previous grab. Level 14 and wall tethers depend on this beyond the three happy-path circuit tests. | portfolio reset: web stack archived; Unity.Cursory CircuitTests/GrabGeometryTests cover wires and grabs |
| CUR-T8 | 2026-10-14 | chore | wont-do | NUnit tests for RoomState player lifecycle, cursor input and whistles (RoomState.cs): AddOrUpdatePlayer spawns deterministically per userId and an update refreshes name/color/connection without moving the cursor; SetCursorPosition returns false for unknown users and clamps to WorldGeometry bounds; cursor collision ejects the cursor from a rotated ShapeActor piece; RemovePlayer releases its grab so the body stops being driven; RecordWhistle ignores unknown users and NaN, clamps coords, caps the ring at WhistleRingCapacity and Step drops whistles older than WhistleBroadcastTicks; ResetPuzzles keeps cursors but clears all attachments; Snapshot returns copies that do not alias live state. | portfolio reset: web stack archived (Unity.Cursory canonical) |
| CUR-T9 | 2026-10-14 | chore | wont-do | NUnit tests for the Cursory.Blazor server layer (Hubs/RoomHub.cs, Services/GameLoopService.cs), which no test project references yet: add a Cursory.Blazor reference and use fake HubCallerContext/IHubContext. RoomHub: OnConnectedAsync aborts without a UserId claim, defaults name Anon and color #7F77DD, sends Geometry to the caller; Move re-registers a cursor evicted while the tab was backgrounded; every method is a no-op without UserId; OnDisconnectedAsync removes the player. GameLoopService: skips broadcast when CursorCount is 0, sends Geometry and LevelLoaded before Snapshot after a level switch, and a throwing tick is logged without stopping the loop. | portfolio reset: web stack archived; Blazor hub layer has no successor |
| CUR-T10 | 2026-10-15 | chore | closed | Remove duplicate command copies (/quickload, /quicksave) now centralized at the user level (~/.claude/commands) | M.FLOW-T14 |
| CUR-T11 | 2026-10-16 | chore | closed | install.ps1 adds this repo's 8 .prose/commands stubs for the shared global commands, so any LLM client finds them | mindattic-agent-standard/install.ps1 run 2026-10-16 |
| CUR-T12 | 2026-10-16 | chore | closed | Bug hunt: run an exhaustive /bughunt over the whole repo and fix every real bug found (each fix under its own fix ticket), then hunt again; close this only when a full pass finds nothing | c59b5cee3ad06f784de6b80322d91df7bf06ff78 |
| CUR-T13 | 2026-10-16 | chore | wont-do | Run the full unit test suite and fix every failure (each under its own fix ticket) until it passes; put the passing run in --ref. No test project: close this wont-do saying so | portfolio reset: recurring test-run chore on an archived repo |
| CUR-T14 | 2026-10-16 | chore | wont-do | Clean up code and docs: remove dead code, stale comments and outdated or duplicated docs, and simplify where behaviour doesn't change (/simplify); tests stay green | portfolio reset: cleanup chore on an archived repo |
| CUR-T15 | 2026-10-16 | docs | wont-do | Bring README.md up to date with the code as it is now (what it is, setup, usage, commands, current state), following codex-standard/README-STYLE.md; README.htm regenerated if the repo has one | portfolio reset: archived repo; docs/RELEASE.md states its status |
| CUR-T16 | 2026-10-16 | docs | closed | Update USER_STORIES.md | — |
| CUR-T17 | 2026-10-19 | chore | wont-do | Convert tracked source files to LF line endings via .gitattributes, per HOUSE-LAW-13 (low priority) | — |
| CUR-T18 | 2026-10-20 | docs | closed | Publish Cursory docs to GitHub Pages via the shared Agency DocFX pipeline: run adopt-docs-site.ps1 (README.md as home page, docs/*.md as articles, API reference only where the code builds in CI), enable Pages with build_type=workflow, set the repo homepage URL, retire tools/build-readme.ps1 and README.htm, confirm the docs Actions run is green and https://mindattic.github.io/Cursory/ returns 200. Depends on MAT-T8. | — |
| CUR-T19 | 2026-10-31 | feature | closed | LAMP: move Cursory's app-level settings and keys to MindAttic.Vault.Desktop (manifest, LoadOrSeed, shared named keys, cog opens Vault) | e9aa403 LampSettingsTests (131/131) |
| CUR-T20 | 2026-10-31 | chore | closed | Unarchive mindattic/Cursory on GitHub and push the local LAMP commits (CUR-T19) | unarchived mindattic/Cursory; pushed e9aa403 (CUR-T19) and 87861a2 |
| CUR-T21 | 2026-10-31 | chore | closed | Redeploy Cursory to Azure (npm run deploy -- --app cursory in MindAttic.Deploy) now that the repo is unarchived and CUR-T19's Vault settings are pushed | Azure deploy run 41256868846 succeeded (after CUR-T22); App Service 'cursory' (rg MyApps) is Stopped, so it isn't serving until started |
| CUR-T22 | 2026-10-31 | fix | closed | Cursory's Azure deploy fails on GitHub: NuGet.config (CUR-T19) points at C:\LocalNuGet, which build agents don't have (NU1301); vendor the MindAttic packages in the repo like Ideas/Unity.Multiplayer | 626695d; Azure deploy run 41256868846 restored and succeeded |
| CUR-T23 | 2026-10-31 | docs | closed | Update USER_STORIES.md | — |
| CUR-T24 | 2026-11-02 | fix | closed | Bughunt sweep, two passes: find and fix real bugs across tracked source (user request 2026-11-02) | — |
| CUR-T25 | 2026-11-02 | fix | closed | Command pointer in .agent/commands said a literal $source instead of its legacy path (install.ps1 escaping bug fixed in MAT-T84); point it at the real source, or the global command when the project copy is gone | — |
| CUR-T26 | 2026-11-02 | fix | closed | Fix the open items the 2026-11-02 bughunt left for decision (no ConnectionId in snapshots, vote quorum on disconnect) | — |
| CUR-T27 | 2026-11-10 | chore | closed | Crash recovery: commit the command-catalog sync (.agent/commands/*.md) and regenerated docs/USER_STORIES.md left uncommitted by the session crash | — |
| CUR-T28 | 2026-11-10 | chore | closed | Adopt the shared docs-site pipeline: turn on GitHub Pages | — |
| CUR-T29 | 2026-11-17 | docs | closed | Update USER_STORIES.md | — |
| CUR-T30 | 2026-11-24 | fix | wont-do | Hunt the whole repo for real bugs with no time limit and fix every confirmed one | portfolio reset: bughunt on an archived repo |
| CUR-T31 | 2026-11-26 | fix | closed | room-core.js binds the context-menu click listener before the els HUD cache is filled, so on first start it is never attached and clicking the menu never dismisses it | 9605fa5 |
| CUR-T32 | 2026-11-26 | fix | closed | A wire across a component's own terminals counts as the component being in series, so a shorted bulb still lights | cfd16ad |
| CUR-T33 | 2026-11-26 | fix | closed | Babylon renderer mirrors shape pieces vertically: piece offset uses -localY though Babylon Z is world Y | 997456c |
| CUR-T34 | 2026-11-26 | fix | closed | Three renderer wire lines keep a stale bounding sphere so a dragged wire can be frustum-culled | c59b5ce |
| CUR-T35 | 2026-11-26 | feature | closed | Cursory: adopt (or confirm) the shared run menu over deploy-lib.ps1, run Redeploy, and confirm its exe lands and starts at R:\MindAttic\Apps\Cursory\Debug and \Release; repoint anything in the repo still naming an old deploy path. Outcome: both builds exist under R: and launch | already done: a05c145 (MAT-T306) run menu; R:\MindAttic\Apps\Cursory\Debug and \Release hold Cursory.Blazor.exe |
| CUR-T36 | 2026-11-27 | chore | closed | Portfolio reset (MAT-T324): release charter (docs/RELEASE.md, one milestone), bible, and triage of every open ticket into epic>feature>task for: Cursory, Unity.Cursory, Unity.Multiplayer, Unity.Shared | Cursory 5ed065f, Unity.Cursory be08dbd, Unity.Multiplayer fa1d31e, Unity.Shared 3d8c896 |
| CUR-T37 | 2026-12-03 | chore | closed | Commit the regenerated docs/USER_STORIES.md before the workspace reset (MAT-T541) | 928b637 |
| CUR-T38 | 2026-12-03 | chore | open | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | — |
| CUR-T39 | 2026-12-03 | chore | closed | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | children done |
| CUR-T40 | 2026-12-03 | fix | closed | Use the Release folder: one flat Release deploy, no C:\Apps or Debug/Release paths (MAT-T550) | e12067d |
| CUR-T41 | 2026-12-03 | chore | closed | Where a non-epic ticket filed without a parent is seated and flagged, so none enters the plan unseated; move its children to where they really belong | children done |
| CUR-T42 | 2026-12-03 | fix | wont-do | Use the Release folder: one flat Release deploy, no C:\Apps or Debug/Release paths (MAT-T550) | duplicate of CUR-T40 (e12067d) |
| CUR-T43 | 2026-12-07 | feature | open | Cursory gets an Electron app and a browser build of the same React UI over its existing ASP.NET host; the Blazor UI stays | — |
| CUR-T44 | 2026-12-07 | feature | open | Cursory.Blazor exposes the Bridge contract and serves a browser build of the renderer beside its Blazor UI | — |
| CUR-T45 | 2026-12-07 | feature | open | Cursory.Blazor serves the Bridge contract beside its Blazor UI | — |
| CUR-T46 | 2026-12-07 | feature | open | The host starts with the Bridge mapped, writes its discovery file, answers `hello` and `app.info`, and the Blazor UI still serves every page. | — |
| CUR-T47 | 2026-12-07 | feature | open | A signed-out connection can call only `app.info` and `auth.*`; after `auth.signIn` the connection carries the user and role-gated methods enforce the Blazor pages' rules. | — |
| CUR-T48 | 2026-12-07 | feature | open | The game loop publishes to SignalR and the Bridge alike, and room inputs live in Core | — |
| CUR-T49 | 2026-12-07 | feature | open | The hub is a thin adapter over RoomInputService, GameLoopService knows only IRoomBroadcaster, and the Blazor room still works. | — |
| CUR-T50 | 2026-12-07 | feature | open | The same React renderer runs in a browser, served by Cursory.Blazor | — |
| CUR-T51 | 2026-12-07 | feature | open | Opening `/app/` on the running host shows the React shell connected to the Bridge, and `/` still shows the Blazor UI. | — |
| CUR-T52 | 2026-12-07 | feature | open | docs/SPEC.md names the Electron app's features and stories | — |
| CUR-T53 | 2026-12-07 | docs | open | docs/SPEC.md carries the Electron app section and nothing else in it changed. | — |
| CUR-T54 | 2026-12-07 | feature | open | Cursory.Electron starts on the kit, finds or starts Cursory.Blazor, and shows the app's navigation | — |
| CUR-T55 | 2026-12-07 | feature | open | Cursory.Electron opens, connects to the host and shows its navigation | — |
| CUR-T56 | 2026-12-07 | feature | open | `npm run build` produces main, preload and renderer bundles and `Cursory.Electron` opens an empty shell window. | — |
| CUR-T57 | 2026-12-07 | feature | open | Starting Cursory.Electron with no host running starts one and connects; with a host already running it connects to it; killing the host shows the banner and reconnects. | — |
| CUR-T58 | 2026-12-07 | feature | open | The shell shows the app's navigation, theme picker and About page, and every navigation entry routes to a page or an EmptyState. | — |
| CUR-T59 | 2026-12-07 | feature | open | Players sign in and pick a renderer in the Electron and browser UI | — |
| CUR-T60 | 2026-12-07 | feature | open | A player signs in with name and password and lands on the picker | — |
| CUR-T61 | 2026-12-07 | feature | open | A player can sign in and out in Electron and in the browser build. | — |
| CUR-T62 | 2026-12-07 | feature | open | The picker lists Canvas2D, Three.js and Babylon.js and opens the chosen room | — |
| CUR-T63 | 2026-12-07 | feature | open | The picker shows three engines and opens the chosen engine's room. | — |
| CUR-T64 | 2026-12-07 | feature | open | The cooperative room plays in the Electron and browser UI over the Bridge | — |
