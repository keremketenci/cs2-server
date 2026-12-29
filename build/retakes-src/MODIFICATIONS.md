# Modified copy

This is a modified version of [B3none/cs2-retakes](https://github.com/B3none/cs2-retakes)
(tag 3.1.2, commit `489d078b401b2023fb451bda748e840421c60ddc`), licensed under the GNU GPL v3 (`LICENSE`, unchanged).
This modified version is distributed under the same license.
Modified by Kerem Ketenci for the Ghost Territory CS2 server.

| Date | File | Change |
|---|---|---|
| 2026-10-31 | `RetakesPlugin/RetakesPlugin.cs` | new convars `retakes_scramble_enabled` and `retakes_balance_enabled`, start values from the config |
| 2026-10-31 | `RetakesPlugin/Managers/GameManager.cs` | scramble / balance read from those convars every round instead of readonly fields |
| 2026-12-29 | `RetakesPlugin/RetakesPlugin.csproj` | `Microsoft.Extensions.Localization.Abstractions` 11.0.0 -> 10.0.12, the version CounterStrikeSharp can load |

Every change is marked with `[LOCAL PATCH]`. Details: `build/patches/RetakesPlugin.md`, diff: `build/patches/RetakesPlugin.patch`.
