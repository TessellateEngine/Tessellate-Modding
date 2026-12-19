# Mod Packages and Permissions

Tessellate accepts three package formats: an unpacked folder, a `.zip` archive, or a `.tmod` archive. A `.tmod` is read as a ZIP-compatible archive; it is not extracted to disk during scanning.

The implementation described here is pinned to [Tessellate source commit `57cceda`](https://github.com/alert-bake/Tessellate/tree/57cceda99c8a37dfc0f1622e7171d1fd36abfc19).

## Install location and package layout

On Android, the mod scanner uses the app's external files directory:

~~~text
Android/data/com.nitrous.tessellate/files/mods/
  example_mod/
    manifest.yml
    Permissions.json
    permissions.yml
    config.json
    icon.png
    init.lua
    scripts/
      world.lua
  another_mod.zip
  third_mod.tmod
~~~

Only direct children of the `mods/` directory are scanned as packages. A folder package must contain `manifest.yml`. ZIP and TMOD archives must contain a manifest at the archive root or one directory below it.

Legacy folders without `manifest.yml` are also supported when they contain direct-child `.lua` files. Those folders use the folder name as the mod ID and do not get the manifest-based dependency/package features.

## `manifest.yml`

The manifest is required for normal folder and archive packages. The `id` field is required. Other metadata fields have defaults.

~~~yaml
id: example_mod
name: Example Mod
version: 1.0.0
author: Example Author
description: A small example mod.
icon: icon.png

links:
  source: https://example.invalid/source
  issues: https://example.invalid/issues

dependencies:
  - another_mod
  - shared_library

scripts:
  - path: init.lua
    core: true
  - path: scripts/world.lua
    core: false
~~~

Supported fields:

| Field | Meaning |
| --- | --- |
| `id` | Required mod identifier. `mod_id` is also accepted. |
| `name` | Display name; defaults to the ID. `display_name` is also accepted. |
| `version` | Informational version string; defaults to `1.0.0`. |
| `author` | Author text; defaults to `Unknown`. `authors` is also accepted. |
| `description` | Optional description. Folded (`>`) and literal (`|`) block scalars are supported. |
| `icon` | Optional path to an icon inside the package. |
| `links` | Optional mapping of link labels to URLs. |
| `dependencies` | Mod IDs that must be available. `depends` and `requires` are aliases. |
| `scripts` | Optional list of Lua script paths or script entries with a `path` and optional `core` flag. |

If `scripts` is omitted or empty, the scanner discovers direct-child Lua files and sorts `init.lua` first, followed by filename order. Nested scripts are only discovered when explicitly listed in the manifest.

A script entry marked `core: true` is critical: an ordinary runtime error or instruction-budget failure in that script disables the entire mod. Permission denials do not trigger critical-script disablement.

### Dependencies

Dependencies are resolved before scripts execute. Tessellate loads dependency-satisfied mods in deterministic topological order. Missing or disabled dependencies, duplicate mod IDs, and dependency cycles produce explicit mod error states.

The manifest parser can retain version-constraint text alongside dependency IDs, but the current dependency resolver checks dependency availability by ID; it does **not** enforce version constraints yet. Do not rely on a version expression to reject an incompatible dependency.

## `Permissions.json`: capability declarations

The newer capability system is declared in a root-level `Permissions.json`. This file is not a trophy cabinet. Every capability is authority your mod asks the player to hand over. Requesting access you do not use is sloppy at best and an abuse of the consent prompt at worst.

**Least privilege is mandatory design discipline:** request the narrowest capability set that makes the implemented feature work. No speculative permissions, no "maybe later" permissions, no copying another mod's entire permission list because you could not be bothered to inspect your own API calls.

Before adding an entry, identify the exact function or operation that requires it. If you cannot name that operation, leave the capability out. If a feature only reads state, do not request a modification capability. If it only touches its own data directory, do not request access to other mods' files. If it only registers ordinary content, do not request a danger-tier quota override.

The simplest format is an array:

~~~json
{
  "permissions": [
    "world.read",
    "player.read",
    "camera.read"
  ]
}
~~~

A root-level array is also accepted:

~~~json
[
  "world.read",
  "player.read"
]
~~~

An object of boolean capability flags is accepted as well:

~~~json
{
  "world.read": true,
  "world.modify": false,
  "content.register": true
}
~~~

Only enabled entries are added to the capability set. The parser also accepts a `capabilities` array/object in place of `permissions`.

Capabilities gate the lowercase Lua namespaces (`world`, `player`, `camera`, `settings`, `game`, `logging`, `audio`, and selected `tessellate` operations), as well as restricted `io` and `os` operations. See the [LuaKT API reference](../lua-j/index.md#capability-reference) and [Audio Modding API](../audio/index.md) for the exact operations each capability unlocks.

### Consent behavior

The mod manager checks whether the current capability set has been approved before loading the mod. Consent is tied to a hash of the normalized capability set. If the capability set changes, the previous approval no longer matches.

- Consent is tied to a SHA-256 hash of the normalized capability set. Changing the set requires renewed consent.
- Normal and warning approvals persist.
- `settings.debug.modify` and `logcat.read.live` carry the Danger tier label but use persisted consent.
- The three escalation capabilities (`files.io.pleaseNitrousIWantSymlinksINeedThemPlease`, `content.pleaseNitrousMoreProgrammaticContent`, and `content.pleaseNitrousMoreScratchpad`) and the Ultra protected-files capability are session-only. They must be approved again in a later app session.
- Disabling a mod clears its session-only grants.
- Lower and Upper audio permissions are also session-only. Runtime permission revocation is not supported; changing permissions requires a game restart.
- Grants are scoped to the individual mod; one mod's approval never grants access to another.

The additional Ultra-tier capability is:

```text
reallypowerfuldonotconsentifyouwantsocialsecurity.ibegyounitrousirequirethisamountofpoweriamalardwhorequiresthispleasegivemeibeg
```

It only lifts the protected-file denylist when the mod also has a filesystem-access capability. The authorizer accepts `files.io`, `files.io.extra`, `files.io.othermods`, or the symlink-escalation capability as that access scope. Ultra by itself does not grant filesystem access. The protected filenames are `Permissions.json`, `manifest.yml`, `granted.json`, `consent.json`, and `mod_consents.json`. This is an Ultra-tier trust decision, not a normal file-access permission.

The three danger-tier capabilities are intentionally conspicuous:

- `files.io.pleaseNitrousIWantSymlinksINeedThemPlease`
- `content.pleaseNitrousMoreProgrammaticContent`
- `content.pleaseNitrousMoreScratchpad`

They respectively remove normal filesystem confinement/symlink rejection, raise dynamic-content quotas, and raise the persistent scratchpad size limit. These are not convenience switches. They are explicit requests to weaken safeguards or expand resource limits. A mod that asks for one of these without a concrete, user-visible requirement is asking the player to accept risk for no demonstrated benefit. Do not make that request.

## `permissions.yml`: legacy protected APIs

The older capitalized Lua APIs still use a separate `permissions.yml` file. It is not a replacement for `Permissions.json`.

~~~yaml
mod_id: example_mod
name: Example Mod
permissions:
  - commands.execute
  - player.cheats
descriptions:
  commands.execute: Allows this mod to execute registered commands.
  player.cheats: Allows this mod to change cheat-related player state.
~~~

The parser also accepts `id` / `display_name` aliases and simple permission maps such as:

~~~yaml
permissions:
  commands.execute: true
  player.cheats: true
~~~

Legacy protected permissions include:

- `settings.vanilla.write`
- `commands.execute`
- `player.cheats`
- `world.modify`
- `renderer.control`
- `system.io`

The runtime statically scans Lua source for known protected API calls and checks permissions again when those APIs are invoked.

Do not declare every legacy permission because your mod might eventually use those APIs. Declare only the permissions required by calls the mod actually makes. An unused permission is not harmless documentation noise: it is an unnecessary trust request presented to the player. A permission detected in source but missing from `permissions.yml` is reported as undeclared; approving only the declared permissions does not silently grant the missing permission.

The source scan is a lightweight pattern inspector, not a complete security audit. It is not a substitute for runtime checks or careful review of the mod.

## Other package files

| File | Current behavior |
| --- | --- |
| `config.json` | Recognized and carried in the discovered mod record for the mod-management layer. It is not a general Lua configuration API. |
| `icon.png`, `pack_icon.png`, `logo.png` | Fallback icon names when no valid manifest icon path is supplied. |
| `scratchpad.json` | Runtime-owned persistent Lua scratchpad. Do not package this as a user configuration file. |
| `content/` | A folder name that may hold data files, but ordinary mod package scanning does not automatically pass each package's content directory to registry bootstrap. Do not assume package-local JSON content is loaded. |

## Scanner limits and validation

Archive scanning streams entries without extracting the archive. It rejects unsafe paths, including path traversal, absolute paths, drive-prefixed paths, and invalid path segments.

Current archive limits:

- 2,048 entries maximum per archive.
- 2 MiB maximum uncompressed size for an individual file entry.

The scanner also validates declared script paths and keeps folder script paths inside the package directory. Unsafe or missing declared scripts cause the package to fail scanning.

Changing a mod's enabled state is persisted, but it does not hot-reload or unload the active session. The mod manager reports **Restart Required** when the requested state differs from the state used at boot.

## Implementation references

- [ModScanner.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/app/src/main/java/com/nitrous/tessellate/modding/ModScanner.kt)
- [ModManifestParser.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/app/src/main/java/com/nitrous/tessellate/modding/ModManifestParser.kt)
- [ModManifest.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/core/src/main/java/com/nitrous/tessellate/modding/ModManifest.kt)
- [ModCapabilities.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/core/src/main/java/com/nitrous/tessellate/modding/ModCapabilities.kt)
- [ModConsentStore.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/app/src/main/java/com/nitrous/tessellate/modding/ModConsentStore.kt)
- [ModRegistry.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/app/src/main/java/com/nitrous/tessellate/modding/ModRegistry.kt)


## Content registration from a mod

The registry bootstrap supports filesystem content directories when the application explicitly supplies them through `modContentDirs`. The current mod package scanner does not automatically connect each discovered folder, ZIP, or TMOD package to that bootstrap argument.

For a normal Lua mod, use `tessellate.registerContent(jsonString)` with the `content.register` capability. This validates and persists definitions for a later registry bootstrap. See [Adding an Item](../content/items/index.md) for a complete example and its restart/duplicate-registration behavior.
