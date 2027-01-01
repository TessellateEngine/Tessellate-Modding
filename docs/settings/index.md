# Mod Settings API

Checked against [Tessellate source commit `eb7a0c7`](https://github.com/TessellateEngine/Tessellate/tree/eb7a0c7265b089161d3f8f92a78e2fc664c184ed).

Tessellate mod settings are organized as **Tab → Section → Setting**. A section is the registration unit. A mod can create its own settings island or register mod-owned sections inside a vanilla tab.

## Register a section

Call `settings.registerSection(jsonString)` with `settings.register.own` for your own island, or `settings.register.vanilla` when placing a section in a vanilla tab.

~~~lua
local sectionJson = [[
{
  "id": "general",
  "name": "General",
  "settings": [
    {
      "id": "enabled",
      "name": "Enabled",
      "type": "toggle",
      "default": true
    },
    {
      "id": "intensity",
      "name": "Intensity",
      "type": "slider",
      "min": 0,
      "max": 10,
      "step": 1,
      "default": 5
    }
  ]
}
]]

local result = settings.registerSection(sectionJson)
assert(result.ok, result.detail)
~~~

For an own island, omit `tab` and set `island` to the mod's own ID (or omit `island` to use that ID). Optional `islandTab` and `islandLabel` configure its placement and label. For a vanilla tab, set `tab` to a supported vanilla tab ID and omit `island`. A mod cannot register into another mod's island.

The section JSON accepts `id`, `name` or `label`, `order`, optional `island`, `islandTab`, `islandLabel`, or `tab`, and a `settings` array. IDs are normalized to lowercase and use `[a-z0-9_-]`; the final namespaced ID is `mod_id:local_id` and is limited to 128 characters. Ownership is derived from the registering mod; a JSON `owner` field cannot spoof it.

Section registration validates the entire section and all included settings before committing anything. A failed validation does not leave a partially registered section.

## Register one setting

`settings.registerSetting(jsonString)` adds a setting to an existing section owned by the calling mod. The JSON requires `section`, `id`, `name` or `label`, and `type`.

~~~json
{
  "section": "general",
  "id": "show_particles",
  "name": "Show particles",
  "type": "toggle",
  "default": true,
  "description": "Enable decorative particle effects."
}
~~~

Allowed mod control types are:

| Type | Required fields |
| --- | --- |
| `toggle` | Optional boolean `default`, defaults to false. |
| `slider` | Finite `min` and `max`; optional positive `step`, `precision`, and in-range `default`. |
| `variance` | Finite `min` and `max`; optional positive `step`; default is a range string. |
| `cycling`, `dropdown` | Non-empty `options` array of strings or `{ value, label }` objects. |
| `text_field`, `keybind`, `color_picker` | Type-specific scalar/configuration values validated by the engine. |

Mod registration deliberately excludes buttons, arbitrary custom controls, and the generic selector control. A button would expose an action surface rather than a simple persisted setting value.

## Existing settings API

- `settings.get(id)`
- `settings.set(id, value)`
- `settings.list(scope)`

These are distinct from registration. Existing setting reads require `settings.read` or `settings.debug.read`; writes require `settings.modify` or `settings.debug.modify`. The debug variants are required for debug-screen settings.

Writes are type-checked and range-checked, then persisted. Protected controls cannot be changed through Lua. A mod may modify its own registered settings but cannot modify another mod's settings.

## Introspection

The following functions require `settings.query` unless noted:

- `getTabList()`, `getTabOrder()`
- `getSections(tabId)`, `getSection(sectionId)`
- `getSettings(sectionId)`
- `getSetting(settingId)`, `getDefinition(settingId)`
- `getStrikeState(id)`, `getEffectiveState(id)`
- `getEffectiveValue(settingId)`
- `getModSettings(modId)`
- `isRegistered(id)`

`settings.getOwner(id)` requires the separate `settings.owner.read` capability. Metadata records expose IDs, labels, section/tab IDs, control type, owner, enabled state, defaults, descriptions, persistence, order, ranges, steps, and options as applicable.

## Definition mutation and enabled state

- `settings.setOwnDefinition(settingId, jsonString)` requires `settings.register.own` and can only affect the caller's own definition.
- `settings.setEnabled(settingId, enabled)` changes enabled state through the registration service and ownership checks.

A mod cannot use these methods to take ownership of another mod's settings.

## Strike-through

Strike-through is a reversible disable state, not deletion. It can target tabs, sections, or individual settings. A struck parent makes its children unusable; a struck tab cannot be opened. The state is bound to stable mod identity and persists with that identity.

Capabilities are deliberately disjoint:

| Capability | Reach | Tier | Scope |
| --- | --- | --- | --- |
| `settings.strikeThrough` | Self | Normal | Own settings island. |
| `settings.strikeThroughOtherMods` | All Other | Warning | Other mods, not vanilla. |
| `settings.strikeThroughVanilla` | Vanilla | Danger | Vanilla settings. |

The event callbacks are:

- `settings.onChange(callback)`
- `settings.onStrike(callback)`
- `settings.onUnstrike(callback)`
- `settings.onRegister(callback)`

Callbacks receive event payloads describing the affected setting/target and change. Subscriber limits apply.

## Settings islands

The Lua bridge includes a separate settings-island API:

- `settings.registerIsland(tableOrJson)` requires `settings.island.register`.
- `settings.registerTab(tableOrJson)` requires `settings.island.register`.
- `settings.getIsland(islandId?)` requires `settings.island.read`.
- `settings.onIslandChanged(callback)` requires `settings.island.read`.

The registration methods accept either a Lua table or a JSON string. Ownership is assigned by the runtime, not by an owner field supplied by the script. A mod cannot add a tab to an island owned by another mod. The query returns island metadata, tab order, and tab summaries; it is not a generic way to rewrite another mod's settings.

## References

- [ModSettingsRegistrationService.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/settings/ModSettingsRegistrationService.kt)
- [LuaModRuntime.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/modding/LuaModRuntime.kt)
- [LuaApiCompletionBridge.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/modding/LuaApiCompletionBridge.kt)
