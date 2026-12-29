# audio-mixer

[English](README.md) | 简体中文

纯 Lin 实现的单声道/立体声软件混音器，直接消费 `lin-community/audio` 的 `AudioBuffer`（样本类型为 `List[F64]`）。

零 FFI（`[pure]`）、不依赖 `std.net` / `std.fs` / `std.time`，公开 API 零 `unsafe`（内部 `core.simd` 内核严格隔离在 `src/simd_*.lin`）— 可原生编译至 Native、`wasm32` 与 `js`。

## 功能特性

- 支持单声道与立体声（`channels = 1` 或 `2`）软件混音，输出交错 `List[F32]`
- 线性重采样，支持不同采样率音源自动混入目标采样率（如 `44.1 kHz -> 48 kHz`）
- 立体声线性平衡声像（`-1.0` 全左、`0.0` 居中单位增益、`+1.0` 全右）
- 独立声部线性淡入（`fadeInFrames`）与非循环尾部淡出（`fadeOutFrames`）包络
- 无缝循环回绕（含重采样跨循环边界的分数插值回绕）
- 二维反距离衰减 `1 / (1 + d)`，支持动态更新听者坐标
- 主总线音量缩放与防爆音保护：默认在 `[-1.0, 1.0]` 内保持精确线性增益、超出硬限幅并过滤 `NaN`/`±Inf`；可选 `SetSoftClip(true)` 开启平滑 `tanh` 软限幅
- 分配前硬上限控制：`MixerLimits.maxVoices` 与 `MixerLimits.maxFramesPerMix`
- 内部复用 `F32` 累加缓冲、扁平 `List[Voice]` 声部池，并提供零分配 `MixInto(dst, frames)` 实时回调接口

## 安装依赖

在 `lin.toml` 中请使用下划线别名引入（Lin `>= 0.22.0` 要求含连字符的注册表包名使用下划线内联表别名）：

```toml
[dependencies]
audio_mixer = { pkg = "lin-community/audio-mixer", version = ">=0.1.5" }
"lin-community/audio" = ">=0.1.3"
```

## 快速开始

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

## 公开 API 概览

- 错误类型：`MixerErrorKind`（`InvalidFormat`、`InvalidConfig`、`MaxVoices`、`UnknownVoice`）、`MixerError`（`kind`、`message`、`Message()`、`ToString()`）
- 配置与选项：`MixerLimits { maxVoices = 128; maxFramesPerMix = 65536 }`、`MixerFormat { sampleRate = 48000; channels = 2 }`、`PlayOptions { volume = 1.0; pan = 0.0; looping = false; fadeInFrames = 0; fadeOutFrames = 0; x = 0.0; y = 0.0; spatial = false }`
- 辅助函数：`IsFinite`、`ClampOutput`、`SoftClipSample`、`DistanceAttenuation`
- `Mixer` 方法：`New`、`Format`、`Limits`、`ActiveVoices`、`MasterVolume`、`SetMasterVolume`、`SoftClipEnabled`、`SetSoftClip`、`SetListenerPosition`、`Play`、`Stop`、`SetVolume`、`SetPan`、`SetPosition`、`Mix`、`MixInto`

### 声像与限幅说明

- **声像规律**：线性平衡声像（`gainL = clamp(1 - pan, 0, 1)`、`gainR = clamp(1 + pan, 0, 1)`），`pan = 0.0` 时左右增益均为 `1.0`，保持单/立体声居中精确单位增益。
- **主总线限幅**：默认模式在 `[-1.0, 1.0]` 内逐位精确无失真，超出范围硬限幅（并将 `NaN -> 0.0`、`±Inf -> ±1.0`）；调用 `mixer.SetSoftClip(true)` 可切换至 `tanh` 平滑软限幅。
- **二维衰减**：距离 `d = sqrt((x - lx)^2 + (y - ly)^2)`，衰减系数 `1 / (1 + d)`；调用 `SetPosition` 会自动为该声部开启 `spatial`。

## 性能基准（Performance Baselines）

Apple M6（`arm64`，`Lin 0.22.0-rc.1 --opt speed`，100% 纯 Lin SIMD `F32x4` / `F32x8`）：

| 场景 | v0.1.4 | v0.1.5（`Mix`） | v0.1.5（`MixInto` 零分配） | 加速比 | 参考（`clang -O3` C，复用输出缓冲） |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `MixMonoToStereo` 512 | `5.31 us` | **`0.95 us`** | `1.28 us` | **5.59×** | `0.28 us` |
| `MixSoftClip` 4096（Padé `[9/8]` `tanh`） | `21.12 us` | **`5.32 us`** | **`4.51 us`** | **4.68×** | `12.29 us` |
| `MixSoftClip` 512 | `2.88 us` | **`0.99 us`** | — | **2.91×** | — |
| `ResampleMonoToStereo` 44.1k→48k 512 | `6.11 us` | **`2.81 us`** | — | **2.18×** | — |
| `ResampleStereo` 44.1k→48k 512 | `5.41 us` | **`2.79 us`** | **`2.56 us`** | **2.11×** | `1.03 us` |
| `Mix32Voices` 256（16×48k + 16×44.1k） | `40.54 us` | **`19.64 us`** | — | **2.06×** | — |
| `MixHardClamp` 4096 | `4.66 us` | **`3.15 us`** | **`2.31 us`** | **2.02×** | `1.52 us` |
| `MixStereo` 512 | `0.91 us` | **`0.78 us`** | — | **1.16×** | — |
| `MixMono` 256 | `0.57 us` | **`0.52 us`** | — | **1.09×** | — |

`MixInto` 直接写入调用方提供的 `List[F32]`，容量稳定后零堆分配；`Mix` 通过 `List[F32].WithCapacity(totalOut)` 一次性预分配返回缓冲；内部 `F32` 累加缓冲在多次调用间复用。

## 已知限制（Known Limitations）

- 仅支持单声道与立体声输出（不含 5.1/7.1 环绕声像矩阵）。
- 仅提供线性插值重采样（混音器内暂未集成 windowed-sinc 或三次插值）。
- 不包含卷积混响、EQ 或声部级效果链。
- 仅负责纯软件混音，不直接驱动声卡设备输出（请配合 `miniaudio` / `openal` 使用）。
- 每次调用 `Mix` 都会分配并返回新的 `List[F32]`（实时音频回调请使用零分配的 `MixInto(dst, frames)`）。

## 开发与验证

```bash
lin fetch .
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

基于 [Lin](https://github.com/linlang-dev/lin) 语言构建。

## 许可证

Apache-2.0
