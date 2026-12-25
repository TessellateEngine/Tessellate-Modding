# Adding an Item

This tutorial registers a simple stackable item through Tessellate's current Lua dynamic-content API.

Checked against [Tessellate source commit `a3d13be`](https://github.com/TessellateEngine/Tessellate/tree/a3d13beed85568cc6196e7d21324f4b680a0d866).

## Before you start

Your mod needs a valid `manifest.yml`, a Lua script listed in that manifest, and `content.register` in root-level `Permissions.json`.

For a mod ID of `tinworks`, the item ID is `tinworks:tin_ingot`.

## 1. Declare the capability

~~~json
{
  "permissions": [
    "content.register"
  ]
}
~~~

The user must approve the capability. It allows validated dynamic content registration; it does not grant arbitrary registry access.

## 2. Register the item

Add this to `init.lua`:

~~~lua
local saved = tessellate.getScratchpad()

if not saved.tinIngotRegistrationAttempted then
    local json = [[
{
  "type": "item",
  "id": "tinworks:tin_ingot",
  "display_name": "Tin Ingot",
  "max_stack_size": 64,
  "item_type": "MATERIAL"
}
]]
    local ok, err = pcall(function()
        return tessellate.registerContent(json)
    end)

    if ok then
        saved.tinIngotRegistrationAttempted = true
        tessellate.saveScratchpad()
        print("Tin Ingot definition registered. Restart Tessellate to load it.")
    else
        print("Tin Ingot registration failed: " .. tostring(err))
    end
end
~~~

The scratchpad flag prevents duplicate registration attempts. Registration writes a JSON definition to Tessellate's persistent dynamic-content directory; it does not mutate the active registry in the current session.

## 3. Restart to load the item

After the script reports success, close and restart Tessellate. Registry bootstrap loads the persisted definition. Registration alone does not add a recipe, grant the item to the player, or create a custom inventory icon.

## 4. Item fields

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | String | Required namespaced item ID. |
| `display_name` | String | Optional display name. |
| `max_stack_size` | Integer | Optional maximum stack size. |
| `item_type` | String | `STANDARD`, `MATERIAL`, `BLOCK`, `TOOL`, or `DEBUG`. |
| `block_id` | String | Optional registered block represented by this item. |
| `tool_type` | String | Optional tool classification. |
| `material` | String | Material ID required by a tool item. |
| `textures` | Object | Optional tool texture references with `base` and `head`. |

If `item_type` is omitted, an item with `block_id` defaults to `BLOCK`; otherwise it defaults to `STANDARD`.

## 5. Important limitations

- Dynamic content is stored globally, not inside the mod package.
- IDs must use the registering mod's namespace.
- Duplicate IDs are rejected; registration does not overwrite.
- Default limits are 50 registered files per mod per session and 256 KiB per JSON definition.
- `content.pleaseNitrousMoreProgrammaticContent` escalates those quotas.
- The current item schema does not define a general custom icon/image path.
- A JSON item definition registers data; it does not implement custom item behavior.

## Related guides

- [Making Your First Mod](../../getting-started/index.md)
- [Mod File Reference](../../file-reference/index.md)
- [LuaKT API](../../lua-j/index.md#tessellate)
- [Mod Packages and Permissions](../../mod-packages/index.md)
