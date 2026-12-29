# Modified copy

This is a modified copy of [nickj609/GameModeManager](https://github.com/nickj609/GameModeManager)
(main, commit `7b5d8fedba2eda147f2e3bdb0663fb59728c259f`, version 2.0.0), MIT license (`LICENSE`, unchanged).
The upstream `docs/` folder (README images) is left out. Modified by Kerem Ketenci for the Ghost Territory CS2 server.

| Date | File | Change |
|---|---|---|
| 2026-11-02 | `GameModeManager/CrossCutting/ServerManager.cs` | `RunMapCommand()`: workshop id before `changelevel` (server crash fix); `TriggerRotation()`: keep the current map when nobody voted (if the option is on) |
| 2026-11-02 | `GameModeManager/Config.cs` | new option `MapChooser.RepeatMapWhenNoVote` (default off) |
| 2026-11-02 | `GameModeManager/Features/MapChooserVote.cs` | new server command `css_rtv_enabled <true\|false>` (1.0.x mode cfgs) |
| 2026-11-02 | `GameModeManager/Core/MapChooserBridge.cs` | `SetRtvEnabled()`: GG1MapChooser's `RTVSettings.AllowRTV` while running, applied again in `Initialize()` |

The crash fix and the "same map when nobody voted" option were first made on 1.x (commit 0f354d1, 2026-10-30/31)
and redone for 2.0.0. Every change is marked with `[LOCAL PATCH]`. Details: `build/patches/GameModeManager.md`,
diff: `build/patches/GameModeManager.patch`.
