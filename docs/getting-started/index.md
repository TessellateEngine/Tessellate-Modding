# Making Your First Tessellate Mod

This guide takes you from an empty folder to a mod Tessellate can discover and load. It assumes you can create and edit text files. You do not need Kotlin or Android Studio to write a Lua mod.

The examples are checked against [Tessellate source commit `4a3d720`](https://github.com/alert-bake/Tessellate/tree/4a3d7208bade413064af92b134bac1469ef640ea).

## 1. Create the mod folder

Tessellate scans the `mods` directory inside its app files directory:

~~~text
Android/data/com.nitrous.tessellate/files/mods/
~~~

Create a folder for your mod. Use a simple, stable ID made of lowercase letters, digits, and underscores. The example ID in this guide is `hello_mod`.

~~~text
mods/
└── hello_mod/
~~~

The folder name is not the mod's identity. The `id` in `manifest.yml` is.

## 2. Add a manifest

Create `manifest.yml` inside `hello_mod/`:

~~~yaml
id: hello_mod
name: Hello Mod
version: 1.0.0
author: Your Name
description: My first Tessellate mod.

scripts:
  - init.lua
~~~

The manifest tells the loader what the mod is called and which Lua files to execute. The `id` is required. The other metadata fields have defaults.

## 3. Add your first Lua script

Create `init.lua` beside the manifest:

~~~lua
print("Hello from Hello Mod!")

tessellate.onLoad(function()
    print("Hello Mod has finished loading.")
end)

tessellate.onTick(function(deltaTimeSeconds)
    -- Runs during the mod tick dispatch.
end)
~~~

The top-level code runs when the script is loaded. The `onLoad` callback runs after the top-level chunk. The `onTick` callback receives elapsed time in seconds.

You can register callbacks with the `tessellate` table. See the [LuaKT API reference](../lua-j/index.md#lifecycle-callbacks) for all supported callbacks and engine APIs.

## 4. Add permissions only when needed

A mod that only prints messages and registers lifecycle callbacks does not need capabilities. It needs exactly zero permissions. Keep it that way.

**Do not treat permissions like a feature checklist.** Every entry is an extra authority you are asking the player to trust you with. If your mod does not call an API that requires a capability, do not declare it. If you cannot point to the exact feature that needs it, you have not earned it.

Requesting `world.modify` for a mod that only reads blocks is not being thorough. It is asking for write access you do not use. Requesting `files.io.othermods` because it might be useful someday is not future-proofing. It is permission hoarding. And nobody needs a mod that hoards permissions.


When your mod needs to read the world, modify blocks, or register content, create a root-level `Permissions.json` file. For example, a mod that registers an item needs `content.register`:

~~~json
{
  "permissions": [
    "content.register"
  ]
}
~~~

Tessellate asks the user to approve the declared capabilities before loading the mod. The player is being asked to trust your code with those capabilities. Make that request small, accurate, and defensible. **Never add a capability "just in case."**

Read [Mod Packages and Permissions](../mod-packages/index.md) for capability tiers, consent behavior, and the separate legacy `permissions.yml` system.

## 5. Install and test

Your folder should now look like this:

~~~text
hello_mod/
├── manifest.yml
└── init.lua
~~~

Copy the folder into Tessellate's `mods/` directory, open the game's mod manager, and enable the mod. If the mod's enabled state changes, Tessellate requires a restart before that change is active.

Check the mod manager for its load status. A missing script, invalid manifest, missing dependency, or Lua runtime error can prevent a mod from loading. Fix the reported problem, then restart and check again.

## 6. Add files as your mod grows

A larger mod may look like this:

~~~text
hello_mod/
├── manifest.yml
├── Permissions.json
├── permissions.yml
├── config.json
├── icon.png
├── init.lua
├── scripts/
│   ├── world_events.lua
│   └── player_effects.lua
└── scratchpad.json
~~~

Only `manifest.yml` is required for a normal manifest-based folder package. The other files have separate purposes:

- `Permissions.json`: declarations for the newer capability system.
- `permissions.yml`: declarations for older protected Lua APIs.
- `config.json`: recognized mod metadata/config payload; it is not currently a general Lua configuration API.
- `icon.png`: optional mod icon.
- `init.lua` and other Lua files: scripts explicitly listed in the manifest, or direct-child Lua files discovered when no scripts list is provided.
- `scratchpad.json`: written by the runtime when your script saves its persistent scratchpad. You normally should not create it by hand.

See [Mod File Reference](../file-reference/index.md) for the complete breakdown.

## 7. List multiple scripts

Scripts can be listed in the order you want them loaded:

~~~yaml
scripts:
  - init.lua
  - scripts/world_events.lua
  - scripts/player_effects.lua
~~~

Or use script entries with the optional `core` flag:

~~~yaml
scripts:
  - path: init.lua
    core: false
  - path: scripts/world_events.lua
    core: true
~~~

A critical (`core: true`) script disables the entire mod if it encounters an ordinary runtime failure or exceeds its instruction budget. Permission denials do not by themselves trigger critical-script disablement. Use this flag sparingly.

If the manifest omits `scripts`, the scanner discovers direct-child `.lua` files and sorts `init.lua` first. Nested scripts are not discovered automatically; list them explicitly.

## 8. Package your mod

A folder mod can be shared as a ZIP archive or a `.tmod` archive. Both are read as archive packages; `.tmod` is ZIP-compatible in the current implementation.

The archive must contain `manifest.yml` at its root or one directory below it. Keep the package layout simple:

~~~text
hello_mod.zip
├── manifest.yml
├── init.lua
└── Permissions.json
~~~

Do not include an extra enclosing folder unless you intend the manifest to be one directory below the archive root.

## Where to go next

- [Mod File Reference](../file-reference/index.md): every supported package file and its role.
- [Adding an Item](../content/items/index.md): register a custom item from Lua.
- [LuaKT Modding API](../lua-j/index.md): callbacks, world/player APIs, settings, and persistent data.
- [Mod Packages and Permissions](../mod-packages/index.md): package formats, dependencies, and consent.
