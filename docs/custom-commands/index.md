# TESSELLATE Custom Command API

Tessellate has two command-definition paths:

1. JSON definitions for data-driven commands.
2. Kotlin `Command` implementations for executable application-side behavior.

Lua mods can execute commands that are already registered with `Commands.execute`, but Lua does **not** expose a `Commands.register` function.

This page is checked against [Tessellate source commit `4a3d720`](https://github.com/alert-bake/Tessellate/tree/4a3d7208bade413064af92b134bac1469ef640ea).

## JSON command definitions

Bundled definitions live under:

~~~text
app/src/main/assets/content/commands/
~~~

Mod-provided definitions are read from each supplied mod content directory under:

~~~text
<mod directory>/content/commands/
~~~

Only direct `.json` files in those command directories are loaded. Bundled definitions are collected first, followed by mod content definitions. Duplicate normalized command names are rejected by the command registry.

A minimal definition:

~~~json
{
  "name": "greet",
  "description": "Displays a greeting.",
  "usage": "/greet",
  "action": "greet",
  "response": "Hello from Tessellate."
}
~~~

| Field | Required | Meaning |
| --- | --- | --- |
| `name` | Yes | Command name. A leading slash is removed and the name is lowercased. |
| `description` | No | Description metadata; defaults to an empty string. |
| `usage` | No | Usage text; defaults to `/<name>`. |
| `action` | No | Built-in action key; defaults to the command name. |
| `response` | No | Message used by the generic fallback for an unrecognized action. |

### JSON actions are not arbitrary code

The current `JsonCommand` implementation maps these action keys to built-in Kotlin behavior:

- `give`
- `clear`
- `spawn`
- `instamine`
- `fly`
- `fpptest`
- `cbopreload`

An action key outside this list does not execute Lua or arbitrary custom code. It returns a successful result using the non-empty `response` value, or the fallback text `Executed /<name>`.

The `greet` example above is therefore a response-only command. It does not create a callback or register executable script code.

Lua mods can stage JSON command definitions through `tessellate.registerContent(jsonString)` when they have the `content.register` capability. The file is validated and loaded during a later registry bootstrap, not immediately in the active session. See [Dynamic content registration](../lua-j/index.md#dynamic-content-registration).

## Kotlin command interface

For executable behavior implemented inside the Tessellate application, implement the Kotlin `Command` interface:

~~~kotlin
interface Command {
    val name: String
    val description: String
    val usage: String

    fun execute(context: CommandContext): CommandResult
}
~~~

The execution context and result are:

~~~kotlin
data class CommandContext(
    val worldScene: WorldScene,
    val camera: Camera3D? = null,
    val args: List<String> = emptyList(),
    val rawCommand: String = ""
)

data class CommandResult(
    val success: Boolean,
    val message: String
)
~~~

Example implementation:

~~~kotlin
class GreetCommand : Command {
    override val name = "greet"
    override val description = "Displays a greeting."
    override val usage = "/greet"

    override fun execute(context: CommandContext): CommandResult {
        return CommandResult(
            success = true,
            message = "Hello from Tessellate."
        )
    }
}
~~~

Register application commands before the command registry is frozen. On Android, use the app-side bootstrap wrapper:

~~~kotlin
AndroidRegistryBootstrap.initialize(
    context = context,
    preFreezeHook = {
        CommandRegistry.register(GreetCommand())
    }
)
~~~

The bootstrap loads JSON definitions, invokes the optional pre-freeze hook, and then freezes the command registry. `CommandRegistry.register(command)` rejects blank names, duplicate names, and registration after startup has frozen the registry.

Names are normalized by trimming whitespace, removing a leading slash, and lowercasing. A registry reset during bootstrap clears the old entries and unfreezes the registry before loading definitions again.

## Dispatch behavior

Commands are invoked with a leading slash:

~~~text
/greet
/give tessellate:cobblestone 5
~~~

The dispatcher splits input on whitespace. The first token is the command name; remaining tokens become `context.args`. Quoted multi-word arguments are **not** grouped by the current parser.

The `CommandContext` contains:

- `worldScene`: current world scene.
- `camera`: current camera, or null.
- `args`: tokens after the command name.
- `rawCommand`: normalized command token, including its leading slash.

The selected command returns a `CommandResult`. Its `success` and `message` values are used by the command console. Command execution is synchronized on the current `WorldScene`.

## Relationship to Lua mods

Lua mods can call an already registered command:

~~~lua
local result = Commands.execute("/greet")
print(result.success, result.message)
~~~

This call requires the legacy `commands.execute` permission in `permissions.yml`. It executes a command that already exists; it does not register one.

The Kotlin `Command` interface and `CommandRegistry.register` are application-side extension points. They are not exposed to Lua and are not a standalone script-level mod API.

## Implementation references

- [Command.kt](https://github.com/alert-bake/Tessellate/blob/4a3d7208bade413064af92b134bac1469ef640ea/app/src/main/java/com/nitrous/tessellate/command/Command.kt)
- [CommandRegistry.kt](https://github.com/alert-bake/Tessellate/blob/4a3d7208bade413064af92b134bac1469ef640ea/app/src/main/java/com/nitrous/tessellate/command/CommandRegistry.kt)
- [AndroidRegistryBootstrap.kt](https://github.com/alert-bake/Tessellate/blob/4a3d7208bade413064af92b134bac1469ef640ea/app/src/main/java/com/nitrous/tessellate/registry/AndroidRegistryBootstrap.kt)
- [RegistryBootstrap.kt](https://github.com/alert-bake/Tessellate/blob/4a3d7208bade413064af92b134bac1469ef640ea/core/src/main/java/com/nitrous/tessellate/registry/RegistryBootstrap.kt)
- [DynamicContentLoader.kt](https://github.com/alert-bake/Tessellate/blob/4a3d7208bade413064af92b134bac1469ef640ea/core/src/main/java/com/nitrous/tessellate/registry/DynamicContentLoader.kt)
