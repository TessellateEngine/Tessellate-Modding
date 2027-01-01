# Mod Packages and Permissions

This page describes the current package scanner and capability-consent system. It is checked against [Tessellate source commit `eb7a0c7`](https://github.com/TessellateEngine/Tessellate/tree/eb7a0c7265b089161d3f8f92a78e2fc664c184ed).

## Package formats and install location

Tessellate accepts a folder package, a `.zip` archive, or a `.tmod` archive. A `.tmod` is ZIP-compatible and is read without extracting the whole archive.

On Android, packages are scanned from:

~~~text
Android/data/com.nitrous.tessellate/files/mods/
~~~

Only direct children of `mods/` are considered. Normal folder packages need `manifest.yml`; archives must contain the manifest at the archive root or one directory below it. A compatibility fallback also loads direct-child folders containing `.lua` files but no manifest as legacy script-only mods. Those legacy folders do not have normal manifest metadata or a declared permission file, so new mods should use the manifest package format.

## Manifest

~~~yaml
id: example_mod
name: Example Mod
version: 1.0.0
author: Example Author
description: A small example mod.
type: content
icon: icon.png

links:
  source: https://example.invalid/source
  issues: https://example.invalid/issues

dependencies:
  - another_mod

scripts:
  - path: init.lua
    core: false
  - path: scripts/world.lua
    core: true
~~~

Supported fields:

| Field | Meaning |
| --- | --- |
| `id` | Required stable mod ID. `mod_id` is accepted as an alias. |
| `name` | Display name. `display_name` is accepted as an alias. |
| `version` | Informational version string; defaults to `1.0.0`. |
| `author` | Author text. `authors` is accepted as an alias. |
| `description` | Optional description. Folded and literal block scalars are supported. |
| `type` | Mod type, including `content` and `engine`. Engine audio controls require an engine mod type as well as Engine-tier consent. |
| `icon` | Optional icon path inside the package. `icon_path`, `logo`, and `logofile` are accepted aliases. |
| `stable_id` | Optional stable identity token for persisted settings ownership. `stableid` and `identity` are accepted aliases. |
| `links` | Optional label-to-URL map. |
| `dependencies` | Required mod IDs. `depends` and `requires` are aliases. |
| `scripts` | Ordered Lua script paths, optionally with a `core` flag. |

Dependencies are resolved before scripts execute. The resolver uses deterministic topological ordering and reports missing/disabled dependencies, duplicate IDs, and cycles. Version-constraint text may be retained, but the current resolver checks dependency availability by ID; it does not enforce version constraints.

If `scripts` is omitted or empty, only direct-child `.lua` files are discovered automatically. `init.lua` is sorted first. Nested scripts must be listed.

## Mod configuration file

An optional root-level `config.json` is read by the Mods screen and can expose boolean, integer, float, and string values for the player to edit. It supports flat primitive maps and structured entry schemas; see [Mod File Reference](../file-reference/index.md#configjson-and-the-mods-screen-config-ui) for examples.

Folder mods persist edits to their own `config.json`. ZIP and `.tmod` archives remain untouched; their edited values are saved as app-side overrides under `mods_config/<modId>.json`. This is not a Lua configuration namespace.

### Manifest parser scope

`manifest.yml` is parsed by Tessellate's deterministic YAML subset parser, not a general-purpose YAML implementation. It supports scalar fields, quoted values, folded/literal description blocks, nested `links` maps, inline or bullet dependency lists, and script entries with optional `core` flags. Keep manifests within those forms; YAML features outside that subset are not guaranteed to parse as expected.

## Permissions.json

The current permission file is root-level `Permissions.json`. It declares capability names; it is not the removed legacy `permissions.yml` system.

Array form:

~~~json
{
  "permissions": [
    "world.read",
    {
      "id": "player.read",
      "reason": "Display the player's current position."
    }
  ]
}
~~~

A root-level array is also accepted. The parser also accepts `capabilities` instead of `permissions`, boolean maps, and object entries with `id` or `capability`. Object entries may use `granted`, `enabled`, or `allow`; omitted means enabled. Reasons are sanitized and capped at 280 characters. Unknown capability names do not grant access.

### Target-bound addon grants

Addon capabilities require a target mod. Declare the target explicitly:

~~~json
{
  "permissions": [
    {
      "id": "addon.content.modify",
      "targetModId": "target_mod",
      "reason": "Adjust the target mod's registered content."
    },
    {
      "id": "addon.content.intercept",
      "targetModId": "target_mod"
    }
  ]
}
~~~

The aliases `target` and `targetModId` are accepted. `force: true` permits a grant to be active before the target has loaded; without it, grants for absent targets remain delayed. Target identity is bound to the grant. A different mod reusing the same textual ID does not inherit the grant.

A target-bound grant is not a generic permission to mutate arbitrary data. The API exposes specific operations and hook points; see [Addon and Hook API](../addons/index.md).

## Reach × Tier

A capability has a reach and a consent tier. Reach describes whose resources it can affect. Tier describes the risk level presented for consent.

**Reach**

| Reach | Scope |
| --- | --- |
| Self | The requesting mod's own resources or ordinary engine API surface. |
| Addon | A specific target mod, bound by `targetModId`. |
| All Other | Other mods, excluding vanilla. |
| Vanilla | Vanilla-owned resources or engine-wide controls. |

**Consent tiers**

| Tier | Meaning / examples |
| --- | --- |
| Normal | Routine, bounded APIs such as `world.read`, `player.modify`, and own-mod settings registration. |
| Warning | Broader or more consequential access, such as ordinary settings mutation, full game telemetry, and addon interception. |
| Danger | Sensitive diagnostics or changes to core settings, such as debug-setting mutation and live Logcat. |
| Lower Humiliation | Explicit escalations such as symlink bypass, expanded content/scratchpad budgets, cross-mod audio access, and maximum worldgen budgets. |
| Upper Humiliation | More extreme operations such as per-sample Lua audio processing, global ATC disablement, and cross-mod worldgen pass operations. |
| Engine | Engine-wide controls under the `engine.*` namespace. Requires an engine mod and explicit consent. |
| Ultra | Protected-file override. Requires a separate filesystem capability too; Ultra alone is not filesystem access. |

See the [complete capability reference](../capabilities/index.md) for every registered identifier and its reach/tier.

### Consent persistence

- The consent hash covers the canonical capability set and target-bound grants. Changing either invalidates the old approval.
- Normal, Warning, and Danger grants use the persisted consent hash.
- Lower/Upper Humiliation, Engine, and Ultra grants are session-only by default and prompt again in a later app session.
- The player may opt into per-mod consent persistence. That opt-in allows consent for any tier, including Engine and Ultra, to persist.
- Revoking a capability or changing the set invalidates the matching grant. Consent is scoped to one mod; another mod cannot borrow it.

Engine capabilities additionally require the mod to declare `type: engine`. These operations can alter engine-wide behavior. The user must consent before the engine mod is loaded; accepted engine changes take effect after an app restart.

## Filesystem scope and protected files

The restricted Lua `io` library requires at least one filesystem capability. The normal scopes are:

- `files.io`: this mod's own data directory.
- `files.io.extra`: the app files directory within the authorizer's allowed paths.
- `files.io.othermods`: access across mod directories.
- `files.io.pleaseNitrousIWantSymlinksINeedThemPlease`: escalated path/symlink confinement bypass.

Standard input, temporary files, and process pipes are disabled. Standard output/error are safe dummy streams; use `print` or `logging` for diagnostics.

Protected filenames include `Permissions.json`, `manifest.yml`, `granted.json`, `consent.json`, and `mod_consents.json`. Accessing them requires the Ultra capability **and** a filesystem capability. Ultra alone grants no file access.

The `os` library retains safe date/time helpers. `os.execute`, `os.getenv`, `os.remove`, `os.rename`, and `os.tmpname` are disabled. `os.exit` requires `os.quit`; `os.getInfo()` and `os.info()` require `os.info.read`.

## Scanner limits

Archive scanning streams entries and rejects unsafe paths, including traversal and absolute paths. Current limits include 2,048 entries per archive and 2 MiB uncompressed per file entry. Declared script paths are validated and must remain inside the package.

Changing a mod's enabled state does not hot-reload the current runtime. Restart Tessellate to apply it.

## Implementation references

- [ModScanner.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/modding/ModScanner.kt)
- [ModManifestParser.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/core/src/main/java/com/nitrous/tessellate/modding/ModManifestParser.kt)
- [ModCapabilities.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/core/src/main/java/com/nitrous/tessellate/modding/ModCapabilities.kt)
- [ModConsentStore.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/modding/ModConsentStore.kt)
