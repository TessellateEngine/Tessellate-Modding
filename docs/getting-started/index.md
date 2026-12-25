# Making Your First Tessellate Mod

This guide takes you from an empty folder to a mod Tessellate can discover and load. You only need a text editor and basic Lua.

The examples are checked against [Tessellate source commit `a3d13be`](https://github.com/TessellateEngine/Tessellate/tree/a3d13beed85568cc6196e7d21324f4b680a0d866).

## 1. Create the mod folder

On Android, the scanner reads packages from the app's external files directory:

~~~text
Android/data/com.nitrous.tessellate/files/mods/
~~~

Create a folder with a stable lowercase ID:

~~~text
mods/
└── hello_mod/
~~~

The folder name is not the package identity. The `id` in `manifest.yml` is.

## 2. Add a manifest

Create `manifest.yml`:

~~~yaml
id: hello_mod
name: Hello Mod
version: 1.0.0
author: Your Name
description: My first Tessellate mod.

scripts:
  - init.lua
~~~

The required field is `id`. Metadata fields have defaults. A script list is optional; if omitted, the scanner discovers direct-child Lua files and puts `init.lua` first. Nested scripts must be listed explicitly.

## 3. Add a Lua script

Create `init.lua`:

~~~lua
print("Hello from Hello Mod!")

tessellate.onLoad(function()
    print("Hello Mod has finished loading.")
end)

tessellate.onTick(function(deltaTimeSeconds)
    -- Delta time is measured in seconds.
end)
~~~

Top-level code executes when the script loads. `onLoad` runs after that script's top-level chunk. `onTick` runs during mod tick dispatch.

## 4. Request only the capabilities you use

A mod that only prints messages and registers lifecycle callbacks needs no capabilities.

When you need engine access, create root-level `Permissions.json`:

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

The player approves the requested capability set. The approval is bound to a canonical hash; changing the requested set requires fresh consent. A reason is optional and is limited to 280 characters.

Do not request write access for a read-only feature. Do not request access to other mods' files when your feature only uses its own data. The [permissions reference](../mod-packages/index.md) explains capability reach, tiers, and targeted addon grants.

## 5. Install and test

A minimal package looks like this:

~~~text
hello_mod/
├── manifest.yml
├── Permissions.json
└── init.lua
~~~

Copy it into the `mods/` directory, open the mod manager, enable the mod, and restart Tessellate. Enabling or disabling a mod changes the persisted desired state; it does not hot-reload the running session.

Check the mod manager's load status. Invalid manifests, missing scripts, dependency failures, and Lua runtime errors can prevent loading.

## 6. Split scripts as the mod grows

~~~yaml
scripts:
  - path: init.lua
    core: false
  - path: scripts/world_events.lua
    core: true
~~~

A `core: true` script is critical. An ordinary runtime failure or instruction-budget overrun disables the entire mod. Permission denials do not by themselves trigger critical-script disablement. Use critical scripts only when the mod cannot function safely without them.

## 7. Package it

Folder mods can be shared as ZIP or `.tmod` archives. The current `.tmod` reader uses ZIP-compatible archives. The manifest must be at the archive root or one directory below it.

~~~text
hello_mod.zip
├── manifest.yml
├── Permissions.json
└── init.lua
~~~

Avoid an unnecessary enclosing directory unless you intend the manifest to be one level below the archive root.

## Next

- [Mod Packages and Permissions](../mod-packages/index.md)
- [LuaKT API](../lua-j/index.md)
- [Settings API](../settings/index.md)
- [Worldgen API](../worldgen/index.md)
- [Addon and Hook API](../addons/index.md)
- [Adding an Item](../content/items/index.md)
