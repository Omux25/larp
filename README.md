# larp — AMD hybrid wave fix

A small fork of [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp), based on [v1.1.0-amd](https://github.com/gamingwithhomie/larp/releases/tag/v1.1.0-amd). It fixes broken facial geometry on the tested Radeon RX 9070 XT setup without forcing every shader through the Wave32 translation path.

## Why this exists

On the AMD Wave64 path, four compute shaders fail to emit host code. Facial animation can look broken: lips fold into the mouth, jaw geometry deforms, and blinking looks wrong. See [upstream issue #39](https://github.com/gamingwithhomie/larp/issues/39) for the original report and the related fix in [larp-amd](https://github.com/iceboerg00/larp-amd/commit/750aabb).

Forcing `LARP_HOST_MAX_WAVE=32` resolves the translation errors, but on the tested RX 9070 XT it also caused severe cutscene slowdowns. This fork uses the existing Wave32 lowering path only for the four affected shader containers. Everything else keeps the adapter's normal wave selection.

## Installation

1. Start with a working **v1.1.0-amd** Larp runtime. Keep its existing configuration, shader replacements, dependencies, and saves.
2. Back up `bin\larp.exe` and replace it with the executable from the [release](https://github.com/Omux25/larp/releases/latest), or build it yourself below.
3. Remove any global `LARP_HOST_MAX_WAVE=32` override from your launch script or environment. On a supported AMD adapter, leave it unset or use `64`. The four exceptions are automatic.
4. Launch through your existing Larp launcher. The first launch may rebuild the shader/pipeline cache; leave the old cache and save data in place.

This is a drop-in renderer change, not a full runtime package. It does not include the game, game assets, drivers, or vendor DLLs.

## Configuration

No new configuration variable is required. Keep your normal `options.ini` and existing launcher. If you prefer explicit environment variables, these are examples for a 1440p, 16 GB AMD GPU setup; set them in your launcher after any conflicting settings.

| Variable | Example | Purpose |
| --- | --- | --- |
| `LARP_HOST_MAX_WAVE` | `64` (or unset) | Normal AMD translation mode; four exceptions are automatic |
| `LARP_RESOLUTION` | `2560x1440` | Output resolution |
| `LARP_UPSCALER` | `fsr` | FSR upscaler / native AA |
| `LARP_UPSCALER_SCALE` | `0.6666667` | Quality; `0.85` for 85%, `1.0` for native AA |
| `LARP_FRAME_RATE` | `40` | Title frame-rate target |
| `LARP_FRAME_GENERATION` | `2x` or `off` | One generated frame per rendered frame, or disabled |
| `LARP_FRAME_GENERATOR` | `fsr` | FSR frame generation |

Start with Quality and frame generation off when troubleshooting. Native AA and frame generation are optional; neither is needed for the facial fix. Keep the existing `LARP_SHADER_REPLACE` path intact: two of the four affected shaders use upstream replacements.

## What was tested

Windows 11, Ryzen 7 7800X3D, RX 9070 XT 16 GB, 32 GB RAM. All four previously rejected shader containers emitted valid DXIL and successfully created D3D12 pipelines. Twelve unaffected control shaders produced identical translation reports to stock Wave64.

| Translation mode | Affected shaders emitted | Mean base FPS* | Max missing-pipeline commands/frame* |
| --- | ---: | ---: | ---: |
| Stock Wave64 | 0/4 | 43.2 | 28 |
| Forced Wave32 | 4/4 | 28.5 | 0 |
| Hybrid | 4/4 | 42.8 | 0 |

*Local telemetry, 1440p FSR Quality, frame generation off, completed pipeline queue, 3,000–5,000 draws/frame. Respectively 21, 33 and 21 five-second samples. Different scenes; not a controlled benchmark or a general FPS claim. Forced Wave32 reached 8–15 FPS in cutscenes; the hybrid build restored normal facial animation in the local play test.

No promise of crash-free gameplay. Native resolution and frame generation may still encounter upstream GPU/device or loading issues. RDNA3, other drivers, and other platforms have not been tested with this patch.

## Build

Install the Visual Studio C++ build tools and Windows SDK. From a Developer Command Prompt:

    cargo build --release --locked -p larp --target x86_64-pc-windows-msvc

The pinned Rust toolchain is selected by `rust-toolchain.toml`. Output: `target\x86_64-pc-windows-msvc\release\larp.exe`.

See [implementation and validation notes](docs/hybrid-wave.md) for the exact shader hashes and technical details. The [original upstream README](README.upstream.md) and existing documentation are retained.

GPL-3.0-or-later; see [LICENSE](LICENSE). Credit to the VIctory, Larp, and larp-amd contributors. Not affiliated with the game developer or publisher.
