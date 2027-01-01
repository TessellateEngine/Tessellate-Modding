# LuaKT Modding API

This reference is checked against [Tessellate source commit `eb7a0c7`](https://github.com/TessellateEngine/Tessellate/tree/eb7a0c7265b089161d3f8f92a78e2fc664c184ed). The runtime is a maintained LuaJ-derived LuaKT environment with Tessellate-specific APIs, instruction metering, per-script environments, capability checks, and bounded persistence.

For package discovery and permissions, see [Mod Packages and Permissions](../mod-packages/index.md). Dedicated references cover [Settings](../settings/index.md), [Worldgen](../worldgen/index.md), [Addons and hooks](../addons/index.md), and [Audio](../audio/index.md).

## Runtime model

Each discovered Lua script receives an isolated Lua environment and callback state. Its top-level chunk runs during mod loading. `tessellate.onLoad` callbacks run after the top-level chunk. Runtime callbacks are dispatched deterministically by mod ID and then script order.

Each top-level chunk and each callback receives a fresh **500-instruction budget**. A script that exceeds its budget or throws an ordinary runtime error is killed and its callbacks are cleared. A critical script (`core: true` in the manifest or `tessellate.iAmCritical()`) disables its entire mod after a non-permission runtime failure. Permission denials do not by themselves disable a critical mod.

The standard-library allowlist is Base, String, Math, Table, Coroutine, Bit32, and Tessellate's restricted `os` and `io` libraries. The runtime does not expose `dofile`, `loadfile`, `package`, `require`, `luajava`, or `debug`.

## Global namespace index

| Global | Purpose |
| --- | --- |
| `world` | Read and modify blocks/data, query nearby entities, fill regions, and subscribe to world events. |
| `worldgen` | Register and order generation passes, write into the active generation chunk, query pipeline state, and receive completion callbacks. |
| `player` | Read player state and attributes, modify attributes, and subscribe to player events. |
| `camera` | Read camera position/direction and the WAWLA targeted-block snapshot. |
| `clouds` | Read and modify cloud drift, render tier, and weather variant. |
| `settings` | Read/write existing settings, register mod settings, query settings metadata, and observe strike state. |
| `game` | Read game information, runtime capability state, and device/memory/thermal diagnostics. |
| `simd` | Query and enable/disable eligible runtime SIMD kernel paths. |
| `logging` | Write/read mod logs, post alerts, inspect filtered Logcat, and adjust log levels. |
| `benchmark` | Query the latest benchmark and request/cancel recalibration. |
| `audio` | Play, query, register, and control audio. See the dedicated audio reference. |
| `ui` | Display and manage structured Toasty notifications and Debug HUD lines. |
| `addon` | Use target-bound addon operations for supported resource namespaces. |
| `mod` | Declare mod type/capabilities, query mod identity/load state, and declare/fire hooks. |
| `content` | Query registered content identities/descriptors and observe registrations. |
| `engine` | Read engine-level diagnostics; requires an Engine mod and Engine-tier consent. |
| `files` | List/delete files through the same path authorizer as restricted `io`. |
| `tessellate` | Lifecycle callbacks, dynamic content registration, scratchpads, critical-script declaration, and startup timings. |
| `os` / `io` | Restricted standard libraries with invocation-time capability checks. |

All APIs are lowercase. The old capitalized `Settings`, `Commands`, `Player`, `World`, `Renderer`, and `System` namespaces were removed. There is no source-text permission scanner or `permissions.yml` grant path.

## Lifecycle callbacks

~~~lua
tessellate.onLoad(function()
    print("Loaded")
end)

tessellate.onTick(function(deltaTimeSeconds)
    -- Delta time is seconds.
end)

tessellate.onBlockBroken(function(x, y, z, blockId)
    print("Broken:", blockId, x, y, z)
end)

tessellate.onPlayerInteract(function(x, y, z, face, itemId)
    -- Return false to cancel the interaction.
    return true
end)

tessellate.onUnload(function()
    -- Runtime lifecycle callback.
end)
~~~

Available lifecycle registrations:

- `tessellate.onLoad(callback)`
- `tessellate.onTick(callback)`
- `tessellate.onBlockBroken(callback)`
- `tessellate.onPlayerInteract(callback)`
- `tessellate.onUnload(callback)`
- `tessellate.onReload(callback)`
- `tessellate.onResolve(callback)`

The first four are script callbacks. The final three are mod lifecycle callbacks. Callback registration does not require a capability.

## world

| Function | Capability | Notes |
| --- | --- | --- |
| `world.getBlock(x, y, z)` | `world.read` | Returns the block identifier. |
| `world.getIntendedLight(x, y, z)` | `world.read` | Reads intended/logical light. |
| `world.getEntitiesInRadius(x, y, z, radius)` | `world.read` | Returns copied entity snapshots, not live Kotlin objects. |
| `world.getBlockData(x, y, z)` | `world.read` | Returns block data or nil. |
| `world.setBlock(x, y, z, blockId)` | `world.modify` | Runtime block mutation. |
| `world.fill(options)` | `world.modify` | Validated box/sphere fill operation. |
| `world.spawnEntity(typeId, x, y, z, extraData)` | `world.modify` | Resolves registered, serializable entity types. |
| `world.setBlockData(x, y, z, key, value)` | `world.modify` | Writes one typed field. |
| `world.setBlockData(x, y, z, table)` | `world.modify` | Writes multiple fields. |
| `world.getTickRate()` | `world.simulation.read` | Configured simulation tick rate. |
| `world.getCurrentTPS()` | `world.simulation.read` | Current measured TPS. |
| `world.getLightingMode()` | `world.simulation.read` | Current lighting mode. |
| `world.getSimulationState()` | `world.simulation.read` | Simulation state snapshot. |
| `world.isChunkLoaded(cx, cz)` | `world.simulation.read` | Loaded chunk-column query. |
| `world.getDimension()` | `world.simulation.read` | Current dimension ID. |

Entity snapshots contain `typeId`, position, velocity, and distance. Item-drop snapshots additionally contain `itemId` and `count`. A snapshot is copied data; it is not a mutable entity reference.

### World events

- `world.onBlockChanged({ chunkRadius = n }, callback)`
- `world.onBlockChanged({ blockRadius = n }, callback)`
- `world.onChunkLoaded(callback)`
- `world.onChunkUnloaded(callback)`

Capabilities: `world.event.blockChanged` for block-change subscriptions; `world.event.chunk` for chunk subscriptions. The block-change subscription requires a non-negative radius. Subscriber limits are enforced.

## player

| Function | Capability | Notes |
| --- | --- | --- |
| `player.getPosition()` | `player.read` | `{ x, y, z }`. |
| `player.getHeldItem()` | `player.read` | Held item ID, display name, and count. |
| `player.getAttribute(key)` | `player.read` | Returns the final computed attribute value. |
| `player.setAttribute(key, value)` | `player.modify` | Changes the base value and returns the resulting value. |
| `player.addModifier(key, definition)` | `player.modify` | Adds an attribute modifier. |
| `player.removeModifier(key, modifierId)` | `player.modify` | Removes a modifier by ID. |
| `player.onMove(callback)` | `player.event` | Subscribes to player movement events. |
| `player.onDamage(callback)` | `player.event` | Registered as a stub until Survival Core wires damage dispatch. |

A modifier definition uses `id`, `value`, `operation`, and optional `durationSeconds` (the alias `duration` is accepted). Operations are `ADD`, `MULTIPLY_BASE`, and `MULTIPLY_TOTAL`. Values and durations must be finite.

~~~lua
player.addModifier("walk_speed", {
    id = "hello_mod:temporary_speed",
    value = 0.2,
    operation = "ADD",
    durationSeconds = 10
})
~~~

## camera

| Function | Capability | Notes |
| --- | --- | --- |
| `camera.getPosition()` | `camera.read` | Camera eye position. |
| `camera.getLookDirection()` | `camera.read` | Direction vector plus yaw and pitch. |
| `camera.wawla()` | `camera.read` | Snapshot of the currently targeted block. |

The WAWLA snapshot contains `revision` and `hit`. When `hit` is true, it also includes block ID, coordinates, face, distance, hardness, required power, and available block data.

## clouds

The global `clouds` table currently exposes:

- `clouds.setDirection(dx, dz, speed)`: updates cloud drift direction and speed. Non-numeric arguments retain the current corresponding value.
- `clouds.setTier(tier)`: changes the cloud render tier and returns its wire ID.
- `clouds.setWeather(variant)`: changes the cloud weather variant and returns its wire ID.
- `clouds.getConfig()`: returns the current tier, weather, drift direction, speed, altitude, and distance settings.

**Implementation note:** these functions currently do not perform a Lua capability check. Treat them as global renderer controls, not as an example of the normal least-privilege API pattern. This is worth tightening in the engine if mod access should be permission-gated.

## tessellate

| Function | Capability | Notes |
| --- | --- | --- |
| `tessellate.registerContent(jsonString)` | `content.register` | Validates and persists a JSON content definition for a later registry bootstrap. Not hot registration. |
| `tessellate.getScratchpad()` / `saveScratchpad()` | None | Mod-global persistent scratchpad. |
| `tessellate.getWorldScratchpad()` / `saveWorldScratchpad()` | None | Per-world persistent scratchpad. |
| `tessellate.iAmCritical()` | None | Marks the current script as critical. |
| `tessellate.getStartupTimings()` | `tessellate.startup.read` | Startup timing and cache outcome snapshot. |

Scratchpads accept JSON-compatible booleans, finite numbers, strings, and nested tables. Cycles, unsupported values, excessive nesting, and excessive entry counts are rejected. Default mod scratchpad limits are 4 MiB, 32 levels, and 10,000 entries. The escalation `content.pleaseNitrousMoreScratchpad` raises the size budget.

Dynamic content is written to the engine's persistent dynamic-content directory and loaded on a later bootstrap. IDs must use the registering mod's namespace. Duplicate IDs are rejected. Default registration limits are 50 files per mod per session and 256 KiB per definition; `content.pleaseNitrousMoreProgrammaticContent` raises those limits. See [Adding an Item](../content/items/index.md).

## settings

The lowercase `settings` namespace has two related systems:

- Existing engine setting read/write: `get`, `set`, and `list`.
- Mod-owned settings registration and introspection: see [Settings API](../settings/index.md).

Existing settings:

| Function | Capability |
| --- | --- |
| `settings.get(id)` | `settings.read` or `settings.debug.read`, depending on setting. |
| `settings.set(id, value)` | `settings.modify` or `settings.debug.modify`, depending on setting. |
| `settings.list(scope)` | `settings.read`, `settings.debug.read`, or both for `all`. |

`scope` is `ordinary` (default), `debug`, or `all`. Protected controls cannot be written through the API. A mod cannot modify another mod's registered setting.

## game and logging

`game.getInfo()` requires `game.info.read` and returns basic version/platform/runtime state. `game.getFullInfo()` requires `game.info.full.read` and adds renderer, world, settings, and registry telemetry. `game.getCapabilities()` requires `game.capabilities.read` and returns platform, API level, audio capabilities, and SIMD per-path state. `game.getDiagnostics()` requires `game.diagnostics.read` and returns memory, thermal-source, and device snapshots.

`logging` functions:

| Function | Capability |
| --- | --- |
| `logging.info(message)`, `warn(message)`, `error(message)` | `logs.write` |
| `logging.read(maxLines)` | `logs.read` |
| `logging.readLive(maxLines)` | `logs.read.live` |
| `logging.alert(message)` | `ui.alert` |
| `logging.readLogcat(maxLines)` | `logcat.read.live` |
| `logging.getLevel()` | `logging.level.read` |
| `logging.setLevel(level)` | `logging.level.modify` |
| `logging.setGlobalLevel(level)` | `logging.level.modify.all` |

Mod logs are isolated by mod. Logcat is a filtered diagnostic view and should not be treated as a complete privacy scrubber.

## benchmark

- `benchmark.getLastResult()` and `benchmark.getStaleness()`: `benchmark.query`.
- `benchmark.cancel()` and `benchmark.trigger(scope)`: `benchmark.cancel`.

The trigger scope accepts `everything` / `all` or `audio` / `audio_only`. Benchmark recalibration may be unavailable while a world session is active.

## simd

- `simd.getCapability(path?)`: returns one path or the full capability map.
- `simd.enable(path?)`: enables one eligible path or all eligible paths.
- `simd.disable(path?)`: disables one path or all paths.

Capability records include `compiledIn`, `deviceSupports`, `available`, `enabled`, `active`, `deferred`, `cpuRequirement`, and optional `reason`. Deferred or unsupported paths are not made available merely because a mod asks to enable them.

## ui.toast

Toasty is exposed under `ui.toast`:

- `ui.toast.show(jsonString)`
- `ui.toast.dismiss(handle)`
- `ui.toast.dismissAll()`
- `ui.toast.getQueue()`

All operations require `ui.toast`. `show` accepts a JSON string and returns an API result, including a handle on success. The queue is bounded and category-aware. See the Toasty implementation in [LuaToastAndAddonApi.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/modding/LuaToastAndAddonApi.kt).

## mod and addon

`mod` exposes:

- `mod.manifest({ type = "content" | "engine", capabilities = { ... } })`
- `mod.isLoaded(modId?)`, `mod.getLoadedMods()`
- `mod.declareHook(namespace, hookName, defaultCallback?)`
- `mod.fireHook(namespace, hookName, data)`
- `mod.getOwnIdentity()`, `getNativeCapabilities()`, `getCapabilities()`, `getDependents()`, `isEnabled(modId)`

Identity/capability introspection requires `mod.self.read`. Loaded-mod queries are ungated Self/Normal queries. The addon namespace is described in [Addon and Hook API](../addons/index.md).


## SIMD

The global `simd` table exposes three operations:

| Function | Result |
| --- | --- |
| `simd.getCapability(path?)` | QueryResult containing one path's state, or a map of all paths when omitted. |
| `simd.enable(path?)` | ApiResult enabling one path, or the default/all-path selection when omitted. |
| `simd.disable(path?)` | ApiResult disabling one path, or the default/all-path selection when omitted. |

A capability record contains `path`, `compiledIn`, `deviceSupports`, `available`, `cpuRequirement`, `enabled`, `active`, and `deferred`; `reason` is present when the dispatcher supplies one. Enabling a path does not make unsupported or uncompiled code available. SIMD state is controlled through the dispatcher, not by loading arbitrary native libraries from Lua.

## Debug HUD

The `ui.debugHud` table requires `ui.debugHud`:

- `addLine(providerId, column, source, placement?, anchorOrSlot?, cadence?)`
- `removeLine(providerId)`
- `hideVanillaLine(lineId)`
- `restoreVanillaLine(lineId)`
- `clear()`

`column` is `left` or `right` (default `left`). `source` may be a string, an array/table of strings, or a callback returning a string or table. `placement` is `before`, `after` (default), or `slot`. The fifth argument is an anchor line ID for before/after placement or a non-negative slot index for slot placement. `cadence` is `tick` (default) or `frame`/`ui`. Provider IDs are owned by the registering mod; removal and clear cannot remove another mod's provider. Registry limits apply.

## content

The `content` namespace is read-only except for its event subscription:

| Function | Capability | Notes |
| --- | --- | --- |
| `content.get(id, type)` | `content.read` | Returns a content identity or nil inside a QueryResult. |
| `content.getInfo(id, type)` | `content.read` | Returns a descriptor with type-specific fields. |
| `content.list(type?)` | `content.read` | Lists registered content; omit the type to list all supported types. |
| `content.onContentRegistered(callback)` | `content.event` | Observes content-registration events. |

The type argument uses the engine's registered content type wire names. Descriptor fields vary by type; do not assume all content categories share one schema.

## Additional world, player, and worldgen APIs

- `world.getDistanceTier(x, y, z)` requires `world.simulation.read`.
- `world.getDimension()` requires `world.simulation.read` and returns `{ id, buildMin, buildMax }`.
- `world.onChunkGenerated(callback)` and `world.onLodUpdated(callback)` require `world.event.chunk`.
- `player.getAttributeInfo(key)` requires `player.attribute.read` and returns base/final values, bounds, and active modifiers.
- `player.onAttributeChanged(key, callback)` requires `player.event`.
- `worldgen.getChunkRevision(cx, cz)` requires `worldgen.query`.
- `worldgen.invalidateLod(cx, cz)` requires `worldgen.lod.invalidate`.
- `worldgen.onLodInvalidated(callback)` requires `worldgen.event`.

## Settings islands

In addition to tab/section/setting registration:

- `settings.registerIsland(tableOrJson)` and `settings.registerTab(tableOrJson)` require `settings.island.register`.
- `settings.getIsland(islandId?)` and `settings.onIslandChanged(callback)` require `settings.island.read`.

The Lua-table and JSON-string forms use the same schema. A mod may register tabs only in an island it owns.

## Engine and files

- `engine.getDiagnostics()` requires both `type: engine` and `engine.diagnostics.read`. It returns engine-level tick-cost and subsystem-memory snapshots.
- `files.list(path?)` and `files.delete(path)` require `files.io` and pass through `ModFilesystemAuthorizer`. They do not bypass path scope, symlink checks, or protected-file rules.

## Additional events and introspection

- `mod.getInfo()` and `mod.onConsentChanged(callback)` require `mod.self.read`.
- `addon.info.get(targetModId)` requires the target-bound `addon.info.read` grant for that target and returns its declared hooks and connected addons.
- `audio.getVoiceTier()` requires `audio.query`.
- `audio.onVoiceTierChanged(callback)` and `audio.onAtcCull(callback)` require `audio.event`.

## Result conventions

Operations that return an `ApiResult` table use:

~~~lua
{ ok = true, code = 0 }
~~~

Failure tables may include `detail`. Query operations use `QueryResult`-style tables:

~~~lua
{ ok = true, code = 0, data = ... }
~~~

or:

~~~lua
{ ok = false, code = 123, detail = "..." }
~~~

Worldgen hot-path writer functions are intentionally different: `worldgen.writeBlock`, `writeBlocks`, `writeRegion`, and `getBlockOut` return a bare integer code to avoid allocating result tables per write/query. A zero code means success. Do not treat diagnostic `detail` text as a stable branch key; branch on `ok` and `code`.

## Source references

- [LuaModRuntime.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/modding/LuaModRuntime.kt)
- [LuaApiCompletionBridge.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/modding/LuaApiCompletionBridge.kt)
- [LuaWorldgenApi.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/modding/LuaWorldgenApi.kt)
- [LuaSimdApi.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/modding/LuaSimdApi.kt)
