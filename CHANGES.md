# Changelog

## 26.4.1-1.0.0-port.1 — 2026-12-27

### Port

- Upgraded from Minecraft 26.3 / NeoForge 26.3.0.118 to **Minecraft 26.4.1 / NeoForge 26.4.1.3-beta**, with ReBongo `26.4.1-1.0.0-port.1`; LibX is no longer required.
- 26.4.1 API migration: `HudLayer` / `RegisterHudLayersEvent` / `VanillaHudLayers`; `Commands.hasPermission(CommandPermissionLevels.LEVEL_GAMEMASTERS)`; `IntegerArgument` / `StringArgument` replace the vanilla Brigadier argument types (required by the 26.4.1 command registry); team-name suggestions use `SuggestionProviders.serverOnly` (custom suggestion providers must be serializable for command-tree sync).
- Build script drops `-LibXJar`, defaults to 26.4.1 / 26.4.1.3-beta and FancyModLoader 13.
- Verified on a dedicated 26.4.1 server: lobby dimension loads, `/bingo maxplayers`, `/bingo vipteam`, `/bingo unvipteam`, `/bingo vip` and `/bingo join` commands parse and run, and `lobby.dat` persists the values.

## 26.3-1.0.0-port.3 — 2026-12-21

### Changed

- `auto_create` now defaults to `false`: creating a world no longer automatically
  creates a Bingo game. Set `auto_create = true` in `config/bingolobby-local.toml`
  to restore the previous behaviour.

## 26.3-1.0.0-port.2 — 2026-12-09

### Fixed

- Players who already joined a team are no longer treated as "no active game"
  when a match is running while they are still standing on a lobby carpet.
  Previously this path sent the "cannot join team" message, teleported them to
  the lobby spawn and cleared their inventory during the resource-world start
  countdown, which also removed their team and team colour. Team membership,
  colour and inventory now survive the countdown.

## 26.3-1.0.0-port.1 — 2026-12-01

### Port

- Upgraded from Minecraft 26.2 / NeoForge 26.2.0.93 to **Minecraft 26.3 /
  NeoForge 26.3.0.118**, with LibX `26.3-9.0.0` and ReBongo
  `26.3-1.0.0-port.1`.
- FancyModLoader 12.0.17 (shipped with NeoForge 26.3) removed
  `ModConfig.Type.COMMON`; the config is now registered as `Type.LOCAL`.
  The generated file is `config/bingolobby-local.toml`. When upgrading,
  rename or copy `config/bingolobby-common.toml` to keep custom values.
- The build script now compiles against the 26.3 patched client jar and the
  bundled FancyModLoader 12.0.17 instead of stale loader 11.x jars, and
  filters out other Minecraft 26.x libraries.

### Verified

- Dedicated 26.3 server smoke test: mod loads, the `bingolobby:lobby`
  dimension and bundled preset world load, no errors during startup.

## 26.2-1.0.0-port.3 — 2026-11-23

### Fixed

- Restored the upstream lobby behaviour: stepping off a wool carpet now removes
  the player from their current Bingo team. The TAB scoreboard colour therefore
  resets instead of keeping a colour from `/bingo spread` or a previously used
  carpet, fixing mismatched TAB colours after mixing the two team-selection
  methods.

## 26.2-1.0.0-port.2 — 2026-11-10

### Changed

- Winning a game no longer automatically runs `bingo stop` after a delay. The
  match stays in its won state until an operator ends it manually; the
  `win_return_seconds` config option was removed together with that behaviour.

## 26.2-1.0.0-port.1 — 2026-11-09

First public source release of the unofficial NeoForge 26.2 port.

### Port

- Ported the Forge 1.20.1 code base to Minecraft 26.2 / NeoForge 26.2.0.93:
  lobby dimension + dimension type + biome data, world preset extraction,
  payload registration, commands, events and the lobby overlay.
- Dependency switched from the old `bingo` id to the ReBongo port
  (`modId bongo`, package `io.github.noeppi_noeppi.mods.bongo`).
- Added an explicit `libx [26.2-8.0.0,)` dependency.
- Version renamed to `26.2-1.0.0-port.1` and metadata updated with the
  unofficial name, own issue tracker and non-affiliation note.

### Fixes

- Default task/settings ids changed to `bongo:hard` / `bongo:default` so the
  lobby can create games from the ReBongo data pack.
- Start-command error messages now use the `bongo.cmd.start.*` keys provided
  by ReBongo.
- `LobbyCommands` no longer uses a raw `Collection` when iterating
  `EntityArgument.getPlayers`, fixing a compile error on 26.2.

### Compatibility

- Existing `config/bingolobby-common.toml` values `bingo:hard` / `bingo:default`
  must be changed to `bongo:hard` / `bongo:default` once.
- The bundled `bingolobby-preset.zip` is copied to `config/` on first start.
