# Addon and Hook API

Checked against [Tessellate source commit `eb7a0c7`](https://github.com/TessellateEngine/Tessellate/tree/eb7a0c7265b089161d3f8f92a78e2fc664c184ed).

The addon model is target-bound. An addon declares a capability grant for a specific target mod, and the runtime checks the target identity and resource owner again when the operation is invoked.

## Capability matrix

There are five addon namespaces and four verbs:

| Namespace | Add | Modify | Remove | Intercept |
| --- | --- | --- | --- | --- |
| `content` | `addon.content.add` | `addon.content.modify` | `addon.content.remove` | `addon.content.intercept` |
| `settings` | `addon.settings.add` | `addon.settings.modify` | `addon.settings.remove` | `addon.settings.intercept` |
| `worldgen` | `addon.worldgen.add` | `addon.worldgen.modify` | `addon.worldgen.remove` | `addon.worldgen.intercept` |
| `audio` | `addon.audio.add` | `addon.audio.modify` | `addon.audio.remove` | `addon.audio.intercept` |
| `scratchpad` | `addon.scratchpad.add` | `addon.scratchpad.modify` | `addon.scratchpad.remove` | `addon.scratchpad.intercept` |

Add/modify/remove are Addon reach, Normal tier. Intercept is Addon reach, Warning tier. `addon.settings.strikeThrough` is a separate Addon/Normal capability.

These identifiers define the authorization model. They do not imply that every namespace exposes a generic CRUD function. The Lua surface currently provides specific operations: `checkAccess`, interception registration, settings strike-through, and scratchpad removal. Resource mutation must go through a supported operation/hook integration.

## Declare target-bound grants

Use root-level `Permissions.json`:

~~~json
{
  "permissions": [
    {
      "id": "addon.content.modify",
      "targetModId": "target_mod",
      "reason": "Adjust a resource owned by target_mod."
    },
    {
      "id": "addon.content.intercept",
      "targetModId": "target_mod"
    }
  ]
}
~~~

`target` is accepted as an alias for `targetModId`. The optional `force: true` field allows a grant to be active before its target loads. Without force, a grant for an absent target remains delayed.

The target is immutable for the lifetime of the grant. The runtime checks:

1. The addon holds the requested capability.
2. The grant is bound to the requested target ID.
3. The grant is active for the target's current stable identity.
4. The actual resource owner matches the declared target.

If a different mod reuses the same textual ID, it does not inherit the old grant. Target unload deactivates grants and removes that target's hook declarations/interceptors. A later target can reactivate a grant only if its stable identity matches.

## Check access

Each namespace exposes:

~~~lua
local result = addon.content.checkAccess("modify", "target_mod")
if not result.ok then
    print(result.code, result.detail)
end
~~~

The first argument is one of `add`, `modify`, `remove`, or `intercept`. The second is the target mod ID. The function checks the grant; it does not itself mutate the target's resource.

## Hook declaration and interception

A host mod declares its own hook point:

~~~lua
mod.declareHook("content", "before_register", function(args)
    -- Default handler owned by this mod.
    return { action = "observe" }
end)
~~~

An addon with a matching target-bound intercept grant registers:

~~~lua
addon.content.intercept.register(
    "target_mod",
    "before_register",
    function(args)
        -- Inspect or return a supported interception result.
        return { action = "observe" }
    end
)
~~~

The namespaces are `content`, `settings`, `worldgen`, `audio`, and `scratchpad`. Hook names are normalized to lowercase. Registering an interceptor for an undeclared hook fails with `HOOK_NOT_DECLARED`.

Typed hook payloads are namespace-specific:

| Namespace | Payload fields |
| --- | --- |
| Content | `blockId`, `x`, `y`, `z` |
| Settings | `settingId`, `oldValue`, `newValue` |
| Worldgen | `passId`, `stage`, `chunkX`, `chunkZ` |
| Audio | `soundId`, `handle` |
| Scratchpad | `key`, `value` |

Interceptors can observe, modify, or cancel. A cancellation aborts hook dispatch. Multiple addons intercepting the same target hook have no ordering guarantee. Do not build correctness around addon execution order.

## Settings strike-through

`addon.settings.strikeThrough(targetModId, targetType, targetId, reason?)` uses the `addon.settings.strikeThrough` grant. `targetType` is `tab`, `section`, or `setting`. It still passes through the settings strike-through manager's reach checks; an addon grant does not bypass the separate vanilla/other-mod scope rules.

## Scratchpad removal

`addon.scratchpad.remove(targetModId, key, expectedValue?)` removes one key from a target mod's loaded scratchpad. When `expectedValue` is supplied, removal occurs only if the current value matches. This is deliberately key- and value-bound; it is not a general write handle to another mod's scratchpad.

## Mod identity and lifecycle queries

The `addon.info.get(targetModId)` query returns declared hooks and connected addons for a target. It requires the target-bound `addon.info.read` capability in `Permissions.json`; it is distinct from `addon.<namespace>.checkAccess` and does not grant resource mutation.

The `mod` namespace also exposes:

- `mod.isLoaded(modId?)`
- `mod.getLoadedMods()`
- `mod.getOwnIdentity()`
- `mod.getNativeCapabilities()`
- `mod.getCapabilities()`
- `mod.getDependents()`
- `mod.isEnabled(modId)`

The first two are ungated Self/Normal queries. Identity and capability introspection requires `mod.self.read`. `getNativeCapabilities` reports declared capabilities; `getCapabilities` reports effective granted capabilities.

## Compatibility and dependencies

Manifest dependencies are fail-closed: a required dependency must be available for the dependent mod to load. Soft compatibility is separate from hard dependency requirements. Use `mod.isLoaded` for runtime presence checks; do not treat a soft-compat declaration as a guaranteed dependency.

## Source references

- [AddonManager.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/core/src/main/java/com/nitrous/tessellate/modding/AddonManager.kt)
- [LuaToastAndAddonApi.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/modding/LuaToastAndAddonApi.kt)
- [ModCapabilities.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/core/src/main/java/com/nitrous/tessellate/modding/ModCapabilities.kt)
