# audio-mixer

English | [简体中文](README.zh-CN.md)

Pure-Lin mono/stereo software audio mixer consuming `lin-community/audio`'s `AudioBuffer` (`samples: List[F64]`).

Zero FFI, zero `unsafe`, and zero imports of `std.net`, `std.fs`, or `std.time` — portable across Native, `wasm32`, and `js`.

## Features

- Mono and stereo (`channels = 1` or `2`) software mixing into interleaved `List[F32]`
- Linear resampling for mismatched source/output sample rates (e.g. `44.1 kHz -> 48 kHz`)
- Stereo linear-balance panning (`-1.0` hard left, `0.0` unity center, `+1.0` hard right)
- Per-voice linear fade-in and end-of-clip fade-out envelopes
- Seamless looping (including fractional wrap across the loop seam when resampling)
- 2D inverse-distance attenuation `1 / (1 + d)` with movable listener position
- Master volume scaling with exact pass-through inside `[-1.0, 1.0]` and hard clamp (or optional `tanh` soft clipping via `SetSoftClip(true)`), sanitizing `NaN`/`±Inf`
- Pre-allocation voice cap (`MixerLimits.maxVoices`) and per-call frame cap (`MixerLimits.maxFramesPerMix`)
- Reusable internal `F64` accumulation scratch buffer and flat `List[Voice]` storage

## Installation

Add `audio-mixer` to `lin.toml` using an underscore alias (required for hyphenated registry package names in Lin `>= 0.22.0`):

```toml
[dependencies]
audio_mixer = { pkg = "lin-community/audio-mixer", version = ">=0.1.4" }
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
- `Mixer`: `New`, `Format`, `Limits`, `ActiveVoices`, `MasterVolume`, `SetMasterVolume`, `SoftClipEnabled`, `SetSoftClip`, `SetListenerPosition`, `Play`, `Stop`, `SetVolume`, `SetPan`, `SetPosition`, `Mix`

### Pan & Limiting Behavior

- **Pan law**: Linear balance (`gainL = clamp(1 - pan, 0, 1)`, `gainR = clamp(1 + pan, 0, 1)`), giving exact unity at center (`pan = 0.0`), hard left at `-1.0`, and hard right at `+1.0`.
- **Master limiting**: Default mode preserves exact values inside `[-1.0, 1.0]` and clamps outside (mapping `NaN -> 0.0`, `±Inf -> ±1.0`). Call `mixer.SetSoftClip(true)` to enable smooth `tanh` soft clipping on the master bus.
- **2D attenuation**: Distance `d = sqrt((x - lx)^2 + (y - ly)^2)`, gain `1 / (1 + d)`. Calling `SetPosition` automatically enables `spatial` for that voice.

## Performance Baselines

Measured with `lin bench . --samples 5 --time 200ms` on `lin 0.20.2` (`aarch64-macos`):

| Benchmark | Median | Mean | Throughput | B/op | allocs/op |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `BenchMixMono256` | `20.5 us` | `23.5 us` | `47.6 MB/s` | `1.0 KB` | `2` |
| `BenchMixStereo512` | `96.9 us` | `91.1 us` | `40.3 MB/s` | `4.0 KB` | `2` |
| `BenchResample44kTo48k` | `122.9 us` | `113.2 us` | `31.8 MB/s` | `4.1 KB` | `2` |
| `BenchMix32Voices256` | `728.0 us` | `742.0 us` | `2.7 MB/s` | `2.2 KB` | `2` |

`Mix` pre-allocates the returned `List[F32]` once with `List[F32].WithCapacity(totalOut)` (`2 allocs/op`: list header + backing buffer). The internal `F64` accumulation scratch buffer is reused across calls.

## Known Limitations

- Mono and stereo output only (no surround 5.1/7.1 panning matrix).
- Linear interpolation resampling only (no windowed-sinc or cubic interpolation in the mixer).
- No convolution reverb, EQ, or per-voice DSP effect chain.
- Software mixing only; audio device output belongs in backend bindings such as `miniaudio` or `openal`.
- `Mix` allocates and returns a new `List[F32]` on each call (sized once via `List[F32].WithCapacity`).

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
