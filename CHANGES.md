# Changelog

## 26.1.2-1.0.0-port.1 — 2026-12-01

First public source release of the unofficial NeoForge 26.1.2 port.

### Port

- Back-ported the 26.2 port to Minecraft 26.1.2 / NeoForge 26.1.2.120 against
  ReBongo 26.1.2-1.0.0-port.2 and LibX 26.1.2-7.0.6. The 26.2 source compiled
  unchanged against the 26.1.2 API.
- The build script now uses the 26.1.2 patched client jar and excludes 26.2 /
  foreign patched jars from the compile classpath, so 26.2-only API usage fails
  at compile time instead of crashing at runtime.
- Dependencies, metadata and README targets updated to 26.1.2.
- Smoke-tested on the 26.1.2 test server: the lobby dimension loads and the
  server reaches `Done (...)`.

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
