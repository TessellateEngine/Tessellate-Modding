# Mod File Reference

This page explains the files Tessellate's mod scanner and Lua runtime currently recognize. A file being recognized does not necessarily mean it is a general-purpose configuration API.

The implementation reference is [Tessellate commit `4a3d720`](https://github.com/alert-bake/Tessellate/tree/4a3d7208bade413064af92b134bac1469ef640ea).

## Package layout

A normal folder mod can contain:

~~~text
example_mod/
├── manifest.yml
├── Permissions.json
├── permissions.yml
├── config.json
├── icon.png
├── init.lua
├── scripts/
│   └── extra.lua
└── scratchpad.json
~~~

## Files

| File | Required? | Purpose |
| --- | --- | --- |
| `manifest.yml` | Yes for normal packages | Mod identity, metadata, dependencies, and script list. |
| `Permissions.json` | Only when capabilities are needed | Declares capabilities for the newer permission system. |
| `permissions.yml` | Only when legacy protected APIs are used | Declares permissions for older capitalized Lua APIs. |
| `config.json` | No | Recognized and retained as a config payload by the mod manager. It is not automatically exposed as a Lua settings/config API. |
| `icon.png` | No | Optional package icon. |
| `pack_icon.png`, `logo.png` | No | Fallback icon filenames if no valid manifest icon is provided. |
| `*.lua` | At least one useful script | Lua source executed by the mod runtime. |
| `scratchpad.json` | Runtime-generated | Mod-global persistent Lua scratchpad saved by `tessellate.saveScratchpad()`. A separate world-scoped file is stored under `saves/<worldId>/mods/<modId>/scratchpad.json`. |

## `manifest.yml`

The manifest is the package's identity and script entry point. The required field is `id`.

~~~yaml
id: example_mod
name: Example Mod
version: 1.0.0
author: Example Author
description: A mod example.

dependencies:
  - another_mod

scripts:
  - init.lua
  - scripts/extra.lua
~~~

See [Mod Packages and Permissions](../mod-packages/index.md#manifestyml) for all fields and aliases.

## `Permissions.json`

This file declares capabilities used by the lowercase Lua APIs and restricted libraries.

~~~json
{
  "permissions": [
    {
      "id": "world.read",
      "reason": "Shows nearby block and entity information."
    },
    "content.register"
  ]
}
~~~

Capability entries may be strings or objects with an `id` (or `capability`) and an optional `reason`. Object entries default to enabled unless `granted`, `enabled`, or `allow` explicitly disables them. Reasons are sanitized and limited to 280 characters.

A capability declaration is a request, not an automatic grant. The user must approve the current capability set. That request should contain only capabilities the mod actually uses. An unused permission is not harmless padding; it is an unnecessary demand for trust. Do not add permissions for hypothetical future features, and do not request broader access when a narrower capability does the job. See the [capability reference](../lua-j/index.md#capability-reference).

## `permissions.yml`

This separate file declares legacy protected permissions for capitalized APIs:

~~~yaml
mod_id: example_mod
name: Example Mod
permissions:
  - commands.execute
  - player.cheats
~~~

Do not put newer capabilities such as `content.register` here. See [Legacy protected permissions](../lua-j/index.md#legacy-protected-permissions).

## `config.json`

The scanner recognizes this file and retains its text in the loaded mod record. The current Lua runtime does not automatically parse it into a `config` table or expose generic config read/write functions.

Do not assume that adding arbitrary keys here makes them available to your Lua scripts.

## Lua scripts

The manifest's `scripts` list controls which Lua files are loaded and in what order. If the list is omitted or empty, the scanner discovers only direct-child `.lua` files, sorts `init.lua` first, then sorts the remaining filenames.

Nested scripts such as `scripts/extra.lua` must be explicitly listed.

Each script has an isolated Lua environment and its own callback state. Use the shared persistent scratchpad when your mod needs mod-level saved data.

## `scratchpad.json`

The runtime owns this file. In Lua:

~~~lua
local data = tessellate.getScratchpad()

data.exampleCounter = (data.exampleCounter or 0) + 1

tessellate.saveScratchpad()
~~~

The scratchpad supports JSON-compatible booleans, finite numbers, strings, and nested tables. Cycles, unsupported values, and excessive nesting/entry counts are rejected. Default limits are 4 MiB serialized size, 32 levels deep, and 10,000 entries.

## Runtime-owned files outside the package

- Mod-global scratchpad: `mods/<modId>/scratchpad.json`.
- World-scoped scratchpad: `saves/<worldId>/mods/<modId>/scratchpad.json`, one per mod per world.
- Mod log: `logs/mods/<modId>/mod.log`, with a rotating bounded file and a separate in-memory live buffer.
- Consent state: app-level `mod_consents.json`; do not treat this as mod data.

The file API applies path confinement and symlink checks. The protected filenames `Permissions.json`, `manifest.yml`, `granted.json`, `consent.json`, and `mod_consents.json` are denied even when ordinary broader file scopes or the symlink-escalation capability are present. Protected-file access requires the separate Ultra-tier capability as well as a filesystem-access capability (`files.io`, `files.io.extra`, `files.io.othermods`, or the symlink-escalation capability). Ultra by itself grants no file access.

## Content files: an important current limitation

Tessellate's registry bootstrap understands JSON content directories such as `blocks/`, `items/`, `recipes/`, `materials/`, and `worldgen/`. It can read those directories from base assets and from filesystem directories explicitly passed to its `modContentDirs` bootstrap argument.

However, the current mod package scanner does not automatically connect every folder/ZIP/TMOD package's `content/` directory to that bootstrap argument. A `content/items/example.json` file placed inside an ordinary mod package is therefore **not a guaranteed working item-registration method** today.

For a Lua mod, the supported package-level route is `tessellate.registerContent(jsonString)` with the `content.register` capability. It validates and persists dynamic content for a later registry bootstrap. See [Adding an Item](../content/items/index.md).

This distinction is intentional: the docs should describe what the current loader actually wires up, not what a future content-pack integration might support.
