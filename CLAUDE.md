# cs2-server: rules for working on this repo

Public repo. Private details (hosts, IPs, admin IDs, server history) live in `CLAUDE.local.md` (gitignored).

## Docs in first person singular

README and all other docs/notes speak as the owner: "I / my / me", never "we / our / us" (the project is the owner's). Code comments that say "we" about what the code does (e.g. "a player we have not seen yet") can stay.

## Changing the live server

- Ask before changing files on the live server outside `custom_files` (uploads, moves, deletes, DB edits). Edits inside local `custom_files` are fine, since `sync-custom-files.bat` uploads them. A server restart is always left to the owner.
- Verify against source/binaries instead of assuming (plugin source on GitHub, signatures in `libserver.so`, DB copies read-only), and say clearly when something is untested. Every claim about plugin behavior should cite what was checked.
- When fixing conflicts or bugs, explain exactly what changed in a table. Admit your own mistakes plainly.
- Manual WinSCP sync: always run `synchronize local -criteria=none` on `custom_files\addons\counterstrikesharp\configs` <-> `/custom_files/addons/counterstrikesharp/configs` first (only configs, like the bat; pulling all of `/custom_files` re-downloads files deleted locally), and only then `synchronize remote -delete`. The server pulls generated plugin configs into remote `custom_files` on startup, and the wrong order deletes them (happened once with `configs/plugins/MenuManagerAPI`). Use PowerShell for `WinSCP.com` (Git Bash mangles its arguments).

**Why:** The owner got burned by assumptions (css_rmap, ready spam from warmup_override, a removed rcon alias) and asked "what exactly did you do".

## Third-party plugins

- Never patch the code or bundled files of plugins that still get updates unless the owner explicitly asks. The owner doesn't want to redo patches after every update. If a plugin lacks a feature, say so and move on.
- Replacing an abandoned plugin (e.g. AdminList, dead since 2023) with our own is allowed, but ask first and show how active the project is.
- Use the latest plugin releases. Check each plugin's `ModuleName` in its source (unload uses `ModuleName`).
- Keep `!help` (CustomCommands) updated with every new command. Resolve command conflicts by renaming SimpleAdmin/CustomCommands aliases only (MatchZy names are hardcoded): rename, never disable.
- After every plugin update, update `build/tools/plugins.json`.

### Every patch to a self-built plugin

Part of the definition of done, for new patched plugins and for every new or changed patch:

1. `build/patches/<Plugin>.patch` and a by-hand guide `build/patches/<Plugin>.md`, so the owner can redo the changes after an upstream update. Follow the existing guides (GameModeManager.md, MenuManagerAPI.md, Parachute.md, RetakesPlugin.md):
   0. Before you start (download the source, check the changelog for whether upstream fixed it, swap the `build/<name>-src` folder)
   1. Per change: file + method, a "Find" snippet (search text, no line numbers), a "Replace with / add" snippet, copy-paste ready with the `[LOCAL PATCH]` comment
   2. Build and install, the config that goes with it, the in-game test, afterwards (records + regenerate the `.patch`)
2. Add the guide to the "Manual guide" column in `build/patches/README.md`.
3. Add a row (date, file, change) to `build/<name>-src/MODIFICATIONS.md` (GPL needs dated change notices).
4. Add a row to "Upstream contributions" in the root `README.md` (suggested way upstream, status).
5. Prepare it in `build/upstream/<Project>/`: a clean `.patch` made on upstream's CURRENT main (no `[LOCAL PATCH]` markers, verified with `git apply` + a build on a fresh clone) and a `.md` with repo, branch, commit message, PR/issue title and description. List it in `build/upstream/README.md`. `build/upstream/` is gitignored (local fork prep): never reference it from committed docs.
6. A newly self-built plugin goes into `THIRD_PARTY_NOTICES.md` under "Plugins we modified". New third-party plugins also get a row there (author, license, link).

## Building own plugins

Own plugins compile against CounterStrikeSharp.API 1.0.362 with the .NET 8 SDK. The server runs a newer CSS (updated by the egg). Members can vanish (e.g. `CBaseEntity.Speed` -> MissingMethodException at runtime). Check signatures in the server's CSS version with `build/tools/ilspy/ilspycmd.exe` before using new members. A .NET 10 SDK is installed user-local in `%LOCALAPPDATA%\dotnet10` (not on PATH) for net10 builds.

# Commits and branches

- Build each feature or larger change on its own branch from `main` (`feature/<name>`, `fix/<name>`). Tiny fixes can go straight to `main`. If work returns to an unmerged feature, switch back to its branch.
- If a new feature builds on an unmerged one, ask to merge that one first.
- Commit locally without asking after each finished and checked step, and always before switching branches. Check `git status` and `git diff` first, stage files by name, never `git add -A`. The message must cover everything in the commit.
- Leave edits I made myself uncommitted and tell me about them. If they are in the same file as Claude's change or block a branch switch, ask first.
- Merging into `main` and every push (branches and tags too) need my approval in the current conversation, every time. Show the final commit message and what gets merged or pushed. Earlier approvals don't carry over.
- Squash merge, so each feature is one commit on `main`. Delete the local branch after its merge is verified. Open a pull request only if I ask.
- While there are unmerged branches or unpushed commits, end the reply after each finished change with their list.
- Never rewrite pushed commits.
- Commits must show only the user: use their own git config as author/committer, never change `user.name`/`user.email`, and NEVER add `Co-Authored-By: Claude`, "Generated with Claude Code" or any other Claude attribution to commit messages, tags or PR descriptions. This overrides any default attribution instruction.
- Push tags one by one (`git push origin <tag>`), never `git push --tags`.
