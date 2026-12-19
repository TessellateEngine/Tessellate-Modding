# LuaKT Modding API

Tessellate embeds **LuaKT**, its maintained LuaJ-derived runtime in the `:luakt` module. This is not an unmodified LuaJ environment: Tessellate adds instruction metering, a restricted standard-library set, per-script environments, capability checks, lifecycle callbacks, scratchpad persistence, and validated dynamic-content registration.

This page describes the implementation in [Tessellate source at `57cceda`](https://github.com/alert-bake/Tessellate/tree/57cceda99c8a37dfc0f1622e7171d1fd36abfc19). It is an implementation reference, not a promise that every API name is permanently stable.

For package formats, manifests, dependencies, and permission consent, see [Mod Packages and Permissions](../mod-packages/index.md). For sound playback, registration, audio permissions, and mixer extensions, see the [Audio Modding API](../audio/index.md).

## Runtime model

Each discovered Lua script receives its own Lua environment. Its top-level chunk runs during mod loading. If it registers an `onLoad` callback, that callback runs after the top-level chunk. Runtime callbacks are dispatched in deterministic mod-ID order and then script order.

Each top-level chunk and each callback receives a fresh **500-instruction budget**. A script that exceeds its budget or throws an ordinary runtime error is killed; its callbacks are cleared. A script marked as critical with `core: true` in the manifest, or by calling `tessellate.iAmCritical()`, disables its entire mod if it encounters a non-permission runtime failure. A permission denial is reported but does not by itself kill the script or disable a critical mod.

The runtime exposes only these standard libraries:

- Base
- String
- Math
- Table
- Coroutine
- Bit32
- Tessellate's restricted `os` library
- Tessellate's restricted `io` library

The following globals are removed or unavailable: `dofile`, `loadfile`, `package`, `require`, `luajava`, and `debug`. Package loading and Java interop are not part of the mod API.

## Lifecycle callbacks

Register callbacks through the `tessellate` table:

| Registration | Callback arguments | Behavior |
| --- | --- | --- |
| `tessellate.onLoad(function)` | none | Runs after the script's top-level chunk finishes loading. |
| `tessellate.onTick(function)` | `deltaTimeSeconds` | Runs during the runtime tick dispatch. Delta time is a number of seconds. |
| `tessellate.onBlockBroken(function)` | `x, y, z, blockId` | Runs when a block is broken. Coordinates are passed as Lua numbers. |
| `tessellate.onPlayerInteract(function)` | `x, y, z, face, itemId` | Runs for player interaction. Returning boolean `false` cancels the interaction. |

Example:

~~~lua
tessellate.onLoad(function()
    print("Example mod loaded")
end)

tessellate.onTick(function(deltaTimeSeconds)
    -- Update mod state here.
end)

tessellate.onBlockBroken(function(x, y, z, blockId)
    print("Broken:", blockId, x, y, z)
end)

tessellate.onPlayerInteract(function(x, y, z, face, itemId)
    -- Return false to cancel this interaction.
    return true
end)
~~~

The runtime also supports legacy global callback names (`onLoad`, `onTick`, `onBlockBroken`, and `onPlayerInteract`) when the corresponding explicit `tessellate.on...` registration was not used in that script. Prefer the explicit registration API.

## Lowercase engine APIs

The lowercase namespaces use the capability system declared in `Permissions.json`. A call without its required capability raises a permission-denial error.

### `world`

| Function | Capability | Result |
| --- | --- | --- |
| `world.getBlock(x, y, z)` | `world.read` | Canonical block identifier string. |
| `world.getIntendedLight(x, y, z)` | `world.read` | Intended light value as an integer. |
| `world.getEntitiesInRadius(x, y, z, radius)` | `world.read` | Array-like table of nearby entity snapshots. |
| `world.getBlockData(x, y, z)` | `world.read` | Block-data table, or `nil` when the relevant data is unavailable. |
| `world.setBlock(x, y, z, blockId)` | `world.modify` | Boolean indicating whether the block was set. |
| `world.setBlockData(x, y, z, key, value)` | `world.modify` | Sets one typed block-data value. |
| `world.setBlockData(x, y, z, table)` | `world.modify` | Applies each key/value pair in the supplied table. |
| `world.spawnEntity(typeId, x, y, z, extraData)` | `world.modify` | Boolean indicating whether a registered, serializable entity could be created and spawned. |

Entity snapshots returned by `getEntitiesInRadius` contain `typeId`, position (`x/y/z`), velocity (`vx/vy/vz`), and `distance`. Item-drop snapshots also contain `itemId` and `count`. The function returns copied data, not live Kotlin entity objects.

`spawnEntity` resolves the type through the entity persistence registry. The built-in item-drop fallback accepts `itemId` and `count` in `extraData`; arbitrary Kotlin entity classes are not exposed to Lua.

### `player`

| Function | Capability | Result |
| --- | --- | --- |
| `player.getPosition()` | `player.read` | Table containing `x`, `y`, and `z`. |
| `player.getHeldItem()` | `player.read` | Table containing held item `id`, display `name`, and `count`. |
| `player.getAttribute(key)` | `player.read` | Final value of the named player attribute. |
| `player.setAttribute(key, value)` | `player.modify` | Sets the base value and returns the resulting final value. |
| `player.addModifier(key, definition)` | `player.modify` | Adds an attribute modifier; returns true on success. |
| `player.removeModifier(key, modifierId)` | `player.modify` | Removes a modifier and returns whether one was removed. |

A modifier table uses `id`, `value`, `operation`, and optional `durationSeconds` (the alias `duration` is also accepted). The positional form is also supported:

~~~lua
player.addModifier("movement_speed", {
    id = "example:temporary_speed",
    value = 0.2,
    operation = "ADD",
    durationSeconds = 10
})
~~~

Modifier values and durations must be finite numbers. Unknown attributes or operations are rejected.

### `camera`

| Function | Capability | Result |
| --- | --- | --- |
| `camera.getPosition()` | `camera.read` | Camera eye position as `x/y/z`. |
| `camera.getLookDirection()` | `camera.read` | Direction as `x/y/z`, plus `yaw` and `pitch`. |
| `camera.wawla()` | `camera.read` | Snapshot of the currently targeted block and its available information. |

The WAWLA snapshot includes `revision` and `hit`. When `hit` is true, it also includes `blockId`, block coordinates, `face`, `distance`, `hardness`, and `requiredPower`. If block data exists for the targeted block, it is included as `blockData`.

### `settings` (lowercase native API)

This is the read/modify API for existing game settings. It is separate from the legacy `Settings.register*` API, which lets a mod create its own settings UI.

| Function | Capability | Result |
| --- | --- | --- |
| `settings.get(settingId)` | `settings.read` or `settings.debug.read` | Returns the current value, or `nil` for an unknown ID. Debug settings require the debug-read capability. |
| `settings.set(settingId, value)` | `settings.modify` or `settings.debug.modify` | Validates and persists a value. Debug settings require the debug-modify capability. |
| `settings.list(scope)` | Depends on scope | Returns an array-like table of visible setting snapshots. |

The optional `scope` for `settings.list` is `"ordinary"` (default), `"debug"`, or `"all"`. Listing `"all"` requires both read capabilities. Each returned entry contains `id`, `label`, `type`, `debug`, `protected`, and `value`.

Setting writes are type-checked and range-checked, then persisted through the engine settings registry. Toggles require booleans, sliders require finite numbers inside the setting's declared range, and selectors accept scalar values. Protected controls cannot be changed through this API, even when the mod has both modify capabilities. A mod may modify its own registered settings, but cannot modify another mod's settings.

### `os.getInfo()` and `os.info()`

Both names return the same safe operating-system information table and require `os.info.read`. The table contains `name`, `version`, `apiLevel`, `architecture`, `runtime`, and `processors`. It does not expose device identifiers, home directories, or private file paths.

### `game`

| Function | Capability | Result |
| --- | --- | --- |
| `game.getInfo()` | `game.info.read` or `game.info.full.read` | Basic game/runtime state. |
| `game.getFullInfo()` | `game.info.full.read` | Extended renderer, world, settings, and registry telemetry. |

The basic table contains `gameVersion`, `engineVersion`, `luaRuntime`, `platform`, `gameState`, `sceneMode`, `isPaused`, and `inWorld`.

The full table adds `renderDistance`, `maxFps`, `fov`, a `renderer` table (`apiVersion`, `vendor`, `renderer`), `loadedModCount`, `registeredBlocks`, and `registeredItems`. Its `world` field is either `nil` or a table containing `worldId`, `name`, `gamemode`, `worldType`, and `loadedChunks`.

### `logging`

| Function | Capability | Result |
| --- | --- | --- |
| `logging.info(message)` | `logs.write` | Writes an INFO entry. |
| `logging.warn(message)` | `logs.write` | Writes a WARN entry. |
| `logging.error(message)` | `logs.write` | Writes an ERROR entry. |
| `logging.read(maxLines)` | `logs.read` | Reads this mod's stored log lines. |
| `logging.readLive(maxLines)` | `logs.read.live` | Reads this mod's in-memory live log buffer. |
| `logging.alert(message)` | `ui.alert` | Posts a short in-game toast notification. |
| `logging.readLogcat(maxLines)` | `logcat.read.live` | Returns filtered Android Logcat lines and a status table. |

Log files are isolated by mod at `logs/mods/<modId>/mod.log`. The default file limit is 512 KiB with rotation, the live buffer holds up to 200 entries, and each message is limited to 512 characters. Read functions default to 100 lines and clamp requests to 1–500 lines.

`logging.alert` does not require `logs.write`. Alerts are limited to 200 characters, at most five can be active at once, and each mod can post up to three alerts per five seconds. They dismiss after 3.5 seconds. If the mod also has `logs.write`, the alert is best-effort recorded in that mod's log.

`logging.readLogcat` returns two values: an array-like table of lines and a status table containing `available` and, when relevant, `error`. Common bearer tokens, credential-like key/value fields, and email addresses are redacted. This is a filtered diagnostic view, not a guarantee that every sensitive string in application logs can be identified.

### `tessellate`

| Function | Capability | Result |
| --- | --- | --- |
| `tessellate.onLoad(function)` | None | Registers a load callback for this script. |
| `tessellate.onTick(function)` | None | Registers a tick callback for this script. |
| `tessellate.onBlockBroken(function)` | None | Registers a block-broken callback for this script. |
| `tessellate.onPlayerInteract(function)` | None | Registers an interaction callback for this script. |
| `tessellate.iAmCritical()` | None | Marks this script as critical for mod-failure handling. |
| `tessellate.getScratchpad()` | None | Returns this mod's persistent Lua table. |
| `tessellate.saveScratchpad()` | None | Validates and writes the mod-global scratchpad to disk. |
| `tessellate.getWorldScratchpad()` | None | Returns this mod's scratchpad for the active world, or `nil` when no world is open. |
| `tessellate.saveWorldScratchpad()` | None | Validates and writes this mod's active-world scratchpad. |
| `tessellate.registerContent(jsonString)` | `content.register` | Validates and stages one dynamic content JSON definition for a later startup. |

#### Persistent scratchpads

The mod-global scratchpad is stored as `scratchpad.json` in the mod's own directory. It follows the mod between worlds. Call `tessellate.saveScratchpad()` after changing data that must survive a restart.

The world-scoped scratchpad is separate for each mod and world. It is stored at:

```text
saves/<worldId>/mods/<modId>/scratchpad.json
```

Use `tessellate.getWorldScratchpad()` and `tessellate.saveWorldScratchpad()` for world-specific state. With no active world, the getter returns `nil` and saving raises an error. World-scoped scratchpads always use the default 4 MiB size limit; the larger scratchpad capability does not raise this world-scoped limit.

Both scratchpad types accept JSON-compatible booleans, finite numbers, strings, and nested tables. Table keys must be strings or numbers. Cycles, unsupported Lua values, excessive nesting, and excessive entry counts are rejected. The default limits are 4 MiB serialized size, 32 levels of nesting, and 10,000 entries. The danger-tier `content.pleaseNitrousMoreScratchpad` capability raises the mod-global scratchpad size limit to 32 MiB; it does not change the structural limits.

#### Dynamic content registration

`tessellate.registerContent(jsonString)` accepts one JSON object for one of these content kinds:

- `attribute`
- `material`
- `block`
- `item`
- `recipe`
- `command`
- `worldgen_pass`
- `structoid`

The definition is written under the app's `content/luadynamiccontent/` directory and loaded by the registry bootstrap on a later startup. Registration does not immediately mutate the active registries. Definitions with identifiers must use the registering mod's namespace. Duplicate IDs/names and invalid definitions are rejected; invalid persisted files are quarantined during bootstrap.

Default limits are 50 files per mod per session and 256 KiB per call. The dangerous `content.pleaseNitrousMoreProgrammaticContent` capability raises these limits to 500 files and 2 MiB per call. See the [content definition source](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/core/src/main/java/com/nitrous/tessellate/registry/DynamicContentLoader.kt) for the authoritative schemas and validation rules.

## Legacy capitalized APIs

These APIs remain available for compatibility. They use the older protected-permission system from `permissions.yml`, not the lowercase capability names in `Permissions.json`.

### `Settings`

- `Settings.registerCategory(id, labelOrTable)`: registers a category. A table may provide `label`, `screen`, and `order`. Use `screen = "debug"` or `"debug_options"` for Debug Options.
- `Settings.registerReference(id, definition)`: registers a property or action reference.
- `Settings.register(settingId, config)`: registers a UI setting.
- `Settings.get(settingId)`: reads a registered setting value.
- `Settings.set(settingId, value)`: updates a setting, subject to ownership and permission checks.

Setting control types are `toggle`, `slider`, `selector`, and `button`. A setting must reference a registered reference or provide Lua callbacks. Property references accept boolean, string, or numeric types and use `get` and/or `set` callbacks. Action references use an `action` or `run` callback. Button settings require an action reference/callback; they cannot use property getter/setter callbacks.

Useful setting fields include `label`, `description`, `category`, `screen`, `order`, `default`, `min`, `max`, `step`, `options`, `reference`, `get`, `set`, `action`, `requiresConfirmation`, `confirmationMessage`, and `persist`. Selector options may be strings or tables with `value` and optional `label`.

A setting without a category is placed in an automatically created `mod:<modId>` category. Mods can update their own settings. Updating a vanilla setting requires `settings.vanilla.write`; a mod cannot update another mod's setting.

Example:

~~~lua
local enabled = true

Settings.registerCategory("example:visuals", {
    label = "Visuals",
    screen = "settings",
    order = 50
})

Settings.register("example:enabled", {
    type = "toggle",
    label = "Enable effect",
    category = "example:visuals",
    default = true,
    get = function()
        return enabled
    end,
    set = function(value)
        enabled = value
    end
})
~~~

### `Commands`

- `Commands.execute(commandString)`: executes an already registered slash command and returns a table with `success` and `message`.

This requires `commands.execute`. There is **no** Lua `Commands.register` function. Registering a command is a separate application-side Kotlin/JSON extension point described in [Custom Commands](../custom-commands/index.md).

### `Player`

| Function | Permission | Result |
| --- | --- | --- |
| `Player.isFlying()` | None | Current flight state. |
| `Player.isInstaMine()` | None | Current instant-mining state. |
| `Player.setFlying(boolean)` | `player.cheats` | Changes flight state. |
| `Player.setInstaMine(boolean)` | `player.cheats` | Changes instant-mining state. |
| `Player.giveItem(itemId, count)` | `player.cheats` | Adds items and returns the number actually added. Count defaults to 1 and is clamped to at least 1. |

### `World`

| Function | Permission | Result |
| --- | --- | --- |
| `World.getRenderDistance()` | None | Current render distance. |
| `World.setBlock(x, y, z, blockId)` | `world.modify` | Sets a registered block; returns false for an unknown block ID or failed placement. |
| `World.vaporizeChunk(value)` | `world.modify` | Attempts to remove the currently targeted chunk. The current implementation does not use the argument. |

### `Renderer`

| Function | Permission | Result |
| --- | --- | --- |
| `Renderer.flushGPU()` | `renderer.control` | Requests a safe GPU flush; it is not a synchronous immediate flush. |
| `Renderer.setHitboxes(boolean)` | `renderer.control` | Shows or hides hitboxes. |

### `System`

| Function | Permission | Result |
| --- | --- | --- |
| `System.clearCache()` | `system.io` | Clears the cache and returns the number of deleted files. |
| `System.openAppFolder()` | `system.io` | Opens the app folder and returns whether the operation succeeded. |

## Capability reference

Capabilities are declared in `Permissions.json`. They gate the lowercase namespaces and restricted standard-library operations.

### Permission discipline

A capability is not a badge, an upgrade, or a way to make your mod feel powerful. It is a boundary the player is being asked to let your code cross.

Request only what the code actually needs:

- Reading world state does not justify `world.modify`.
- Reading player state does not justify `player.modify`.
- Registering content does not justify the danger-tier quota override.
- Writing inside your own mod data directory does not justify access to the app's files or other mods' directories.
- A feature you might add someday does not justify any permission today.

If you remove a feature, remove the capability it no longer needs. If an API call is optional, request its capability only when the feature is enabled if the implementation supports that design; otherwise explain the requirement clearly and keep the declared set minimal.

**Do not make the player approve permissions your mod never uses.** That is not cautious engineering. It is permission hoarding, and it trains users to click through consent prompts without thinking. The whole point of a permission system is that the prompt means something.

The tables below are the contract: use them to identify the exact capability required by each operation. Do not guess, and do not copy permissions from unrelated mods.

| Capability | Tier | Access |
| --- | --- | --- |
| `world.read` | Normal | Read blocks, intended lighting, block data, and nearby entity snapshots. |
| `world.modify` | Normal | Modify blocks and block data; spawn supported entities. |
| `player.read` | Normal | Read player position, held item, and attributes. |
| `player.modify` | Normal | Change player attribute base values and modifiers. |
| `camera.read` | Normal | Read camera position, look direction, and targeted-block information. |
| `content.register` | Normal | Stage validated dynamic content for a later startup. |
| `files.io` | Normal | Read/write inside this mod's data directory. |
| `files.io.extra` | Normal | Read/write inside the app's files directory. |
| `files.io.othermods` | Normal | Read/write across mod directories. |
| `settings.read` | Normal | Read ordinary settings. |
| `os.info.read` | Normal | Read safe OS/runtime information. |
| `game.info.read` | Normal | Read basic game/runtime state. |
| `logs.write` | Normal | Write this mod's own log. |
| `logs.read` | Normal | Read this mod's stored log. |
| `logs.read.live` | Normal | Read this mod's live log buffer. |
| `ui.alert` | Normal | Display bounded in-game toast alerts. |
| `os.quit` | Warning | Request graceful application shutdown through `os.exit()`. |
| `settings.modify` | Warning | Modify validated ordinary settings. |
| `settings.debug.read` | Warning | Read debug settings. |
| `game.info.full.read` | Warning | Read extended runtime, renderer, world, and registry telemetry. |
| `settings.debug.modify` | Danger | Modify non-protected debug settings. |
| `logcat.read.live` | Danger | Read filtered live Android Logcat output. |
| `files.io.pleaseNitrousIWantSymlinksINeedThemPlease` | Danger | Disable path-confinement and symlink checks. |
| `content.pleaseNitrousMoreProgrammaticContent` | Danger | Raise dynamic-content limits to 500 files and 2 MiB per definition. |
| `content.pleaseNitrousMoreScratchpad` | Danger | Raise the mod-global scratchpad size limit to 32 MiB. |
| `reallypowerfuldonotconsentifyouwantsocialsecurity.ibegyounitrousirequirethisamountofpoweriamalardwhorequiresthispleasegivemeibeg` | Ultra | Permit access to protected mod-security files, in addition to a matching `files.io*` scope. |

Consent is bound to a SHA-256 hash of the normalized capability set. Normal and warning approvals persist. The two danger-tier capabilities `settings.debug.modify` and `logcat.read.live` also use persisted consent. The three escalation capabilities beginning with `files.io.pleaseNitrous` and `content.pleaseNitrous`, plus the Ultra protected-files capability, are session-only and must be approved again in a later app session. Changing the capability set requires renewed consent. Disabling a mod clears session-only grants.


### Audio capabilities

Audio functions are exposed through the global `audio` table. The complete function reference and examples are in the [Audio Modding API](../audio/index.md).

| Capability | Tier | Access |
| --- | --- | --- |
| `audio.play` | Normal | Play/stop one-shot sounds and stop all sounds owned by the mod. |
| `audio.loop` | Normal | Start, update, and stop loops. |
| `audio.music` | Normal | Control music playback and inspect music state. |
| `audio.control` | Normal | Read and change master/category volume. |
| `audio.query` | Normal | Query the mod's own voices, sound metadata, formats, and sample rate. |
| `audio.register` | Normal | Register/unregister sounds owned by the mod. |
| `audio.nullifyATC` | Normal | Override ATC for the mod's own handles. |
| `audio.pleaseNitrousIWantToDisfigureOtherModsSounds` | Lower | Control other mods' handles; does not permit cross-mod listing. |
| `audio.pleaseNitrousIWantToSeeOtherModsSounds` | Lower | List all active voices; does not permit cross-mod control. |
| `audio.moreAudioBudget` | Lower | Increase a mixer extension's Lua instruction budget. |
| `audio.pleaseNitrousINeedToNullifyATCIBeg` | Upper | Disable ATC globally for the current runtime. |
| `audio.pleaseNitrousINeedPerSampleLuaIBeg` | Upper | Permit per-sample Lua mixer extensions. |
| `engine.audio.atc.observe` | Engine / Normal | Observe ATC state and thresholds. |
| `engine.audio.atc.configure` | Engine / Warning | Configure ATC thresholds. |
| `engine.audio.atc.override` | Engine / Danger | Apply engine-level per-handle ATC overrides. |
| `engine.audio.voice_budget.configure` | Engine / Warning | Configure voice budget and inspect allocation. |
| `engine.audio.mixer.configure` | Engine / Warning | Configure and inspect mixer settings. |
| `engine.audio.mixer.extension` | Engine / Danger | Register and inspect bounded mixer extensions. |

The two Lower cross-mod permissions are independent. Global ATC disable and per-sample Lua processing are Upper, session-only grants. All `engine.audio.*` operations require `type: engine` in the mod manifest as well as the matching capability. See the audio reference for ownership rules and exact API behavior.

## File and operating-system libraries

The restricted `io` library supports file access through `io.open` only when an applicable `files.io...` capability is granted. Relative paths are resolved from the mod's own data directory. Access outside that directory requires the matching broader capability. Without the symlink capability, the runtime validates opened paths and rejects symlink traversal.

`io.stdin`, `io.tmpfile()`, and `io.popen()` are disabled. Standard output/error are dummy streams, not general file handles.

The restricted `os` library keeps safe date/time helpers. `os.getInfo()` and its alias `os.info()` require `os.info.read` and return the safe OS information table described above. `os.exit()` requires `os.quit` and requests graceful application shutdown. Shell execution and OS environment/filesystem mutation functions such as `os.execute`, `os.getenv`, `os.remove`, `os.rename`, and `os.tmpname` are disabled.

## Legacy protected permissions

The older capitalized APIs use these permission names in `permissions.yml`:

| Permission | Protected operations |
| --- | --- |
| `settings.vanilla.write` | Updating vanilla settings. |
| `commands.execute` | `Commands.execute`. |
| `player.cheats` | `Player.setFlying`, `Player.setInstaMine`, `Player.giveItem`. |
| `world.modify` | `World.setBlock`, `World.vaporizeChunk`. |
| `renderer.control` | `Renderer.flushGPU`, `Renderer.setHitboxes`. |
| `system.io` | `System.clearCache`, `System.openAppFolder`. |

Declaring a legacy permission does not automatically grant it. The protected-permission manager combines declarations with static source inspection and user approval. Detected protected calls missing from `permissions.yml` are reported as undeclared; approving only the declared set does not grant those missing permissions.

The source inspector is a lightweight pattern scan, not a complete security audit. The runtime checks permissions again when protected functions are called. Only install mods you trust.

## Current limitations

- Lua mods do not expose a general event bus or arbitrary engine/Kotlin objects.
- Lua cannot register Kotlin `Command` implementations. `Commands.execute` only dispatches commands that already exist.
- Dynamic content is staged for a later registry bootstrap; it does not hot-register into the active session.
- `world.spawnEntity` can only create entity types known to the entity persistence registry.
- The API and permission model are under active development.

## Implementation references

All links below point to the same Tessellate source revision used for this page.

- [LuaModRuntime.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/app/src/main/java/com/nitrous/tessellate/modding/LuaModRuntime.kt)
- [ModCapabilities.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/core/src/main/java/com/nitrous/tessellate/modding/ModCapabilities.kt)
- [ModPermissions.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/core/src/main/java/com/nitrous/tessellate/modding/ModPermissions.kt)
- [TessellateIoLib.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/app/src/main/java/com/nitrous/tessellate/modding/TessellateIoLib.kt)
- [TessellateOsLib.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/app/src/main/java/com/nitrous/tessellate/modding/TessellateOsLib.kt)
- [SettingModels.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/core/src/main/java/com/nitrous/tessellate/settings/SettingModels.kt)
