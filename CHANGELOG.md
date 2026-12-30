# Changelog

All notable changes to Waypoints are recorded here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.7.0] - 2026-12-30

### Changed

- The Journal's MARK ALL and CLEAR ALL buttons no longer sit on a darker box: the panel holding them is created with no background and no padding (design language v1 story 50), so they sit straight on the binder cover, their left edge on the left page's paper, at the same height as before in both themes.

  For players: there is no darker box behind Mark all and Clear all on the map any more.

## [0.6.0] - 2026-12-27

### Changed

- The Journal's MARK ALL and CLEAR ALL buttons moved off the paper: they sit on the dark binder cover directly under the left page, their left edge on the paper's (Nucleus `page-left` region, `side = "below"`, `align = "start"`), instead of on the paper under the map square. Checked in the VM on Tower Island in both themes at 1280x720 and 1920x1080 (new `journal-shots` scenario: `PANELPLACE` outside both papers and inside the cover, a screenshot each). With Nucleus's Journal button look (release 15 polish story 5) they draw in the game's own Hide minimap button face and font in both themes (rerun 2026-12-19, shots checked by eye). For players: Mark all and Clear all no longer cover the Journal's paper, and they look like the Hide minimap button.

### Fixed

- Docs and comments name where the workspace keeps its planning files since 2026-12-22 (BMad v7 migration entry 13). No behaviour change.

## [0.5.2] - 2026-12-18

### Verified

- Re-verified on V8.3.8 (build 27470737, 2026-12-18; game update V8.3.8 story 4): the buttons-revive scenario in the VM; Tower Island. The deploy test checks the `mod.json` version and game fields by shape, not pinned to one release or build (it still named 0.4.0 and V8.3.7). `mod.json` `game` names V8.3.8 and 27470737. For players: none.

## [0.5.1] - 2026-12-17

### Verified

- Re-verified on V8.3.7 (build 27332074, 2026-12-13; game update V8.3.7 story 3): the buttons-revive scenario in the VM; Tower Island. `mod.json` `game` names V8.3.7 and 27332074. For players: none.

## [0.5.0] - 2026-12-11

### Verified

- Re-verified on V8.3.6 (build 27286658, 2026-12-10; game update V8.3.6 story 3): the buttons-revive scenario in the VM; Tower Island; the deploy test names V8.3.6 too. `mod.json` `game` names V8.3.6 and 27286658. For players: none.

### Changed

- Verified on V8.3.5 after Nucleus's journal placement fix (game update V8.3.5 story 20): the buttons-revive scenario on the VM passes with the button panel clear of the map's paper edge. The driver's PANELPLACE check now accepts the panel's gap below the map being the sheet's padding (up to 18 units) plus the tight gap, and the unit test pins `mod.json` at 0.4.0 / V8.3.5. Waypoints itself is unchanged.

## [0.4.0] - 2026-12-10

Game: Nuclear Nightmare V8.3.5 (build 27253792); runs unverified on V8.3.6 (build 27286658).

For players: made for game V8.3.3; nothing else changes.

Verified on V8.3.5 (2026-12-10, game update V8.3.5 story 7): the buttons-revive scenario on the VM passes 31 of 31. Known: the button panel under the journal map overlaps the map's new paper edge by about 6 px (a Nucleus placement fix is pending).

### Changed

- `mod.json` `game.unverified` is `allow`: the mod keeps running on game builds it hasn't been verified on yet (V8.3.6, build 27286658, came out 2026-12-10) instead of being held back. For players: the mod keeps working right after a game update, before it has been re-checked.

- Test driver only (V8.3.3 story 9, F2a): since V8.3.1 a revived pawn appears high in the air, so the driver's camera cannot be aimed at a marker far below it. A marker whose offset stays steady inside the camera's field of view is now judged by its paint count, and the pawn's height is logged at the revive. Waypoints itself is unchanged.
- `mod.json` names game V8.3.3 (build 27145386).
- The core version Waypoints needs now comes from `mod.json` `dependsOn` through a generated `Scripts/need.lua` (written by the workspace tool `tools/release/need.ps1`, run by `build.ps1` and `deploy.ps1`) instead of a literal in `main.lua`.

### Verified

- Re-verified on V8.3.4 (build 27195472, 2026-12-08; game-update V8.3.4 story 3): buttons-revive in the VM; Tower Island. `mod.json` `game` names V8.3.4 and 27195472. For players: none.

## [0.3.3] - 2026-11-29

Game: Nuclear Nightmare V8.3 (build 26967657). UE4SS: v3.0.1-1181-g83330635. Needs Nucleus 0.9.0 or newer (`>=0.9.0`).

For players: the two map buttons read MARK ALL and CLEAR ALL, and the setting is named "After a Revive, Your Map Waypoints", the same capitalization every mod now uses.

### Changed

- UI design system story 18 (one capitalization rule, `docs/ui-style.md` in the workspace): the buttons are `MARK ALL` and `CLEAR ALL` (were `Mark all`, `Clear all`); the `onRevive` setting's label is Title Case ("After a Revive, Your Map Waypoints"; the key and its values `restore` and `clear` are unchanged); the description names the buttons in caps. Log lines are unchanged.

## [0.3.2] - 2026-11-27

Game: Nuclear Nightmare V8.3 (build 26967657). UE4SS: v3.0.1-1181-g83330635. Needs Nucleus 0.9.0 or newer (`>=0.9.0`).

For players: made for game V8.3; nothing else changes.

### Changed

- Made for V8.3 (build 26967657): re-verified after the game update in a VM run on Tower Island with Nucleus 0.45.1 (game update V8.3 story 3); the unit tests' pins move with it. No other change.

## [0.3.1] - 2026-11-20

- Catalog listing: the display name "Map Waypoints+", a description and categories.

## [0.3.0] - 2026-11-14

Game: Nuclear Nightmare V8.2.3 (build 26601774). UE4SS: v3.0.1-1181-g83330635. Needs Nucleus 0.9.0 or newer (`>=0.9.0`).

For players: the "after a revive, your map waypoints" setting is now kept by Nucleus in `Mods/Waypoints/settings.json`, so a redeploy keeps it, and a change (from the Mod Manager, later) applies at the next revive without a restart.

### Changed

- `onRevive` comes from Nucleus's settings service (`core.settings.get`), read at every revive. `Scripts/settings.lua` is gone: `deploy.ps1 -OnRevive` writes `Mods/Waypoints/settings.json` instead, a redeploy without it keeps an existing one, and a release ships no settings file.
- An existing `Scripts/settings.lua` is no longer read: a value chosen there must be set again in `Mods/Waypoints/settings.json` (for example `{"onRevive":"clear"}`; in Notepad, save with "All files" so the name ends in `.json`, not `.json.txt`).
- The test-only `debug` flag moved to `Scripts/dev.lua`, written only by `deploy.ps1 -Test`, read as text and never run.
- The test driver switches `onRevive` with a `settings-set` on Nucleus's channel and logs the reply (`revive`, `buttons-revive`).
- Needs Nucleus `>=0.9.0` (`dependsOn` and `connect`).
- The mod id is now `nuclearnightmare-community.waypoints` (was `waypoints`), and `dependsOn` names Nucleus as `nuclearnightmare-community.nucleus` (distribution story 13, `mod-ids.md`): the namespaced ids every released mod takes before the first public release. The folder, `mods.txt` line and `name` are unchanged. `deploy.ps1` finds core's entry by the new id, so a dev copy needs a Nucleus deployed with the new id (Nucleus 0.12.0).

## [0.2.0] - 2026-11-13

First release: a soft release to a few testers, not released publicly. Game: Nuclear Nightmare V8.2.3 (build 26601774). UE4SS: v3.0.1-1181-g83330635. Needs Nucleus 0.6.0 or newer (`>=0.6.0`).

For players: **Mark all** and **Clear all** buttons under the Journal map, and your map waypoints back after a revive. Only your own game is changed; it sends nothing over the network.

### Added

- **Mark all** puts up a waypoint for every location flag of the current map and the satellite flag; **Clear all** takes every waypoint down. Both go through the flags' own click handlers, and the map's selected flags match the waypoints on screen after every press and every time the map opens.
- After a revive, setting `onRevive`: `restore` (default) brings back every waypoint you had up before you died, `clear` removes them all.
- Without a compatible Nucleus, one `[Waypoints]` log line naming the cause, and nothing else.
- Log lines `[Waypoints] READY`, `MAPSYNC`, `MARKALL`, `CLEARALL`, `REVIVE` and `WARN` (among others) in `UE4SS.log`.
