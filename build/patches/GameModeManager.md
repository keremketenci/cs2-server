# GameModeManager: redo my changes by hand

Use this after downloading a new GameModeManager version (2.7 or newer), when `GameModeManager.patch` does not apply
or you want to do it yourself. Background and reasons: `README.md#gamemodemanager`.

2 changes, 2 files. Search for the "Find" text with Ctrl+F (line numbers change between versions).

## 0. Before you start

1. Download the new source (zip or `git clone https://github.com/nickj609/GameModeManager`) and the new release zip
   (`GameModeManager_vX.zip`, it also has PanoramaMenuManager, GG1MapChooser and PMM_GG1MapChooser).
2. Check the changelog / diff:
   - If `RunMapCommand()` already tries the workshop id before `IsMapValid`, skip change 1.
   - If there is an option to keep the map when nobody voted, use it and skip change 2.
3. Rename the old `build/gmm-src` (e.g. `gmm-src-old`) and put the new source in `build/gmm-src`
   (`docs/`, `addon/` and `tools/*.ps1` are not needed). Keep `bundle/`: the build and the tests need it, but it is not
   in git (ready-made third-party files from the release). Delete the old folder at the end, when everything works.
4. Building needs the PanoramaMenuManagerCS2 source in `build/PanoramaMenuManagerCS2` (not in git), at the version
   the release zip ships (see the zip's README table):

   ```sh
   cd build
   git clone https://github.com/RRimmer/PanoramaMenuManagerCS2
   git -C PanoramaMenuManagerCS2 checkout MenuManagerCS2-1.3.01
   ```

   If you deleted `build/gmm-src/bundle/`, take it from the upstream tag again.

## Change 1: server crash when changing to the workshop map that is already loaded

### `src/GameModeManager/Rotation/ServerManager.cs`, method `RunMapCommand()`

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

### 2a. `src/GameModeManager/Config.cs`, class `MapChooserSettings`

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

### 2b. `src/GameModeManager/Rotation/ServerManager.cs`, method `TriggerRotation()`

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

Check: `grep -rn "LOCAL PATCH" build/gmm-src` lists 3 lines.

## Build and install

Needs the .NET 10 SDK (user-local, not on PATH) and step 0.4:

```sh
cd build/gmm-src
"%LOCALAPPDATA%\dotnet10\dotnet.exe" build GameModeManager.sln -c Release
"%LOCALAPPDATA%\dotnet10\dotnet.exe" test GameModeManager.sln -c Release --no-build
```

Install from the **release zip** first, then my DLL on top:

1. Replace these folders under `custom_files/addons/counterstrikesharp/` with the zip's (delete the old folder first):
   `plugins/GameModeManager`, `plugins/MenuManagerCore`, `plugins/GG1MapChooser`, `plugins/PMM_GG1MapChooser`,
   `shared/GameModeManager.Shared`, `shared/MenuManagerApi`, `shared/ggmcAPI`.
2. Copy `src/GameModeManager/bin/Release/net10.0/GameModeManager.dll` and `.pdb` over the zip's in
   `plugins/GameModeManager/` (everything else in the folder stays from the zip) and write the new commit into
   `plugins/GameModeManager/BUILT_FROM_COMMIT.txt`.
3. Configs: take new `configs/plugins/MenuManagerCore/*` and `PMM_GG1MapChooser` from the zip if they changed;
   for `GG1MapChooser.json` take the zip's and set my values again (README "Config that goes with it");
   keep my `GameModeManager.json` and add new keys by hand if the version number went up. Check it with
   `dotnet run --project build/gmm-src/tools/ConfigCheck -c Release -- <full path to GameModeManager.json>` (.NET 10 SDK).
4. Never copy the zip's `cfg/settings`, `cfg/warmup` or `cfg/actions` (`Actions` is off in my config), and never
   PanoramaMenuManager's PlayerSettings/AnyBaseLib stubs (the original PlayerSettings + AnyBaseLib stay).
5. On the server, delete the replaced folders in `game/csgo/addons/counterstrikesharp/` too before the restart:
   `custom_files.sh` only copies, it never deletes old files.

## Config that goes with it (already in custom_files, just check it is still there)

- `GameModeManager.json`: `MapChooser.RepeatMapWhenNoVote: true`, `Rotation.Enabled: true` (2.0 does not change the
  map at match end at all without it), `MapChooser.TriggerSecondsBeforeEnd: 0`, `TriggerKillsBeforeEnd: 0`.
- `cfg/settings/map_voting.cfg`: `mp_match_end_restart 1` and `mp_match_restart_delay 25`.
- Mode cfgs: `css_mapvote_rtv true` (`false` in `faceit.cfg`, `faceit_ff.cfg` and `utility.cfg`), always after
  `css_gamemode`: a mode change turns RTV on again.

## Test in game

1. Change 1: on `awp_bhop_rocket`, pick "AWP" again in `!modes`: the map reloads, the server does not crash.
2. Change 2: play a match to the end without a vote: the same map and mode start again after ~25 s
   (console: "Match ended without a vote"). With a finished `!rtv` vote the voted map loads.
3. `css_mapvote_rtv`: in a FACEIT mode `!rtv` and `!nominate` answer that they are off; after switching to Casual they
   work again.

## Afterwards

Update `README.md` ("Built from" column), `COMMIT.txt` in `build/gmm-src`, `MODIFICATIONS.md`, `installed` in
`build/tools/plugins.json`, and regenerate `GameModeManager.patch` (step 4 in `README.md`).
