<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/bloodshot-dark.svg">
    <img alt="Bloodshot" src="docs/brand/bloodshot-light.svg" width="400">
  </picture>

**A code-first film studio written in [Blood](https://github.com/anomalyco/blood).**

[Install](#install) · [Example films](docs/films.md) · [Make a film](skills/bloodshot/references/first-film.md) · [Docs](docs/)

</div>

> [!WARNING]
> **Bloodshot is early (`0.1.0`) and will change a lot, with no backward compatibility before `1.0`.**
> It targets Blood `0.0.23`.

Write a film in code instead of clicking through five different apps. Bloodshot
combines 3D modeling, path tracing, simulation, 2D motion graphics, compositing,
editing, and sound mixing in one codebase. Each film compiles to a single ~5 MB
native binary (system frameworks only on macOS, with optional OIDN; `wgpu-native`,
FFmpeg, and system media/font libraries on Linux and Windows), and every frame renders
independently with deterministic output — so you can preview, verify, or split
any frame across machines in any order and get the same pixels and audio.

- **3D modeling & textures.** Build meshes in code with lathes, sweeps, lofts, splines,
  subdivision, and parallel sparse SDF sculpting and booleans (up to `1024³`). Bake 16-bit
  procedural PBR textures and HDR environments directly in Blood, or import and export glTF/GLB.
- **Path tracing & shading.** Hardware-accelerated MetalRT on Apple Silicon (plus headless
  Linux CPU/WGSL) with OpenPBR materials, dispersion, subsurface scattering, wetness, hair
  fibers, physical cameras (depth of field and shutter motion blur), AgX/OCIO film-stock
  grading, and optional Open Image Denoise.
- **Simulation & FX.** Fluids, splashes, shallow water and wet films, fire and smoke plumes,
  fracture, hair grooming, procedural trees and foliage, particles, electrical arcs, and
  character rigging with lip-sync visemes.
- **2D motion & compositing.** Kinetic typography, isolated layers, masks, mattes,
  planar and point tracking, custom GPU shaders, and linear EXR plates.
- **Editing & delivery.** Multi-track timeline and `project` CLI with cuts, speed ramps,
  LUTs, and H.264, HEVC, ProRes, and EXR export.
- **Sound & mastering.** Keep picture and sound on one beat grid. Synthesize foley and music,
  trigger sample kits, duck music under dialogue, and master to a BS.1770-4 loudness target.
- **Built for fast iteration and agents.** Check every frame on the CPU in milliseconds for
  clipping, overlaps, and pops before rendering. Inspect any pixel with `--pick`, search the
  API with `catalog`, measure renders with `measure` and `qa`, and adjust typed parameters
  with `--set` without recompiling.

## Install

Bloodshot ships standalone CLI builds for **macOS arm64** and **Linux x86_64** from
[Anomaly Releases](https://anoma.ly/release/bloodshot/cli/stable.json). Pick whichever
install method fits your machine.

### Install script

Works on macOS arm64 and Linux x86_64:

```sh
curl -fsSL https://anoma.ly/release/bloodshot/cli/stable/install | sh
```

The installer verifies the macOS code signature or the Linux ed25519 signature, installs
`bloodshot` to `~/.local/bin`, and writes an `install.json` receipt. Use
`BLOODSHOT_INSTALL_CHANNEL=dev` for the dev channel or `BLOODSHOT_INSTALL_DIR` to change
the install directory. `bloodshot update` updates direct installs from the channel they
were installed from.

### Homebrew

macOS (Apple Silicon) and Linux x86_64:

```sh
brew install anomalyco/tap/bloodshot
```

Upgrade with `brew upgrade anomalyco/tap/bloodshot`.

### Arch Linux (AUR)

```sh
yay -S bloodshot-bin
```

Or use any other AUR helper; the package is `bloodshot-bin`.

### Build from source

For development, custom builds, or Windows x64 (experimental):

- **macOS 15+ with Apple Silicon:** install the latest Xcode Command Line Tools.
- **Linux x86_64:** install the packages listed in [Setup](docs/setup.md#linux-headless).
- **Windows x64:** see the experimental [Windows setup](docs/setup.md#windows-x64-headless).

Then run:

```sh
./scripts/bloodshot setup
./scripts/bloodshot build celadon
./target/celadon --still target/cup.png --at f57
```

This builds [Celadon](src/examples/flagship/celadon.blood) — a 160-line 3D path-traced
study of a turned ceramic cup with depth of field, live `--set` parameters, and GLB
export — and renders a single 1080p frame to `target/cup.png`. Run
`./scripts/bloodshot render celadon` for the full 2-second 1080p60 film, or
`./scripts/bloodshot render copper_relay` for a minimal 2.5-second 2D-and-audio starter
([Copper Relay](src/examples/flagship/copper_relay.blood)). See the
[first-film guide](skills/bloodshot/references/first-film.md) to write your own.

[Setup](docs/setup.md) installs the pinned Blood toolchain ([scripts/BLOOD_SHA](scripts/BLOOD_SHA))
locally via [install-toolchain.sh](scripts/install-toolchain.sh) for `macos-arm64`,
`linux-x86_64`, and `linux-arm64`. To build the standalone CLI locally, see the
[standalone CLI section](docs/setup.md#standalone-cli-macos-arm64-and-linux-x86_64).

## Model and light in 3D

From [Celadon](src/examples/flagship/celadon.blood), assign an OpenPBR ceramic glaze
to a revolved cup mesh and place it in the scene:

```blood
let clay = bloodshot.Material3D {
    albedo: v(0.219, 0.415, 0.36), roughness: 0.4, base_ior: 1.46
    clearcoat: 0.36, coat_roughness: table.settings.glaze, coat_ior: 1.49
}
s.instance(table.bowl, bloodshot.Transform3D {}, clay)
```

Change a parameter and re-render a still without recompiling:

```sh
./target/celadon --still target/cup.png --at f57 --set glaze=0.4 --set key_width=4.8
```

## Picture and sound on one clock

In [Copper Relay](skills/bloodshot/examples/copper_relay.blood), the same beat triggers
a sound and fades the lamp on over 64 ms:

```blood
fn brightness(t_ns: u64) -> f32 {
    let grid = bloodshot.BeatGrid.new(120.0)
    let contact = grid.beat_ns(3)
    bloodshot.ramp(t_ns, contact, bloodshot.ms(64))
}
```

[Filmmaking guide](skills/bloodshot/SKILL.md) · [Architecture](ARCHITECTURE.md) · [Glossary](docs/GLOSSARY.md) · [Style](docs/style.md) · [Contributing](AGENTS.md)

Bloodshot is [MIT licensed](LICENSE). [Report security issues privately](.github/SECURITY.md).