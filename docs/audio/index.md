# Audio Modding API

Checked against [Tessellate source commit `eb7a0c7`](https://github.com/TessellateEngine/Tessellate/tree/eb7a0c7265b089161d3f8f92a78e2fc664c184ed).

The Lua API is exposed through the global `audio` table. Sound registration is separate from `tessellate.registerContent`. Every playback handle is owned by the calling mod unless a specific cross-mod capability permits an operation on another mod's voice.

## Capabilities

| Capability | Reach / tier | Operations |
| --- | --- | --- |
| `audio.play` | Self / Normal | One-shot playback and stopping own sounds. |
| `audio.loop` | Self / Normal | Create, update, and stop own looping voices. |
| `audio.music` | Self / Normal | Music playback and music-state query. |
| `audio.control` | Self / Normal | Master/category volume controls. |
| `audio.query` | Self / Normal | Own-voice and sound metadata queries. |
| `audio.register` | Self / Normal | Register/unregister sound definitions owned by this mod. |
| `audio.nullifyATC` | Self / Normal | ATC overrides for own handles. |
| `audio.atc.observe` | Self / Normal | Read ATC state, thresholds, and selected engine telemetry. |
| `audio.pleaseNitrousIWantToDisfigureOtherModsSounds` | All Other / Lower Humiliation | Cross-mod voice handle control. Does not grant cross-mod listing. |
| `audio.pleaseNitrousIWantToSeeOtherModsSounds` | All Other / Lower Humiliation | List active voices across mods. Does not grant cross-mod control. |
| `audio.moreAudioBudget` | Self / Lower Humiliation | Increased Lua mixer-extension instruction budget. |
| `audio.pleaseNitrousINeedPerSampleLuaIBeg` | Self / Upper Humiliation | Per-sample Lua processing. |
| `audio.pleaseNitrousINeedToNullifyATCIBeg` | Self / Upper Humiliation | Disable ATC globally for the current runtime. |

The `engine.audio.*` capabilities are Engine tier and require `type: engine` in the mod manifest as well as explicit user consent:

- `engine.audio.atc.configure`
- `engine.audio.atc.override`
- `engine.audio.voice_budget.configure`
- `engine.audio.mixer.configure`
- `engine.audio.mixer.extension`

`audio.atc.observe` is intentionally a Self/Normal observation permission, not an Engine permission.

## Playback

| Function | Capability |
| --- | --- |
| `audio.playSound(soundId, volume?, pitch?)` | `audio.play` |
| `audio.playSoundAt(soundId, x, y, z, volume?, pitch?)` | `audio.play` |
| `audio.stopSound(handle)`, `audio.stopAll()` | `audio.play` |
| `audio.playLoop(soundId, x?, y?, z?, volume?, pitch?)` | `audio.loop` |
| `audio.updateLoop(handle, options)`, `audio.stopLoop(handle)` | `audio.loop` |
| `audio.playMusic(soundId, options?)`, `stopMusic()`, `getMusicState()` | `audio.music` |

Volumes are clamped to 0–1 and pitch to the supported range. Loop updates accept a position and/or volume/pitch values. Music options include `looping`, `volume`, and `crossfade` (or `crossfadeSeconds`).

## Volume controls

- `getMasterVolume()`, `setMasterVolume(value)`
- `getCategoryVolume(category)`, `setCategoryVolume(category, value)`

These require `audio.control`. Categories are `music`, `sfx`, `voice`, and `ambient`.

## Queries and registration

These queries require `audio.query`, except `getAllActiveSounds()`, which requires the separate cross-mod listing capability:

- `isPlaying(handle)`
- `getActiveSounds()`
- `getAllActiveSounds()`
- `getSoundDuration(soundId)`
- `getSoundFiles()`
- `getSupportedFormats()`
- `getSampleRate()`

Sound registration requires `audio.register`:

- `registerSound(jsonString)`
- `unregisterSound(soundId)`

A mod can register and unregister its own sound definitions. This is not dynamic content registration and does not use `content.register`.

## ATC and engine controls

Own-voice ATC observation uses `audio.atc.observe`:

- `getATCState()`, `getATCThresholds()`
- `getVoiceBudget()`, `getVoiceAllocation()`, `getMixerConfiguration()`

The same observation capability can read ATC state and thresholds. Voice-budget/allocation and mixer-configuration telemetry use their corresponding Engine capability for engine mods, or `audio.atc.observe` as the fallback observer permission.

Configuration operations:

| Function | Required capability |
| --- | --- |
| `setATCThresholds(options)` | `engine.audio.atc.configure` |
| `setVoiceBudget(options)` | `engine.audio.voice_budget.configure` |
| `setMixerConfiguration(options)` | `engine.audio.mixer.configure` |
| `setATCOverride(handle, mode)` | `audio.nullifyATC` for own-voice protected override; Engine override for engine-level modes |
| `clearATCOverride(handle)` | `audio.nullifyATC` or Engine override |
| `setATCEnabled(true)` | No capability; enabling ATC is the safe operation. |
| `setATCEnabled(false)` | `audio.pleaseNitrousINeedToNullifyATCIBeg` |

ATC override modes are `automatic`, `protected`, and `force_cull`. The protected mode requires `audio.nullifyATC`. Engine override permission can affect foreign handles; ordinary content mods remain subject to ownership checks.

## Mixer extensions

- `audio.registerMixerExtension(options)`
- `audio.getMixerExtensions()`

Both require `engine.audio.mixer.extension`. Extensions are bounded and budget-metered. The options object includes an ID, mode (`block` or `sample`), a `process` function, and optional state table. Per-sample mode additionally requires `audio.pleaseNitrousINeedPerSampleLuaIBeg`. `audio.moreAudioBudget` increases the extension's instruction budget.

## Audio events and voice-tier query

The current API adds:

- `audio.getVoiceTier()` requires `audio.query` and returns the active voice-tier index.
- `audio.onVoiceTierChanged(callback)` requires `audio.event`.
- `audio.onAtcCull(callback)` requires `audio.event`.

The event subscriptions are bounded and owned by the registering mod. They do not grant cross-mod voice visibility or control; those remain separate capabilities.

## Handle ownership

Playback calls return a handle table containing an ID and `ownerModId`. Keep the returned handle and pass it back to the API. The runtime checks ownership on handle use. A foreign handle without the cross-mod control capability is rejected.

Cross-mod control and cross-mod visibility are separate grants. Do not request one as a substitute for the other.

## Runtime backend note

The audio API is backend-independent. On Android, the runtime selects the available backend and reports actual negotiated stream properties; do not hardcode 48 kHz as a universal device rate.

## Source references

- [LuaAudioApi.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/app/src/main/java/com/nitrous/tessellate/modding/LuaAudioApi.kt)
- [ModCapabilities.kt](https://github.com/TessellateEngine/Tessellate/blob/eb7a0c7265b089161d3f8f92a78e2fc664c184ed/game/core/src/main/java/com/nitrous/tessellate/modding/ModCapabilities.kt)
