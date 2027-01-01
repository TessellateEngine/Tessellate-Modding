# Capability Reference

Checked against [Tessellate source commit `eb7a0c7`](https://github.com/TessellateEngine/Tessellate/tree/eb7a0c7265b089161d3f8f92a78e2fc664c184ed). This page lists the registered capability identifiers and their effective reach/tier classification.

A capability must be declared in `Permissions.json` and approved by the user. The capability check is performed when the protected API is invoked. Unknown identifiers do not grant access.

## Reach

| Reach | Meaning |
| --- | --- |
| Self | The calling mod's own resources or ordinary self-scoped API surface. |
| Addon | A named target mod; grants are bound to `targetModId`. |
| All Other | Other mods, excluding vanilla. |
| Vanilla | Vanilla-owned resources or engine-wide control. |

## Consent tiers

The UI taxonomy is Normal, Warning, Danger, Lower Humiliation, Upper Humiliation, Engine, and Ultra. Humiliation tiers are represented by dedicated escalation sets in the implementation; the internal enum's coarse tier value is not a replacement for the UI classification.

## Self reach

| Tier | Capability |
| --- | --- |
| Normal | `world.read`, `world.modify`, `player.read`, `player.modify`, `camera.read` |
| Normal | `content.register`, `files.io`, `files.io.extra` |
| Normal | `settings.read`, `settings.register.own`, `settings.query`, `settings.owner.read`, `settings.strikeThrough` |
| Normal | `worldgen.pass.register`, `worldgen.read`, `worldgen.write.create`, `worldgen.write.modify`, `worldgen.order.declare`, `worldgen.budget.extended`, `worldgen.structoid.budget.extended`, `worldgen.query`, `worldgen.cancel`, `worldgen.hook.register` |
| Normal | `os.info.read`, `game.info.read`, `logs.write`, `logs.read`, `logs.read.live`, `ui.toast`, `ui.alert`, `tessellate.startup.read` |
| Normal | `audio.play`, `audio.loop`, `audio.music`, `audio.control`, `audio.query`, `audio.register`, `audio.nullifyATC`, `audio.atc.observe` |
| Normal | `world.simulation.read`, `mod.self.read`, `benchmark.query`, `benchmark.cancel`, `game.capabilities.read`, `game.diagnostics.read`, `logging.level.read`, `logging.level.modify`, `world.event.blockChanged`, `world.event.chunk`, `player.event`, `player.attribute.read`, `content.read`, `content.event`, `worldgen.lod.invalidate`, `worldgen.event`, `addon.info.read`, `settings.island.register`, `settings.island.read`, `audio.event` |
| Warning | `os.quit`, `settings.modify`, `settings.debug.read`, `game.info.full.read` |
| Danger | `settings.debug.modify`, `logcat.read.live` |
| Lower Humiliation | `files.io.pleaseNitrousIWantSymlinksINeedThemPlease`, `content.pleaseNitrousMoreProgrammaticContent`, `content.pleaseNitrousMoreScratchpad` |
| Lower Humiliation | `audio.moreAudioBudget`, `worldgen.budget.pleaseNitrousINeedMoreBudget`, `worldgen.structoid.budget.pleaseNitrousINeedMoreBudget` |
| Upper Humiliation | `audio.pleaseNitrousINeedPerSampleLuaIBeg`, `audio.pleaseNitrousINeedToNullifyATCIBeg` |
| Ultra | `reallypowerfuldonotconsentifyouwantsocialsecurity.ibegyounitrousirequirethisamountofpoweriamalardwhorequiresthispleasegivemeibeg` |

## All Other reach

| Tier | Capability |
| --- | --- |
| Normal | `files.io.othermods` |
| Warning | `settings.strikeThroughOtherMods`, `logging.level.modify.all` |
| Lower Humiliation | `audio.pleaseNitrousIWantToDisfigureOtherModsSounds`, `audio.pleaseNitrousIWantToSeeOtherModsSounds` |
| Upper Humiliation | `worldgen.pass.pleaseNitrousINeedToDoThingsToOtherModPasses` |

## Vanilla reach

| Tier | Capability |
| --- | --- |
| Normal | `settings.register.vanilla` |
| Danger | `settings.strikeThroughVanilla` |
| Engine | `engine.audio.atc.configure`, `engine.audio.atc.override`, `engine.audio.voice_budget.configure`, `engine.audio.mixer.configure`, `engine.audio.mixer.extension`, `engine.diagnostics.read` |

## Addon reach

The five namespaces are `content`, `settings`, `worldgen`, `audio`, and `scratchpad`.

| Tier | Pattern |
| --- | --- |
| Normal | `addon.info.read` (target-bound) |
| Normal | `addon.<namespace>.add` |
| Normal | `addon.<namespace>.modify` |
| Normal | `addon.<namespace>.remove` |
| Normal | `addon.settings.strikeThrough` |
| Warning | `addon.<namespace>.intercept` |

Every addon grant must include a target mod ID. The capability matrix defines grant scopes, not a universal CRUD API. See [Addon and Hook API](../addons/index.md).

## Consent persistence

- The consent hash covers normalized capability identifiers and target-bound grants.
- Normal, Warning, and Danger tiers use persisted consent.
- Lower/Upper Humiliation, Engine, and Ultra are session-only by default.
- The user can opt into per-mod consent persistence for any tier.
- Changing the capability set or target grants invalidates the previous consent hash.

Engine-tier grants require an engine mod type and user consent before the mod loads. Ultra protected-file access also requires a filesystem capability; Ultra alone is not filesystem access.

## Compatibility notes

The parser still accepts a small set of old boolean flag spellings in `Permissions.json` for compatibility, but the legacy capitalized Lua namespaces, `permissions.yml`, and static source-inspection permission flow are gone. New mods should declare canonical capability IDs only.

The old `audio.pleaseNitrousIWantToMurderOtherModsSounds` identifier remains as a deprecated compatibility alias. Use the separate `...DisfigureOtherModsSounds` and `...SeeOtherModsSounds` grants instead; they do not imply one another.

## Source

[ModCapabilities.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/core/src/main/java/com/nitrous/tessellate/modding/ModCapabilities.kt)
