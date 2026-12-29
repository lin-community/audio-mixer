# audio-mixer

English | [简体中文](README.zh-CN.md)

Pure-Lin mono/stereo software audio mixer consuming `lin-community/audio`'s `AudioBuffer` (`samples: List[F64]`).

Zero FFI (`[pure]`), zero imports of `std.net`, `std.fs`, or `std.time`, and zero `unsafe` in any public API (private `core.simd` kernels are isolated in `src/simd_*.lin`) — portable across Native, `wasm32`, and `js`.

## Features

- Mono and stereo (`channels = 1` or `2`) software mixing into interleaved `List[F32]`
- Linear resampling for mismatched source/output sample rates (e.g. `44.1 kHz -> 48 kHz`)
- Stereo linear-balance panning (`-1.0` hard left, `0.0` unity center, `+1.0` hard right)
- Per-voice linear fade-in and end-of-clip fade-out envelopes
- Seamless looping (including fractional wrap across the loop seam when resampling)
- 2D inverse-distance attenuation `1 / (1 + d)` with movable listener position
- Master volume scaling with exact pass-through inside `[-1.0, 1.0]` and hard clamp (or optional `tanh` soft clipping via `SetSoftClip(true)`), sanitizing `NaN`/`±Inf`
- Pre-allocation voice cap (`MixerLimits.maxVoices`) and per-call frame cap (`MixerLimits.maxFramesPerMix`)
- Reusable internal `F32` accumulation scratch buffer, flat `List[Voice]` storage, and zero-allocation `MixInto(dst, frames)` callback API

## Installation

Add `audio-mixer` to `lin.toml` using an underscore alias (required for hyphenated registry package names in Lin `>= 0.22.0`):

```toml
[dependencies]
audio_mixer = { pkg = "lin-community/audio-mixer", version = ">=0.1.5" }
"lin-community/audio" = ">=0.1.3"
```

## Quick Start

```lin
import audio
import audio_mixer

fun Demo() -> List[F32] {
	var mixer = match audio_mixer.Mixer.New(
		audio_mixer.MixerFormat.Stereo(48000),
		audio_mixer.MixerLimits.Default(),
	) {
		.Ok(m) => m
		.Err(e) => panic(e.Message())
	}

	let tone = audio.Sine(440.0, 44100, 4410, 0.5)
	let voice = match mixer.Play(tone, audio_mixer.PlayOptions{
		volume: 0.8
		pan: -0.25
		fadeInFrames: 64
		fadeOutFrames: 64
		spatial: true
		x: 3.0
		y: 4.0
	}) {
		.Ok(id) => id
		.Err(e) => panic(e.Message())
	}

	let pcm = mixer.Mix(512)
	_ = mixer.Stop(voice)
	pcm
}
```

## Public API Summary

- Errors: `MixerErrorKind` (`InvalidFormat`, `InvalidConfig`, `MaxVoices`, `UnknownVoice`), `MixerError` (`kind`, `message`, `Message()`, `ToString()`)
- Config & options: `MixerLimits { maxVoices = 128; maxFramesPerMix = 65536 }`, `MixerFormat { sampleRate = 48000; channels = 2 }`, `PlayOptions { volume = 1.0; pan = 0.0; looping = false; fadeInFrames = 0; fadeOutFrames = 0; x = 0.0; y = 0.0; spatial = false }`
- Helpers: `IsFinite`, `ClampOutput`, `SoftClipSample`, `DistanceAttenuation`
- `Mixer`: `New`, `Format`, `Limits`, `ActiveVoices`, `MasterVolume`, `SetMasterVolume`, `SoftClipEnabled`, `SetSoftClip`, `SetListenerPosition`, `Play`, `Stop`, `SetVolume`, `SetPan`, `SetPosition`, `Mix`, `MixInto`

### Pan & Limiting Behavior

- **Pan law**: Linear balance (`gainL = clamp(1 - pan, 0, 1)`, `gainR = clamp(1 + pan, 0, 1)`), giving exact unity at center (`pan = 0.0`), hard left at `-1.0`, and hard right at `+1.0`.
- **Master limiting**: Default mode preserves exact values inside `[-1.0, 1.0]` and clamps outside (mapping `NaN -> 0.0`, `±Inf -> ±1.0`). Call `mixer.SetSoftClip(true)` to enable smooth `tanh` soft clipping on the master bus.
- **2D attenuation**: Distance `d = sqrt((x - lx)^2 + (y - ly)^2)`, gain `1 / (1 + d)`. Calling `SetPosition` automatically enables `spatial` for that voice.

## Performance Baselines

Apple M6 (`arm64`, `Lin 0.22.0-rc.1 --opt speed`, 100% pure Lin SIMD `F32x4` / `F32x8`):

| Workload | v0.1.4 | v0.1.5 (`Mix`) | v0.1.5 (`MixInto`, 0-alloc) | Speedup | Reference (`clang -O3` C, reused dst) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `MixMonoToStereo` 512 | `5.31 us` | **`0.95 us`** | `1.28 us` | **5.59×** | `0.28 us` |
| `MixSoftClip` 4096 (Padé `[9/8]` `tanh`) | `21.12 us` | **`5.32 us`** | **`4.51 us`** | **4.68×** | `12.29 us` |
| `MixSoftClip` 512 | `2.88 us` | **`0.99 us`** | — | **2.91×** | — |
| `ResampleMonoToStereo` 44.1k→48k 512 | `6.11 us` | **`2.81 us`** | — | **2.18×** | — |
| `ResampleStereo` 44.1k→48k 512 | `5.41 us` | **`2.79 us`** | **`2.56 us`** | **2.11×** | `1.03 us` |
| `Mix32Voices` 256 (16×48k + 16×44.1k) | `40.54 us` | **`19.64 us`** | — | **2.06×** | — |
| `MixHardClamp` 4096 | `4.66 us` | **`3.15 us`** | **`2.31 us`** | **2.02×** | `1.52 us` |
| `MixStereo` 512 | `0.91 us` | **`0.78 us`** | — | **1.16×** | — |
| `MixMono` 256 | `0.57 us` | **`0.52 us`** | — | **1.09×** | — |

`MixInto` writes directly into a caller-owned `List[F32]` with zero heap allocations after initial capacity growth; `Mix` pre-allocates the returned `List[F32]` once with `List[F32].WithCapacity(totalOut)`. The internal `F32` accumulation scratch buffer is reused across calls.

## Known Limitations

- Mono and stereo output only (no surround 5.1/7.1 panning matrix).
- Linear interpolation resampling only (no windowed-sinc or cubic interpolation in the mixer).
- No convolution reverb, EQ, or per-voice DSP effect chain.
- Software mixing only; audio device output belongs in backend bindings such as `miniaudio` or `openal`.
- `Mix` allocates and returns a new `List[F32]` on each call (use `MixInto(dst, frames)` for zero-allocation audio callbacks).

## Development

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

Built for [Lin](https://github.com/linlang-dev/lin).

## License

Apache-2.0
