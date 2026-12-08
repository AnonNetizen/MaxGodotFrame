# MaxGodotFrame

[简体中文](README.md) | **English**

A lightweight foundational plugin for Godot 4.7+ .NET scoped strictly to two domain-free utilities: **deterministic restorable RNG streams** and **host-driven music/SFX playback**. Zero external dependencies, works from both C# (including standalone pure-C# rules libraries) and GDScript, and requires no editor plugin activation at runtime.

## Feature Overview

| Module | Capabilities | Component |
|---|---|---|
| Deterministic RNG (Pure C# Core) | Isolated `xoshiro256**` + SplitMix64 instances, UTF-8 keyed deterministic sub-seed derivation, unbiased `NextInt` rejection sampling, 32-byte little-endian state export/import | [RandomStream](core/RandomStream.cs) |
| Godot RNG Wrapper | Variant-friendly wrapper for GDScript and Godot nodes (signed 64-bit `long` seeds, sub-stream derivation, and `PackedByteArray` state) | [FrameRandom](runtime/FrameRandom.cs) |
| Music & SFX Playback | Single-channel BGM with resume-same-stream guard, voice-capped SFX pool (`MaxVoices` 1–32), tree-pause semantics & bus routing | [FrameAudio](runtime/FrameAudio.cs) |

## Installation & Build

- **Environment**: Godot 4.7.2 .NET and .NET 8 SDK.
- **Setup**: Place this repository at `addons/max_godot_frame/` inside your host project. Keep Godot's default source inclusion and `<EnableDynamicLoading>true</EnableDynamicLoading>` in the host `.csproj`.
- **Standalone Pure-C# Reference**: Pure-C# rule engines or unit test assemblies can reference [`core/MaxGodotFrame.Random.csproj`](core/MaxGodotFrame.Random.csproj) directly. If your Godot host switches to referencing that `.csproj`, exclude `addons/max_godot_frame/core/**/*.cs` from the host's Compile items to avoid duplicate type compilation; `runtime/` wrappers continue compiling in the Godot project.

---

## Feature Modules

### 1. Deterministic RNG (`RandomStream` & `FrameRandom`)

- **Algorithm & Unbiased Sampling**: [RandomStream](core/RandomStream.cs) implements `xoshiro256starstar-splitmix64-v1`, seeding four 64-bit state words via SplitMix64. `NextInt(int exclusiveMaximum)` uses rejection sampling over `[0, exclusiveMaximum)` to eliminate modulo bias.
- **Exact State Snapshots**: `ExportState()` returns a fresh 32-byte little-endian buffer; `ImportState(algorithm, state)` validates the algorithm identifier, length, and non-zero state before mutating the stream (throwing `ArgumentException` cleanly on invalid input). Always persist both the algorithm ID and the 32-byte state rather than the initial seed alone.
- **Deterministic Sub-Seed Derivation (`SubSeedDerivation`)**: `RandomStream.DeriveSeed(masterSeed, key)` implements `fnv1a64-splitmix64-v1` over the UTF-8 bytes of a non-empty key (never using process-randomized `string.GetHashCode()`); `CreateSubStream(masterSeed, key)` and `ReseedSub(masterSeed, key)` produce isolated domain streams from one master seed.
- **Godot / GDScript Wrapper**: [FrameRandom](runtime/FrameRandom.cs) preserves all 64 seed bits in a signed `long`, serializes state as `PackedByteArray`, and exposes `GetSubSeedDerivation()`, `DeriveSubSeed(masterSeed, key)`, `ReseedSub(masterSeed, key)`, and `CreateSubStream(masterSeed, key)`, returning `false` with a Godot error if `RestoreState` receives invalid data.

```csharp
using MaxGodotFrame.Random;

var rng = new RandomStream(42);
byte[] saved = rng.ExportState();
int firstRoll = rng.NextInt(10);

var restored = new RandomStream(0);
restored.ImportState(RandomStream.Algorithm, saved);
// restored.NextInt(10) == firstRoll

var shopRng = RandomStream.CreateSubStream(42, "shop");
var combatRng = RandomStream.CreateSubStream(42, "combat");
```

```gdscript
var rng = load("res://addons/max_godot_frame/runtime/FrameRandom.cs").new()
rng.Reseed(42)
var saved: PackedByteArray = rng.ExportState()
var value: int = rng.NextInt(10)
assert(rng.RestoreState(rng.GetAlgorithm(), saved))
assert(rng.NextInt(10) == value)

var shop_rng = rng.CreateSubStream(42, "shop")
var combat_rng = rng.CreateSubStream(42, "combat")
assert(rng.DeriveSubSeed(42, "shop") != rng.DeriveSubSeed(42, "combat"))
```

> Each stream instance is single-threaded; independent instances never share global state.

### 2. Music & Sound Effects (`FrameAudio`)

[FrameAudio](runtime/FrameAudio.cs) extends `Node` (`ProcessMode = Always`) and works as soon as it enters the scene tree:

- **Background Music (`PlayMusic(AudioStream stream)`)**: Reuses a single internal `AudioStreamPlayer` and keeps current playback position if called again with the same active stream. Looping follows the stream's own loop setting. Control playback with `PauseMusic(bool paused)` and `StopMusic()`.
- **Voice-Limited SFX Pool (`PlayEffect(AudioStream stream, bool pauseWithTree = true)`)**: Enforces `MaxVoices` (default `8`, clamped `1–32`), recycling the oldest voice when full and freeing finished players automatically. Pass `pauseWithTree = true` for gameplay SFX or `false` for pause/settings UI previews (pass both arguments explicitly from GDScript).
- **Bus Routing & Cleanup**: Assign existing host buses via `MusicBus` and `EffectsBus` (both default to `Master`; the node never creates project buses). Inspect active voices with `GetVoiceCount()` and release all players via `StopEffects()`, `StopAll()`, or automatically on `_ExitTree()`.

```csharp
var audio = new MaxGodotFrame.FrameAudio { MusicBus = "Music", EffectsBus = "SFX", MaxVoices = 12 };
AddChild(audio);
audio.PlayMusic(musicStream);
audio.PlayEffect(clickSfx, pauseWithTree: false);
```

```gdscript
var audio = load("res://addons/max_godot_frame/runtime/FrameAudio.cs").new()
add_child(audio)
audio.PlayMusic(preload("res://music.wav"))
audio.PlayEffect(preload("res://click.wav"), false)
```

---

## Scope & Boundaries

- **Strictly Orthogonal**: Audio never reads RNG, and RNG holds no engine or global state.
- **Nothing Else**: No save files, settings UI, localization, logging, or bundled audio assets; stream ownership, bus mix levels, and persistence policies live entirely in the host project.
- Before quitting the engine, stop audio via `StopAll()` and allow one mix cycle so looping streams release cleanly.

## License

Released under the [MIT License](LICENSE). See [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt) for algorithm provenance and public-domain notices. Keep Godot-generated `.cs.uid` files with the source.
