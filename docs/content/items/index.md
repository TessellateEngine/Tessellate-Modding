# Adding an Item

This tutorial adds a simple stackable item to a Lua mod using Tessellate's current dynamic-content API.

The implementation is checked against [Tessellate commit `4a3d720`](https://github.com/alert-bake/Tessellate/tree/4a3d7208bade413064af92b134bac1469ef640ea).

## Before you start

Your mod needs:

- A valid `manifest.yml`.
- A Lua script listed in that manifest.
- `content.register` in `Permissions.json`.
- An item identifier using your mod's namespace.

For this example, the mod ID is `tinworks`, so the item ID will be `tinworks:tin_ingot`.

## 1. Declare the capability

Create `Permissions.json` in the mod root:

~~~json
{
  "permissions": [
    "content.register"
  ]
}
~~~

The user must approve this capability when Tessellate requests consent. The capability allows the mod to submit validated dynamic content definitions. It does not grant arbitrary registry access.

## 2. Register the item from Lua

Add this to the mod's `init.lua`:

~~~lua
local saved = tessellate.getScratchpad()

if not saved.tinIngotRegistrationAttempted then
    local ok, result = pcall(function()
        return tessellate.registerContent([[
{
  "type": "item",
  "id": "tinworks:tin_ingot",
  "display_name": "Tin Ingot",
  "max_stack_size": 64,
  "item_type": "MATERIAL"
}
        ]])
    end)

    if ok then
        saved.tinIngotRegistrationAttempted = true
        tessellate.saveScratchpad()
        print("Tin Ingot definition registered. Restart Tessellate to load it.")
    else
        print("Tin Ingot registration failed: " .. tostring(result))
    end
end
~~~

The scratchpad flag matters. Dynamic registration refuses duplicate IDs and does not overwrite existing definitions. The first successful call writes a JSON file to Tessellate's persistent dynamic-content directory. On later launches, the saved flag prevents the script from trying to register the same item again.

If registration fails, the flag is not saved, so you can fix the JSON and retry. If you need to intentionally register it again after a successful attempt, remove the `tinIngotRegistrationAttempted` field from the mod's `scratchpad.json`. Do not delete or edit the generated dynamic-content file unless you understand that it is the actual persisted definition.

## 3. Restart to load the item

Dynamic content registration is **not hot registration**. The call validates and writes the definition to disk; it does not mutate the active item registry in the current session.

After the script reports success:

1. Close Tessellate.
2. Start Tessellate again.
3. Let registry bootstrap load the persisted dynamic definition.

The item should now exist in the item registry as `tinworks:tin_ingot`. Registration alone does not add a crafting recipe, grant the item to the player, or create a custom inventory icon.

## 4. Item definition fields

The current item JSON model supports these fields:

| Field | Type | Meaning |
| --- | --- | --- |
| `id` | String | Required namespaced item ID. |
| `display_name` | String | Optional display name. |
| `max_stack_size` | Integer | Optional maximum stack size. |
| `item_type` | String | Optional type: `STANDARD`, `MATERIAL`, `BLOCK`, `TOOL`, or `DEBUG`. |
| `block_id` | String | Optional ID of the block represented by this item. Must reference a registered block. |
| `tool_type` | String | Optional tool classification. |
| `material` | String | Material ID used by a tool item. Tool items must reference a registered material. |
| `textures` | Object | Optional tool texture references, with `base` and `head` fields. |

If `item_type` is omitted, an item with a `block_id` defaults to `BLOCK`; otherwise it defaults to `STANDARD`.

### Ordinary material item

~~~json
{
  "type": "item",
  "id": "tinworks:tin_ingot",
  "display_name": "Tin Ingot",
  "max_stack_size": 64,
  "item_type": "MATERIAL"
}
~~~

### Block item

A block item must reference a block that is already registered:

~~~json
{
  "type": "item",
  "id": "tinworks:tin_bricks",
  "display_name": "Tin Bricks",
  "max_stack_size": 64,
  "item_type": "BLOCK",
  "block_id": "tinworks:tin_bricks"
}
~~~

This example only defines the item side. You must also define and register the matching block before the item definition can pass registry validation.

### Tool item

Tool items require a registered tool material:

~~~json
{
  "type": "item",
  "id": "tinworks:tin_pickaxe",
  "display_name": "Tin Pickaxe",
  "max_stack_size": 1,
  "item_type": "TOOL",
  "tool_type": "pickaxe",
  "material": "tinworks:tin",
  "textures": {
    "base": "tool_stick",
    "head": "tool_pickaxe_head"
  }
}
~~~

The `tinworks:tin` material must exist before the tool item can load. The texture fields are references to texture identifiers; they do not embed image files.

## 5. Add a recipe

A recipe references registered item IDs. Its ingredients must not be empty, and every ingredient and result item must already exist when registries are validated.

~~~lua
local recipeSaved = tessellate.getScratchpad()

if not recipeSaved.tinRecipeRegistrationAttempted then
    local ok, err = pcall(function()
        tessellate.registerContent([[
{
  "type": "recipe",
  "id": "tinworks:tin_ingot_recipe",
  "ingredients": [
    { "item": "tessellate:stone", "count": 2 }
  ],
  "result": {
    "item": "tinworks:tin_ingot",
    "count": 1
  }
}
        ]])
    end)

    if ok then
        recipeSaved.tinRecipeRegistrationAttempted = true
        tessellate.saveScratchpad()
        print("Tin recipe registered. Restart Tessellate to load it.")
    else
        print("Tin recipe registration failed: " .. tostring(err))
    end
end
~~~

This is a schema example, not a claim that stone is a sensible tin ingredient. Replace it with the items your mod actually uses.

Register the item and recipe definitions before the next registry bootstrap. If the recipe is registered before its referenced item exists, validation will reject it.

## 6. Important limitations

- Dynamic content is persisted globally under the app's `content/luadynamiccontent/` directory, not inside the mod's folder.
- Dynamic content IDs must use the registering mod's namespace.
- Duplicate IDs are rejected; registration does not overwrite an existing definition.
- Default limits are 50 registered files per mod per session and 256 KiB per JSON definition.
- The dangerous `content.pleaseNitrousMoreProgrammaticContent` capability raises those quotas. A simple item mod does not need it.
- The current item schema does not define a general custom item icon/image path. Tool texture references are a separate, limited feature.
- A JSON item definition registers data. It does not implement custom item behavior by itself.

## Related guides

- [Making Your First Mod](../../getting-started/index.md)
- [Mod File Reference](../../file-reference/index.md)
- [LuaKT API: Dynamic Content Registration](../../lua-j/index.md#dynamic-content-registration)
- [Mod Packages and Permissions](../../mod-packages/index.md)
