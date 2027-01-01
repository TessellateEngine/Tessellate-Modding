# Worldgen Lua API

Checked against [Tessellate source commit `eb7a0c7`](https://github.com/TessellateEngine/Tessellate/tree/eb7a0c7265b089161d3f8f92a78e2fc664c184ed).

Worldgen uses one ordered pass pipeline. The four stages execute in this order:

1. `terrain`
2. `features`
3. `structures`
4. `structoids`

The pipeline is resolved when a world is created. Ordering is not rebuilt independently for every chunk.

## Pass registration

`worldgen.registerPass(jsonString)` requires `worldgen.pass.register`. It accepts a JSON object containing:

| Field | Meaning |
| --- | --- |
| `id` | Required local pass ID. The runtime namespaces it under the registering mod. |
| `stage` | One of `terrain`, `features`, `structures`, or `structoids`. |
| `verb` | `create` or `modify`. Intercept is not a worldgen pass verb. |
| `before` | Optional pass IDs this pass must precede. |
| `after` | Optional pass IDs this pass must follow. |
| `onlyBlocks` | Optional block-ID allowlist. |
| `exceptBlocks` | Optional block-ID denylist. |
| `forceStructures` | Whether this pass may override structure-protected blocks. Defaults to false. |

The JSON fields `only_blocks`, `except_blocks`, and `force_structures` are accepted aliases. Pass IDs are namespaced as `mod_id:pass_id`. A mod cannot register a pass under another mod's namespace.

Declaring `before` or `after` requires `worldgen.order.declare`. The Lua registration function accepts JSON text; it does not accept a Lua callback or a live Kotlin `WorldGenPass` instance. The writer API is a separate, scoped interface available only when an active worldgen writer exists.

## Ordering and conflicts

- `worldgen.setOrdering(passId, { before = {...}, after = {...} })` changes ordering constraints.
- `worldgen.getOrdering(passId)` queries one pass.
- `worldgen.removeOrdering(passId)` removes the caller's ordering constraints.
- `worldgen.getCompatConflicts(stage?)` reports stage-specific compatibility conflicts.
- `worldgen.removePass(passId)` removes the caller's pass. Cross-mod removal requires the cross-mod worldgen escalation capability.

Ordering references may point to the same mod's passes or other mods' passes, subject to capability checks. Conflicts and cycles fail only the affected stage; unrelated stages can still generate. Slot fallback is used when no explicit ordering edge determines a pass's relative position.

## Active writer

Writer calls are valid only while a worldgen pass has an active writer. The writer is bounded and writes into the in-progress chunk. It does not use the ordinary runtime block mutation path.

| Function | Capability | Return |
| --- | --- | --- |
| `worldgen.writeBlock(x, y, z, blockId)` | `worldgen.write.create` or `worldgen.write.modify`, based on active pass verb | Bare integer result code. |
| `worldgen.writeBlocks(xs, ys, zs, blockIds)` | Same as above | Bare integer result code; arrays must have equal lengths. |
| `worldgen.writeRegion(x0, y0, z0, x1, y1, z1, blockId)` | Same as above | Bare integer result code. |
| `worldgen.getBlock(x, y, z)` | `worldgen.read` | Query result table. |
| `worldgen.getBlockOut(x, y, z, outTable)` | `worldgen.read` | Bare integer code; writes result fields into the caller's table on success. |

Hot-path writer calls return an integer directly to avoid allocating an `ApiResult` table per write. Zero means success. Skipped writes do not consume the pass budget. The budget resets for each pass.

The base write budget is 4,096. `worldgen.budget.extended` raises it to 32,767; `worldgen.budget.pleaseNitrousINeedMoreBudget` raises it to 65,536. Structoid pair budgets have separate escalation levels.

Structure-protected blocks are rejected unless the pass declares `forceStructures: true` and holds the relevant permission. A protected write reports a failure code, but unrelated writes in the pass can continue. Failed passes discard their own writes. Structoids commit atomically and remain hidden until committed.

## Pipeline queries

Extended runtime/pipeline introspection functions require `worldgen.query`:

- `getSeed()`
- `getChunkCoords()`, `getChunkSize()`, `getChunkBounds()`
- `getCurrentPass()`, `getCurrentStage()`
- `getStageList()`, `getStageOrder()`
- `getBudgetRemaining()`
- `getPassWriteCount(passId)`
- `getPassMetadata(passId)`
- `getPassesForStage(stage)`
- `getStructureAt(x, y, z)`
- `getStructureBounds(structureId)`
- `isStructureBlock(x, y, z)`
- `isChunkGenerated(cx, cz)`
- `getGeneratedRegions()`

The base `listPasses(stage?)`, `getOrdering(passId)`, and `getCompatConflicts(stage?)` methods are available as basic pipeline queries. Query calls return QueryResult-style objects with `ok`, `code`, `data`, and optional `detail`.

## Cancellation and completion callbacks

- `worldgen.cancelPass(passId)` requires `worldgen.cancel`. Cross-mod cancellation additionally requires the cross-mod pass capability.
- `worldgen.onPassComplete(passId, callback)` requires `worldgen.hook.register`. Callback payload: `passId`, `stage`, `writes`, `durationMs`.
- `worldgen.onStageComplete(stage, callback)` requires `worldgen.hook.register`. Callback payload: `stage`, `passesCompleted`, `durationMs`.

## LOD integration and events

The current bridge also exposes:

- `worldgen.getChunkRevision(chunkX, chunkZ)` requires `worldgen.query` and returns the latest known revision for that chunk column.
- `worldgen.invalidateLod(chunkX, chunkZ)` requires `worldgen.lod.invalidate` and queues invalidation for that column.
- `worldgen.onLodInvalidated(callback)` requires `worldgen.event` and subscribes to LOD invalidation notifications.

These calls do not register a generation pass and do not grant arbitrary access to the renderer. Use the pass pipeline for world-generation writes; use LOD invalidation only when a supported change requires the distant-view representation to be regenerated.

## Error handling

Query calls return:

~~~lua
{ ok = true, code = 0, data = ... }
~~~

Hot writer calls return a bare integer code. Branch on the numeric code; the optional diagnostic detail on non-hot operations is for humans, not a stable machine-readable identifier.

## Source references

- [LuaWorldgenApi.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/modding/LuaWorldgenApi.kt)
- [WorldgenPipelineManager.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/core/src/main/java/com/nitrous/tessellate/worldgen/WorldgenPipelineManager.kt)
- [WorldgenBulkWriter.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/core/src/main/java/com/nitrous/tessellate/worldgen/WorldgenBulkWriter.kt)
