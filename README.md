# atlas-076-deepfilternet3-vst3

**Noise print** · Attenuate noise with a spectral gain mask.

![Atlas 076 Noise print CLAP editor with Floor, Strength, Hold and Detail controls](docs/screenshot.png)

[More in Spectrum and repair](https://github.com/offlineartisan/gedk-atlas#spectrum-and-repair) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [Shuichi346/DeepFilterNet3-VST3](https://github.com/Shuichi346/DeepFilterNet3-VST3) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — DeepFilterNet3 neural noise suppression VST3

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-076-deepfilternet3-vst3/releases) page:

- **Linux (`x86_64`)**: `atlas-076-deepfilternet3-vst3-linux-x86_64.clap.tar.gz` — extract `atlas-076-deepfilternet3-vst3.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-076-deepfilternet3-vst3-macos-arm64.clap.tar.gz` — extract `atlas-076-deepfilternet3-vst3.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=76 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_076_deepfilternet3_vst3.so` to `atlas-076-deepfilternet3-vst3.clap`.
On macOS, package `target/release/libatlas_076_deepfilternet3_vst3.dylib` into `atlas-076-deepfilternet3-vst3.clap/Contents/MacOS/atlas-076-deepfilternet3-vst3`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
