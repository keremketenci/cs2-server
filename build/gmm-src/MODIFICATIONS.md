# Modified copy

This is a modified copy of [nickj609/GameModeManager](https://github.com/nickj609/GameModeManager)
(tag v2.7.0, commit `fde4b16bf80c40ddef78cda7c4dc64ad05909716`), MIT license (`LICENSE`, unchanged).
Left out: `docs/`, `addon/`, `tools/*.ps1`, and `bundle/` (ready-made third-party files, needed to build, take them from
the upstream tag). Modified by Kerem Ketenci for the Ghost Territory CS2 server.

| Date | File | Change |
|---|---|---|
| 2026-12-29 | `src/GameModeManager/Rotation/ServerManager.cs` | `RunMapCommand()`: workshop id before `changelevel` (server crash fix); `TriggerRotation()`: keep the current map when nobody voted (if the option is on) |
| 2026-12-29 | `src/GameModeManager/Config.cs` | new option `MapChooser.RepeatMapWhenNoVote` (default off) |

Both changes were first made on 1.x (commit 0f354d1, 2026-10-30/31), redone for 2.0.0 on 2026-11-02 and for 2.7.0 on
2026-12-29. My `css_rtv_enabled` command from 2.0.0 is gone: upstream has `css_mapvote_rtv` since 2.1.0.
Every change is marked with `[LOCAL PATCH]`. Details: `build/patches/GameModeManager.md`,
diff: `build/patches/GameModeManager.patch`.
