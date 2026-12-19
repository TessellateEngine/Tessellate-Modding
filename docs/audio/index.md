# Audio Modding API

This page documents the audio systems and Lua APIs present in Tessellate source commit [`57cceda`](https://github.com/alert-bake/Tessellate/commit/57cceda99c8a37dfc0f1622e7171d1fd36abfc19). It is an implementation reference, not a guarantee that the API is stable across future revisions.

The Lua API is exposed through the global `audio` table. Audio sound definitions are registered through the audio registry, separately from `tessellate.registerContent`. Engine-level controls and mixer extensions require an engine mod.

## Runtime overview

The audio implementation is split between shared engine logic in `:core` and the Android audio backend in `:app`.

The current implementation includes:

- Spatial attenuation, stereo panning, cached reverb-zone classification, and shape-aware occlusion.
- Audibility Threshold Culling (ATC), with hysteresis and per-voice overrides.
- Voice budgets, priority allocation, reserved UI/gameplay capacity, and optional sum-mixing.
- Adaptive sample-rate tiers and mixer-owned resampling.
- Event-driven publication of audio state to the mixer.
- A consent-based first-launch benchmark and a manual recalibration flow.
- Bounded Lua mixer extensions for engine mods.

On Android, `OboeAudioFramework` detects the active backend at runtime. API 27+ targets AAudio; API 24–26 use OpenSL ES on a best-effort basis. The opened stream's negotiated sample rate and frames-per-buffer are queried from the actual stream. Do not assume every device runs at 48 kHz.

## Permissions and ownership

Declare only the capabilities your mod actually uses in its root `Permissions.json`. The player approves the capability set for each mod. Engine audio APIs additionally require `type: engine` in `manifest.yml`.

Every playback call returns a handle table:

~~~lua
{
    id = 123,
    ownerModId = "example.audio"
}
~~~

Treat handles as opaque values and keep the returned table. The runtime checks ownership when a handle is used. By default, a mod can inspect or control only its own voices. Passing another mod's handle without the appropriate cross-mod capability produces a permission-denial error.

### Content-mod audio capabilities

| Capability | Tier | Operations |
| --- | --- | --- |
| `audio.play` | Normal | `playSound`, `playSoundAt`, `stopSound`, `stopAll` |
| `audio.loop` | Normal | `playLoop`, `updateLoop`, `stopLoop` |
| `audio.music` | Normal | `playMusic`, `stopMusic`, `getMusicState` |
| `audio.control` | Normal | Master and category volume getters/setters |
| `audio.query` | Normal | Own-voice queries, sound metadata, supported formats, negotiated sample rate |
| `audio.register` | Normal | Register and unregister sounds owned by the calling mod |
| `audio.nullifyATC` | Normal | Apply/clear ATC overrides on the calling mod's own handles |
| `audio.pleaseNitrousIWantToDisfigureOtherModsSounds` | Lower | Cross-mod handle control; does not grant cross-mod listing |
| `audio.pleaseNitrousIWantToSeeOtherModsSounds` | Lower | List active voices from all mods; does not grant cross-mod control |
| `audio.moreAudioBudget` | Lower | Increase the instruction budget for this mod's mixer extension |
| `audio.pleaseNitrousINeedToNullifyATCIBeg` | Upper | Disable ATC globally for the current runtime |
| `audio.pleaseNitrousINeedPerSampleLuaIBeg` | Upper | Allow per-sample Lua mixer-extension execution |

The two Lower cross-mod permissions are deliberately separate. The *Disfigure* permission allows cross-mod handle operations such as `stopSound`, `stopLoop`, `updateLoop`, and `isPlaying`. The *See* permission allows `getAllActiveSounds()`. Neither implies the other. The old identifier `audio.pleaseNitrousIWantToMurderOtherModsSounds` remains recognized as a legacy capability name, but it does not grant either of the new split permissions. Do not use it in new manifests.

Lower and Upper permissions are session-only consent. They are not persisted as an approval for later app launches. The runtime does not support permission revocation in place: attempts to revoke a capability during the active runtime throw an error. Change the mod's permissions and restart the game.

### Engine audio capabilities

All `engine.audio.*` operations require an engine mod:

| Capability | Tier | Operations |
| --- | --- | --- |
| `engine.audio.atc.observe` | Normal | Read ATC state and thresholds |
| `engine.audio.atc.configure` | Warning | Configure ATC thresholds |
| `engine.audio.atc.override` | Danger | Apply engine-level per-handle ATC overrides |
| `engine.audio.voice_budget.configure` | Warning | Configure voice budget; also permits reading voice budget/allocation |
| `engine.audio.mixer.configure` | Warning | Configure mixer channels/soft clipping; also permits reading mixer configuration |
| `engine.audio.mixer.extension` | Danger | Register and inspect mixer extensions |

A content mod cannot gain access to these operations merely by listing an engine capability. The manifest type must be `engine`, and the capability must still be granted.

## Playback API

### One-shot sounds: `audio.play`

- `audio.playSound(id, volume?, pitch?) -> handle`: play a non-positional one-shot.
- `audio.playSoundAt(id, x, y, z, volume?, pitch?) -> handle`: play a positional one-shot.
- `audio.stopSound(handle) -> boolean`: stop one voice.
- `audio.stopAll() -> number`: stop all voices owned by the calling mod and return the number stopped.

Volume is clamped to `0.0–1.0`; pitch is clamped to `0.5–2.0`. Position and numeric inputs must be finite.

### Loops: `audio.loop`

- `audio.playLoop(id, x?, y?, z?, volume?, pitch?) -> handle`: start a loop. If all three coordinates are supplied, it is positional; otherwise it is non-positional.
- `audio.updateLoop(handle, options) -> boolean`: update position, volume, and/or pitch.
- `audio.stopLoop(handle) -> boolean`: stop the loop.

The update table accepts either separate coordinates or a nested position:

~~~lua
audio.updateLoop(loopHandle, {
    position = { x = 10, y = 64, z = -4 },
    volume = 0.7,
    pitch = 1.0
})
~~~

You can also provide `x`, `y`, and `z` directly in the options table. Omitted fields are left unchanged.

### Music: `audio.music`

- `audio.playMusic(id, options?) -> handle`
- `audio.stopMusic() -> boolean`
- `audio.getMusicState() -> table`

The options table accepts `looping`, `volume`, and `crossfade` (or `crossfadeSeconds`). Defaults are looping enabled, volume `1.0`, and no crossfade. The state table contains `isPlaying`, `soundId`, `handle`, `volume`, `looping`, `crossfadeSeconds`, and `modId`.

### Volume: `audio.control`

- `audio.getMasterVolume() -> number`
- `audio.setMasterVolume(volume) -> boolean`
- `audio.getCategoryVolume(category) -> number`
- `audio.setCategoryVolume(category, volume) -> boolean`

Valid category names are `music`, `sfx`, `voice`, and `ambient`. Volume values are clamped to `0.0–1.0`.

## Queries and sound registration

### Queries: `audio.query`

- `audio.isPlaying(handle) -> boolean`
- `audio.getActiveSounds() -> array`: active voices owned by the calling mod.
- `audio.getSoundDuration(id) -> number`: duration in seconds.
- `audio.getSoundFiles() -> array`: registered sound IDs.
- `audio.getSupportedFormats() -> array`: currently `OGG` and `WAV`.
- `audio.getSampleRate() -> number`: negotiated device output sample rate.

Each active-voice snapshot includes `handle`, `soundId`, `position`, `volume`, `vOriginal`, `vEffective`, `distanceAttenuation`, `occlusionAttenuation`, `pan`, `reverbZone`, `sampleRateTier`, `sampleRateTierHz`, `culled`, `atcOverride`, `boost`, `genre`, `importance`, `sumMixable`, `voiceTier`, `priorityScore`, `weightW`, `isSumMixed`, `sumMixGroupId`, and `isProtectedPriority`.

### Cross-mod listing

`audio.getAllActiveSounds() -> array` requires `audio.pleaseNitrousIWantToSeeOtherModsSounds`. It returns active voices across mods and includes `modId`. It does not require `audio.query` and does not grant permission to control those voices.

### Registering sounds: `audio.register`

- `audio.registerSound(jsonString) -> boolean`
- `audio.unregisterSound(id) -> boolean`

A registration JSON object accepts:

| Field | Required | Meaning |
| --- | --- | --- |
| `id` | Yes | Sound identifier; normalized to lowercase |
| `file` | Yes | Relative sound asset path; absolute paths and paths containing `..` are rejected |
| `category` | No | `music`, `sfx`, `voice`, or `ambient`; defaults to `sfx` |
| `looping` | No | Boolean; defaults to `false` |
| `max_distance` | No | Finite positive number; defaults to `16` |
| `duration` | No | Finite non-negative seconds; decoded duration is used when omitted |
| `genre` | No | Supported audio genre; inferred from category when omitted |
| `importance` | No | Finite priority input, clamped to the engine's supported range |
| `sum_mixable` | No | Boolean; defaults to `true` |

Registration JSON is limited to 64 KiB. A mod can unregister its own registered sound, but cannot overwrite or unregister a sound owned by another mod. This registry is separate from `tessellate.registerContent`.

Example:

~~~lua
audio.registerSound([[
{
  "id": "example:machine_loop",
  "file": "sounds/machine_loop.ogg",
  "category": "ambient",
  "looping": true,
  "max_distance": 24,
  "genre": "machine",
  "importance": 2.0,
  "sum_mixable": false
}
]])
~~~

The asset must be resolvable by the application's sound asset loader. Registration validates the definition; it does not grant access to arbitrary filesystem paths.

## ATC controls

Audibility Threshold Culling avoids spending processing time on voices that are effectively inaudible.

- `audio.setATCEnabled(true)` is always allowed.
- `audio.setATCEnabled(false)` requires `audio.pleaseNitrousINeedToNullifyATCIBeg`. This affects every mod's voices for the current runtime.
- `audio.setATCOverride(handle, mode)` and `audio.clearATCOverride(handle)` require `audio.nullifyATC` for a content mod's own handle, or `engine.audio.atc.override` for engine-level control.

Valid override modes are `automatic`, `protected`, and `force_cull`. The `protected` mode requires `audio.nullifyATC`; an engine override capability alone does not grant protected mode. Handle ownership still applies unless the relevant cross-mod or engine permission allows access.

ATC uses hysteresis to avoid rapid toggling. Default culling occurs below 2% of the original requested volume after attenuation; restoration occurs above 3%. Engine floor settings can constrain configurable thresholds.

## Engine audio controls

These functions are on the global `audio` table but are intended for engine mods:

- `audio.getATCState()` and `audio.getATCThresholds()`
- `audio.setATCThresholds(options)`
- `audio.getVoiceBudget()` and `audio.getVoiceAllocation()`
- `audio.setVoiceBudget(maxVoicesOrOptions)`
- `audio.getMixerConfiguration()`
- `audio.setMixerConfiguration(options)`

The threshold options accept `cullRatio`, `restoreRatio`, `engineFloorEnabled`, and `engineFloorRatio`. Disabling the engine floor or requesting a non-positive cull ratio also requires the Upper global-ATC permission. Voice budget accepts either an integer or a table containing `maxVoices`; the effective limit is clamped to the hardware maximum and the engine cap of 512. Mixer configuration accepts `channels` and `softClip`.

## Mixer extensions

`audio.registerMixerExtension(extension)` and `audio.getMixerExtensions()` require `engine.audio.mixer.extension` and an engine mod manifest.

A mixer extension table accepts:

- `id`: optional extension identifier; defaults to `<modId>:mixer_ext`.
- `mode`: `"block"` by default, or `"sample"`.
- `process`: required Lua function.
- `state`: optional table retained as the extension's state; omit it or pass `nil` for a stateless extension.

### Per-block mode

Block mode is the default and invokes the callback once for each prepared audio block. At 48 kHz with 480 samples per block, that is 100 calls per second.

~~~lua
audio.registerMixerExtension({
    id = "example:soft_clip",
    mode = "block",
    state = { drive = 1.2 },
    process = function(samples, frames, channels, sampleRate, state)
        local drive = state.drive
        for i = 1, #samples do
            local x = samples[i] * drive
            samples[i] = x / (1.0 + math.abs(x))
        end
    end
})
~~~

The callback receives the interleaved PCM buffer, frame count, channel count, sample rate, and state. A colon-style method callback is also supported. The callback edits the buffer in place.

### Per-sample mode

Sample mode invokes Lua once per sample and requires the Upper permission `audio.pleaseNitrousINeedPerSampleLuaIBeg`. Its callback receives the current sample, its 1-based index, channel count, sample rate, and state. Returning a number replaces that sample; returning a non-number leaves the sample unchanged.

Per-sample processing is substantially more expensive than block processing. Prefer block mode unless the extension genuinely needs individual sample callbacks.

### Buffer and budget rules

The `samples` argument is native `FloatArrayLuaUserdata`, not a copied Lua table. It supports 1-based numeric reads and writes:

- `samples[1]` is the first sample.
- `#samples` is the active sample count.
- Out-of-range reads return `nil`; out-of-range writes raise a Lua error.
- The userdata exposes `len()`, `length()`, and `size()` helpers.

The base instruction budget is 500 per block in block mode and 500 per sample in sample mode. Each separately approved `audio.moreAudioBudget` grant adds 1,500 instructions, up to a hard cap of 10,000. The effective grant count is read from the mod manifest's permission record.

Extensions execute on the audio mixer processing thread inside `AudioMixer.mixNextBlock`. Lua is never executed inside `OboeCallback`. An instruction-budget overrun or runtime exception disables that extension after the current block, without intentionally disabling the mixer itself. Budget exhaustion logs:

~~~text
Hey mod dev, you NEED to use audio.moreAudioBudget.
~~~

`audio.getMixerExtensions()` returns snapshots with extension ID, owner mod ID, mode, instruction budget, number of extra grants, enabled state, disable reason, processed-block/sample counters, and state keys. There is no Lua-facing unregister function in this revision; the engine-side registry does provide owner-scoped unregister operations.

## Spatial audio and voice management

The following are engine behaviors, not additional content-mod Lua calls.

### Spatial perception

- Distance attenuation supports inverse-square, linear, and exponential models.
- Stereo panning uses the listener's camera-right vector and equal-power stereo panning.
- Reverb zones are classified as `open_sky`, `indoor_room`, or `enclosed_cave`, with chunk-cached classification.
- Occlusion uses a shared listener-centered 2D cache with packed 4-bit values. Two cells fit in one byte.
- Shape-aware occlusion accounts for full blocks, slabs, stairs, and custom mod shapes.
- Listener movement shifts the cache origin lazily. Geometry changes mark affected cells dirty for incremental tickwise recomputation.

The engine keeps the caller's original volume, attenuated effective volume, and adaptive sample-rate tier as separate values. Boost is also kept as a separate multiplier.

### Voice allocation and sum-mixing

Voice profiles are Low (64), Medium (128), High (256), Ultra (512), and Lubricious (custom, hardware-clamped). The default profile is selected using benchmark stability as well as reported hardware capability.

Voice priority combines effective volume, genre base priority, importance, and a pressure weight. UI/gameplay voices have reserved capacity. Under pressure, the engine culls, steals low-priority voices, and degrades eligible groups before sacrificing protected priority.

Sum-mixing is considered only for sounds that are marked `sum_mixable`, are in the same spatial partition, and are sufficiently close. It requires more than five simultaneous eligible voices and uses a dynamic group centroid. Set `sum_mixable: false` for sounds that should remain individually spatialized.

### Adaptive processing

The adaptive sample-rate tiers are 48, 36, 24, and 12 kHz, followed by culling below the lowest audible band. Transitions use asymmetric hysteresis and are committed at safe mixer-block boundaries. Music remains at 48 kHz and is excluded from adaptive sample-rate changes.

The mixer owns resampling to the device-negotiated output rate. Cubic interpolation is the default; linear interpolation is available as a lower-cost fallback. A separate low-pass filter is applied before downsampling to reduce aliasing.

## Audio benchmark and consent

After the main menu first finishes loading, Tessellate may offer a one-time audio benchmark prompt. The player can proceed or decline. Manual recalibration is available through Debug Settings and requires fresh consent for each run. Benchmarking is prohibited while an active world is open.

The benchmark runs on a background thread while gameplay is paused. Results show readable labels first, allow individual proposed changes to be accepted or rejected, and provide an expandable raw-metrics view. Declining selects conservative defaults rather than silently running the benchmark.

## Backend notes

On Android, AAudio is the target backend on API 27+; OpenSL ES is best-effort on API 24–26. Latency tuning is only available when the active backend supports it. Stream recreation behavior differs by backend. The backend reports the actual opened stream sample rate and frames-per-buffer; the mixer must use those negotiated values.

## Implementation references

All links below point to the source revision used for this page:

- [LuaAudioApi.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/app/src/main/java/com/nitrous/tessellate/modding/LuaAudioApi.kt)
- [ModCapabilities.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/core/src/main/java/com/nitrous/tessellate/modding/ModCapabilities.kt)
- [MixerExtensionSystem.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/core/src/main/java/com/nitrous/tessellate/audio/MixerExtensionSystem.kt)
- [FloatArrayLuaUserdata.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/app/src/main/java/com/nitrous/tessellate/modding/FloatArrayLuaUserdata.kt)
- [AudioBenchmark.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/core/src/main/java/com/nitrous/tessellate/audio/AudioBenchmark.kt)
- [SoundRegistry.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/core/src/main/java/com/nitrous/tessellate/audio/SoundRegistry.kt)
- [AudioManager.kt](https://github.com/alert-bake/Tessellate/blob/57cceda99c8a37dfc0f1622e7171d1fd36abfc19/core/src/main/java/com/nitrous/tessellate/audio/AudioManager.kt)
