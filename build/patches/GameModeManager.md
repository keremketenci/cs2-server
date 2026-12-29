# GameModeManager: redo my changes by hand

Use this after downloading a new GameModeManager version (2.x), when `GameModeManager.patch` does not apply
or you want to do it yourself. Background and reasons: `README.md#gamemodemanager`.

3 changes, 4 files. Search for the "Find" text with Ctrl+F (line numbers change between versions).

## 0. Before you start

1. Download the new source (zip or `git clone https://github.com/nickj609/GameModeManager`) and the new release zip
   (`GameModeManager_vX.zip`, it also has PanoramaMenuManager, GG1MapChooser and PMM_GG1MapChooser).
2. Check the changelog / diff:
   - If `RunMapCommand()` already tries the workshop id before `IsMapValid`, skip change 1.
   - If there is an option to keep the map when nobody voted, use it and skip change 2.
   - If `css_rtv_enabled` exists again (or another command turns GG1's RTV on and off), skip change 3
     (and switch my mode cfgs to it if it has another name).
3. Rename the old `build/gmm-src` (e.g. `gmm-src-old`) and put the new source in `build/gmm-src`
   (the `docs/` folder is not needed). Delete the old folder at the end, when everything works.
4. Building needs the PanoramaMenuManagerCS2 source in `build/PanoramaMenuManagerCS2` (not in git), at the version
   the release zip ships (see the zip's README table):

   ```sh
   cd build
   git clone https://github.com/RRimmer/PanoramaMenuManagerCS2
   git -C PanoramaMenuManagerCS2 checkout MenuManagerCS2-1.3.01
   ```

## Change 1: server crash when changing to the workshop map that is already loaded

### `GameModeManager/CrossCutting/ServerManager.cs`, method `RunMapCommand()`

Find:

```csharp
            if (Server.IsMapValid(nextMap.Name))
                Server.ExecuteCommand($"changelevel \"{nextMap.Name}\"");
            else if (nextMap.WorkshopId != -1)
                Server.ExecuteCommand($"host_workshop_map \"{nextMap.WorkshopId}\"");
```

Replace with (workshop id first, changelevel second):

```csharp
            // [LOCAL PATCH] Workshop id first. IsMapValid is also true for the workshop map that is loaded right now,
            // and changelevel to it unmounts its addon, then the map file is missing and the server dies
            // (NETWORK_DISCONNECT_CLIENT_NO_MAP), e.g. picking AWP again while on awp_bhop_rocket.
            if (nextMap.WorkshopId > 0)
                Server.ExecuteCommand($"host_workshop_map \"{nextMap.WorkshopId}\"");
            else if (Server.IsMapValid(nextMap.Name))
                Server.ExecuteCommand($"changelevel \"{nextMap.Name}\"");
```

Leave the final `else ... ds_workshop_changelevel ...` line as it is.

## Change 2: replay the current map when nobody voted

### 2a. `GameModeManager/Config.cs`, class `MapChooserSettings`

Find:

```csharp
public bool ModesInVotes { get; set; } = true;
```

Add right below that line:

```csharp
        // [LOCAL PATCH] Match ends without a vote: keep the current map and mode instead of a random map (needs
        // Rotation.Enabled and mp_match_end_restart 1, the engine restarts the match). A finished vote still wins.
        public bool RepeatMapWhenNoVote { get; set; } = false;
```

### 2b. `GameModeManager/CrossCutting/ServerManager.cs`, method `TriggerRotation()`

Find:

```csharp
            // The win panel, the time limit and the empty server timer can all ask for the same change
            if (MapChanging)
                return;
```

Add directly below it:

```csharp

            // [LOCAL PATCH] Nobody voted: keep the current map and mode instead of a random map. Do not change the map
            // here: a workshop map whose real name differs from its gamemodes_server.txt name can't be reloaded
            // reliably. The engine restarts the match on it instead (mp_match_end_restart 1 in cfg/settings/map_voting.cfg).
            if (_config.MapChooser.RepeatMapWhenNoVote && !_mapChooser.NextMapChosen())
            {
                _logger.LogInformation("Match ended without a vote: the engine restarts it on the same map.");
                return;
            }
```

`_mapChooser` is the `MapChooserBridge` field of `ServerManager`; `NextMapChosen()` is public in the bridge.
If a new version renames them, use whatever tells "GG1 has a vote result for the next map".

## Change 3: `css_rtv_enabled` for mode cfgs

### 3a. `GameModeManager/Features/MapChooserVote.cs`, method `OnLoad`

Find:

```csharp
            plugin.AddCommand("css_rtv_start_vote", "Starts the end-of-map vote.", OnStartVoteCommand);
```

Add directly below it:

```csharp
            // [LOCAL PATCH] 1.0.x mode cfgs also run css_rtv_enabled (off for FACEIT matches), 2.0.0 dropped it
            plugin.AddCommand("css_rtv_enabled", "RTV on or off for this mode. Usage: css_rtv_enabled <true|false>", OnRtvEnabledCommand);
```

### 3b. Same file, after the method `OnStartVoteCommand`

Find:

```csharp
        public void OnStartVoteCommand(CCSPlayerController? player, CommandInfo command)
        {
            _mapChooser.StartMapVote();
        }
```

Add directly below it:

```csharp

        // [LOCAL PATCH] css_rtv_enabled, same pattern as css_mapvote_extend
        [CommandHelper(minArgs: 1, usage: "<true|false>", whoCanExecute: CommandUsage.SERVER_ONLY)]
        public void OnRtvEnabledCommand(CCSPlayerController? player, CommandInfo command)
        {
            if (bool.TryParse(command.ArgByIndex(1), out bool enabled))
                _mapChooser.SetRtvEnabled(enabled);
        }
```

### 3c. `GameModeManager/Core/MapChooserBridge.cs`: 3 places

Find:

```csharp
        private bool? _roundVoteConfigured;
```

Add below it:

```csharp
        private bool? _rtvEnabled; // [LOCAL PATCH] css_rtv_enabled
        private bool? _rtvConfigured; // [LOCAL PATCH] AllowRTV from GG1MapChooser.json
```

Find (in `Initialize()`):

```csharp
            if (_roundVote is bool roundVote)
                SetRoundVote(roundVote);
```

Add below it:

```csharp
            if (_rtvEnabled is bool rtv) // [LOCAL PATCH]
                SetRtvEnabled(rtv);
```

Find:

```csharp
        private static object? GetGG1Settings(string section)
```

Add directly above it:

```csharp
        // [LOCAL PATCH] RTV on or off for the current mode (css_rtv_enabled in mode cfgs). GG1's !rtv reads
        // RTVSettings.AllowRTV on every call. On again means what GG1MapChooser.json says.
        public void SetRtvEnabled(bool enabled)
        {
            _rtvEnabled = enabled;
            var settings = GetGG1Settings("RTVSettings");
            _rtvConfigured ??= settings?.GetType().GetProperty("AllowRTV")?.GetValue(settings) as bool?;
            SetGG1Option("RTVSettings", "AllowRTV", enabled && _rtvConfigured != false);
        }

```

Check: `grep -rn "LOCAL PATCH" build/gmm-src` lists 9 lines.

## Build and install

Needs the .NET 10 SDK (user-local, not on PATH) and step 0.4:

```sh
cd build/gmm-src
"%LOCALAPPDATA%\dotnet10\dotnet.exe" build GameModeManager.sln -c Release
```

Install from the **release zip** first, then my DLL on top:

1. Replace these folders under `custom_files/addons/counterstrikesharp/` with the zip's (delete the old folder first):
   `plugins/GameModeManager`, `plugins/MenuManagerCore`, `plugins/GG1MapChooser`, `plugins/PMM_GG1MapChooser`,
   `shared/GameModeManager.Shared`, `shared/MenuManagerApi`, `shared/ggmcAPI`.
2. Copy `GameModeManager/bin/Release/net10.0/GameModeManager.dll` and `.pdb` over the zip's in
   `plugins/GameModeManager/` (the zip's `deps.json`, `Gameloop.Vdf.dll` and `lang/` are the same as the build's).
3. Configs: take new `configs/plugins/MenuManagerCore/*` and `PMM_GG1MapChooser` from the zip if they changed;
   for `GG1MapChooser.json` take the zip's and set my values again (README "Config that goes with it");
   keep my `GameModeManager.json` and add new keys by hand if the version number went up.
4. Never copy the zip's `cfg/settings` or `cfg/warmup`, and never PanoramaMenuManager's PlayerSettings/AnyBaseLib
   stubs (the original PlayerSettings + AnyBaseLib stay).
5. On the server, delete the replaced folders in `game/csgo/addons/counterstrikesharp/` too before the restart:
   `custom_files.sh` only copies, it never deletes old files.

## Config that goes with it (already in custom_files, just check it is still there)

- `GameModeManager.json`: `MapChooser.RepeatMapWhenNoVote: true`, `Rotation.Enabled: true` (2.0 does not change the
  map at match end at all without it), `MapChooser.TriggerSecondsBeforeEnd: 0`, `TriggerKillsBeforeEnd: 0`.
- `cfg/settings/map_voting.cfg`: `mp_match_end_restart 1` and `mp_match_restart_delay 25`.
- Mode cfgs: `css_rtv_enabled true` (`false` in `faceit.cfg` and `faceit_ff.cfg`).

## Test in game

1. Change 1: on `awp_bhop_rocket`, pick "AWP" again in `!modes`: the map reloads, the server does not crash.
2. Change 2: play a match to the end without a vote: the same map and mode start again after ~25 s
   (console: "Match ended without a vote"). With a finished `!rtv` vote the voted map loads.
3. Change 3: in a FACEIT mode `!rtv` answers "RTV command is not allowed."; after switching to Casual `!rtv` works again.

## Afterwards

Update `README.md` ("Built from" column), `COMMIT.txt` in `build/gmm-src`, `MODIFICATIONS.md`, `installed` in
`build/tools/plugins.json`, and regenerate `GameModeManager.patch` (step 4 in `README.md`).
