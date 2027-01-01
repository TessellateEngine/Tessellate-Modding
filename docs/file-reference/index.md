# Mod File Reference

Checked against [Tessellate source commit `eb7a0c7`](https://github.com/TessellateEngine/Tessellate/tree/eb7a0c7265b089161d3f8f92a78e2fc664c184ed).

This page describes files the current scanner and runtime recognize. A recognized file is not necessarily a general-purpose Lua configuration API.

## Package layout

~~~text
example_mod/
├── manifest.yml
├── Permissions.json
├── config.json
├── icon.png
├── init.lua
├── scripts/
│   └── extra.lua
└── scratchpad.json
~~~

## Package files

| File | Required? | Purpose |
| --- | --- | --- |
| `manifest.yml` | Yes for normal packages | Mod identity, metadata, dependencies, and script list. |
| `Permissions.json` | Only when capabilities are needed | Declares the newer capability system's requested access. |
| `config.json` | No | Defines entries shown in the Mods screen's Config UI. It is not exposed as a Lua `config` namespace. |
| `icon.png` | No | Optional package icon. |
| `pack_icon.png`, `logo.png` | No | Fallback icon filenames when no valid manifest icon is provided. |
| `*.lua` | At least one useful script | Lua source executed by the mod runtime. |
| `scratchpad.json` | Runtime-generated | Mod-global persistent scratchpad saved by `tessellate.saveScratchpad()`. |

The old `permissions.yml` file and capitalized legacy API permission system were removed. Do not add `permissions.yml` to new mods.

## Permissions.json

~~~json
{
  "permissions": [
    {
      "id": "world.read",
      "reason": "Display nearby block information."
    },
    "player.read"
  ]
}
~~~

Entries may be strings or objects with `id` / `capability`, optional `reason`, and optional `granted`, `enabled`, or `allow` booleans. The file also accepts `capabilities` in place of `permissions`, a root array, and boolean maps. Unknown capability names do not grant access.

Addon capabilities must be target-bound with `targetModId` (or `target`). See [Mod Packages and Permissions](../mod-packages/index.md).

## Lua scripts

The manifest's `scripts` list controls which Lua files are loaded and in what order. If omitted or empty, the scanner discovers only direct-child `.lua` files, sorts `init.lua` first, then sorts the remaining filenames. Nested scripts must be listed explicitly.

Each script receives an isolated environment and callback state. A `core: true` script is critical for mod-failure handling.


## config.json and the Mods-screen Config UI

The app reads `config.json` to build a user-editable configuration screen. It supports either a flat JSON object or a structured schema.

Flat form:

~~~json
{
  "enabled": true,
  "maxParticles": 128,
  "reachScale": 1.5,
  "greeting": "Hello"
}
~~~

Structured form:

~~~json
{
  "entries": [
    {
      "key": "enabled",
      "label": "Enable feature",
      "type": "boolean",
      "default": true,
      "value": true,
      "description": "Toggle the feature."
    },
    {
      "key": "reachScale",
      "label": "Reach scale",
      "type": "float",
      "default": 1.0,
      "value": 1.5,
      "min": 0.5,
      "max": 5.0,
      "step": 0.1
    }
  ]
}
~~~

The structured form may also be a map from setting key to an entry object. Supported value types are boolean, integer, float, and string. Numeric entries may specify `min`, `max`, and a positive `step`; labels and descriptions are optional. The UI validates/coerces edited values to the declared type and range.

Folder mods save edits back to their own `config.json`. ZIP and `.tmod` packages are never rewritten or extracted: their overrides are stored separately under the app's `mods_config/<modId>.json` directory and merged over the packaged defaults on load. This is an app UI configuration mechanism, not a Lua API.

## scratchpad.json

The runtime owns this file. Example:

~~~lua
local data = tessellate.getScratchpad()
data.exampleCounter = (data.exampleCounter or 0) + 1
tessellate.saveScratchpad()
~~~

A separate world-scoped scratchpad is available through `getWorldScratchpad()` and `saveWorldScratchpad()`.

Scratchpads accept JSON-compatible booleans, finite numbers, strings, and nested tables. Cycles, unsupported values, excessive nesting, and excessive entry counts are rejected. Default limits are 4 MiB, 32 levels deep, and 10,000 entries. The capability `content.pleaseNitrousMoreScratchpad` escalates the byte limit.

## Runtime-owned data outside the package

- Mod-global scratchpad: `mods/<modId>/scratchpad.json`.
- World-scoped scratchpad: `saves/<worldId>/mods/<modId>/scratchpad.json`.
- Mod log: `logs/mods/<modId>/mod.log`.
- Consent state: app-level `mod_consents.json`; it is not mod-owned configuration.

## Dynamic content

Registry bootstrap understands JSON content directories such as `blocks/`, `items/`, `recipes/`, `materials/`, and `worldgen/` when the application explicitly supplies those directories. The current mod package scanner does not automatically connect every package's `content/` folder to registry bootstrap.

The supported Lua route is `tessellate.registerContent(jsonString)` with `content.register`. It validates and persists a definition for a later registry bootstrap. It does not hot-register content into the running session. See [Adding an Item](../content/items/index.md).

## Restricted filesystem API

The Lua `io` library applies path confinement, symlink checks, and invocation-time authorization. Protected files include `Permissions.json`, `manifest.yml`, `granted.json`, `consent.json`, and `mod_consents.json`. Access to protected files requires both the Ultra protected-file capability and a filesystem capability.

`io.stdin`, `io.tmpfile`, and `io.popen` are disabled. The `os` library disables shell/environment/filesystem primitives such as `execute`, `getenv`, `remove`, `rename`, and `tmpname`.

## Source references

- [ModConfig.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/modding/ModConfig.kt)
- [ModScanner.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/modding/ModScanner.kt)
- [LuaModRuntime.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/modding/LuaModRuntime.kt)
- [TessellateIoLib.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/modding/TessellateIoLib.kt)
- [TessellateOsLib.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/modding/TessellateOsLib.kt)
