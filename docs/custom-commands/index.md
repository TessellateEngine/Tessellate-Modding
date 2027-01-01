# Tessellate Custom Command API

This page documents the application-side Kotlin command extension point. It is not a Lua mod API.

## Kotlin command interface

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

Register application commands before the command registry is frozen:

~~~kotlin
AndroidRegistryBootstrap.initialize(
    context = context,
    preFreezeHook = {
        CommandRegistry.register(GreetCommand())
    }
)
~~~

The bootstrap loads JSON definitions, invokes the optional pre-freeze hook, then freezes the registry. Registration rejects blank names, duplicates, and calls made after freeze.

Names are normalized by trimming whitespace, removing a leading slash, and lowercasing. The dispatcher splits input on whitespace; quoted multi-word arguments are not grouped by the current parser.

## Lua availability

The old capitalized `Commands` namespace was removed in TDD-035b. Lua mods cannot call `Commands.execute` and should not declare the removed `commands.execute` legacy permission.

The Kotlin `Command` interface and `CommandRegistry.register` remain application-side extension points. They are not exposed to Lua and are not a standalone script-level mod API.

## Implementation references

- [Command.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/command/Command.kt)
- [CommandRegistry.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/command/CommandRegistry.kt)
- [AndroidRegistryBootstrap.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/registry/AndroidRegistryBootstrap.kt)
