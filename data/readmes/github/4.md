<div align="center">

# simbox

**The all-in-one Linux orchestrator & performance layer for Apple’s ecosystem.**
Built on top of [`x86sim`](https://github.com/x86sim/x86sim), [`reims-vgpu`](https://github.com/steelbrain/reims-vgpu), and [`xtool`](https://github.com/xtool-org/xtool) — unifying unmodified ARM64 **iOS, iPadOS, watchOS, tvOS & visionOS 27.2** simulators (zero macOS VM), full **Mac-free SwiftUI / XCTest / React Native / Flutter** builds, and **instant-wake macOS 26 & 27 KVM** behind one open-source CLI.

[![CI](https://github.com/anshpay/simbox/actions/workflows/ci.yml/badge.svg)](https://github.com/anshpay/simbox/actions/workflows/ci.yml)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-18181b?style=flat)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-2952ff?style=flat)](https://github.com/anshpay/simbox/blob/main/LICENSE)
[![Linux](https://img.shields.io/badge/platform-Linux%20x86__64%20%7C%20ARM64-2c2c2e?style=flat)](#hardware-portability)

</div>

> **Before you download simbox**
>
> Apple restricts Xcode and SDK use to Apple hardware running macOS and prohibits running macOS on non-Apple hosts. These limits apply even to local testing. Violations can put your app and your team's Apple Developer Program membership at risk, including app rejection or removal, certificate revocation and membership termination. [Read the risks and Apple terms](https://github.com/anshpay/simbox/blob/main/NOTICE.md#apple-licensing-risks).

<div align="center">
<p>
  <a href="#live-demos">Live Demos</a> ·
  <a href="#benchmarks">Benchmarks</a> ·
  <a href="#quickstart">Quickstart</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#mac-free-apple-dev-loop-simbox-dev--simbox-turbo">Mac-Free Dev Loop</a> ·
  <a href="#hardware-portability">Hardware Support</a> ·
  <a href="#one-click-cloud-deploy">Cloud Deploy</a> ·
  <a href="https://github.com/anshpay/simbox/blob/main/docs/MULTI_PLATFORM_NATIVE_SPEED.md">Full Matrix</a>
</p>

<br />

<table>
  <tr>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/anshpay/simbox/main/docs/assets/boot-collapse.png" alt="simbox Boot Time Collapse" width="100%" /></td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/anshpay/simbox/main/docs/assets/benchmark-matrix.png" alt="simbox Multi-Platform Benchmarks" width="100%" /></td>
    <td align="center" width="33%"><img src="https://raw.githubusercontent.com/anshpay/simbox/main/docs/assets/memory-footprint.png" alt="simbox Zero-VM Memory Footprint" width="100%" /></td>
  </tr>
</table>

</div>

---

## Live Demos

Every clip below was captured live at 1080p60 on a single `x86_64` Linux laptop (AMD Ryzen 7 5800H · Radeon Vega `RADV` · `/dev/udmabuf`):

<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/anshpay/simbox/main/docs/assets/demos/iphone-duo.gif" alt="Foldable iPhone Duo on Linux" width="100%" /><br />
      <b>Foldable iPhone Duo (iOS 27.2 · 3D Hinge, Zero VM)</b>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/anshpay/simbox/main/docs/assets/demos/ios-iphone18max.gif" alt="iPhone 18 Pro Max iOS 27.2 on Linux" width="100%" /><br />
      <b>iPhone 18 Pro Max (iOS 27.2 · Face ID, 60fps Metal)</b>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/anshpay/simbox/main/docs/assets/demos/ipados-ipad-pro-m5.gif" alt="iPad Pro M5 iPadOS 27.2 on Linux" width="100%" /><br />
      <b>iPad Pro 13-inch M5 (iPadOS 27.2 · Landscape &amp; Trackpad)</b>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/anshpay/simbox/main/docs/assets/demos/watchos-watch-ultra-4.gif" alt="Apple Watch Ultra 4 watchOS 27.2 on Linux" width="100%" /><br />
      <b>Apple Watch Ultra 4 (watchOS 27.2 · Crown, Double Tap, Action)</b>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/anshpay/simbox/main/docs/assets/demos/tvos-apple-tv-4k.gif" alt="Apple TV 4K tvOS 27.2 on Linux" width="100%" /><br />
      <b>Apple TV 4K (tvOS 27.2 · 4K 3840×2160 &amp; Siri Remote)</b>
    </td>
    <td align="center" width="50%">
      <img src="https://raw.githubusercontent.com/anshpay/simbox/main/docs/assets/demos/macos-26-kvm.gif" alt="macOS 26 Tahoe KVM on Linux" width="100%" /><br />
      <b>macOS 26.7.3 Tahoe KVM (Live Desktop · 0% CPU Standby &amp; Wake)</b>
    </td>
  </tr>
</table>

---

## Why `simbox`?

Developing and testing Apple apps on Linux usually meant slow nested VMs, 40+ GiB Xcode installations, and 3-minute cold boots. `simbox` combines two complementary backends behind a single zero-dependency Python CLI:

1. **Linux-Native Apple 27.2 Simulators (`simbox native` + `simbox dev` + `simbox turbo`, powered by [`x86sim`](https://github.com/x86sim/x86sim))**
   - Runs Apple’s unmodified ARM64 **iOS 27.2, iPadOS 27.2, watchOS 27.2, tvOS 27.2, and visionOS 27.2** simulators directly on `x86_64` Linux with **zero macOS VM** and **hardware Metal-over-Vulkan**.
   - Supports **iPhone 18 Pro**, **iPhone 18 Pro Max**, dual-display foldable **iPhone Duo** (`V68.usdz` 3D hinge + cover/inner displays + `0°`/`90°`/`180°` fold), **iPad Pro 13-inch (M5)**, **Apple Watch Ultra 4 (49mm)** (pairing, Digital Crown, `doubletap`/`wristflick`), **Apple TV 4K (4th gen)** (Siri Remote), and **Apple Vision Pro**.
   - **Full Mac-free Apple dev loop on Linux:** slim `3.1 GiB` 9-platform Xcode 27.2 Swift SDK, **`1.16s` incremental SwiftUI rebuilds**, **`8.30s` real ARM64 iOS 27.2 `XCTest`**, Swift LLDB (`po`/`expression`), CocoaPods, React Native/Expo, Flutter, and release tooling.
   - **66 ms warm macOS CLI userland** (`plutil`, `otool`, `codesign`, `clang`, `sw_vers`) via rootless Darling (zero `sudo`).

2. **Instant-On Full macOS VM Engine (`simbox vm` + `simbox iphone`, powered by [`reims-vgpu`](https://github.com/steelbrain/reims-vgpu) + QEMU/KVM + Ambrosia)**
   - **`macos26-x64` (Tahoe KVM):** **16.2s** cold boot to SSH, **46.9 ms** QMP RAM standby at **0.00% CPU**, **316 ms** median instant wake to live SSH, 60 fps Metal, Xcode 26.
   - **`macos27-arm64` (Golden Gate):** Genuine ARM64 macOS 27 via `reims-vgpu` + Ambrosia `vmapple` + hardware Vulkan Metal (native KVM on `aarch64` Linux; 4-vCPU MTTCG + 2 GiB TB cache + QMP instant standby/wake on `x86_64`).
   - **13 built-in Mac display presets** (`macbook-air-13`, `macbook-pro-14`, `macbook-pro-16`, `mac-studio`, `studio-display`, `pro-display-xdr`, etc.), btrfs CoW reflink snapshots, SSH `simctl`, Metro/Expo port forwarding, and T3 Code SSH Device Host integration.

---

## Benchmarks

All numbers below were **live-verified** on an ordinary `x86_64` Linux laptop (**AMD Ryzen 7 5800H · 15 GiB RAM · integrated Radeon Vega `RADV RENOIR` + `/dev/udmabuf` · Linux 7.2**):

### Multi-Platform Boot, Wake & Memory

| Platform / Device | Backend | Warm Boot / Wake | RAM / Idle CPU | Verified Capabilities |
| --- | --- | ---: | ---: | --- |
| **macOS 26.4 CLI** (`plutil`, `otool`, `codesign`, `clang`) | Zero-VM Darling | **66 ms** | Minimal | Rootless Linux-native macOS CLI userland |
| **macOS 26.7.3 (Tahoe) KVM** | `reims-vgpu` KVM | **316 ms** wake (`16.2s` cold) | **0.00% CPU** standby | 46.9 ms QMP pause, 60 fps Metal, live `simctl` |
| **Apple TV 4K (4th gen)** (`tvOS 27.2`) | Zero-VM `x86sim` | **10.24 s** | 1.70 GiB | 4K `3840×2160` Liquid Glass PNGs, Siri Remote |
| **iPad Pro 13-inch (M5)** (`iPadOS 27.2`) | Zero-VM `x86sim` | **11.28 s** | 2.09 GiB | Portrait/landscape Retina PNG, `pointer`, `trackpad`, `rotate` |
| **Apple Watch Ultra 4** (`watchOS 27.2`) | Zero-VM `x86sim` | **14.39 s** | 1.36 GiB | **101 ms** Retina PNG, iPhone pairing, Crown, `doubletap` |
| **iPhone 18 Pro** (`iOS 27.2`, AOT) | Zero-VM `x86sim` | **26.21 s** | 2.57 GiB | **280–394 ms** 3× Retina PNG, 0.87s RN launch, Face ID |
| **iPhone 18 Pro Max** (`iOS 27.2`, AOT) | Zero-VM `x86sim` | **30.46 s** | 2.84 GiB | **232 ms** Retina PNG, Face ID enroll+match, AX snapshot |
| **iPhone Duo** (foldable, `iOS 27.2`) | Zero-VM `x86sim` | **42.29 s** | 4.89 GiB | `V68.usdz` 3D hinge, dual `1398×2034` + `2853×2007` PNGs |

### Live End-to-End Mac-Free SwiftUI & XCTest Loop (`iphone18`, iOS 27.2)

| Step | Command | Result | Elapsed |
| --- | --- | --- | ---: |
| Scaffold SwiftUI app | `simbox dev new SmokeApp` | SwiftUI project | **0.27 s** |
| **Incremental Swift rebuild** | `simbox dev build` (warm) | `Build complete!` | **1.16 s** |
| Cold SwiftUI build | `simbox dev build SmokeApp --device iphone18` | `SmokeApp.app` | **56.34 s** |
| **ARM64 iOS 27.2 `XCTest`** | `simbox dev test SmokeApp --device iphone18 --xctest` | `1 passed, 0 failed` (`0.011s` in-sim) | **8.30 s** |
| **3× Retina PNG screenshot** | `simbox native screenshot iphone18` | `1206×2622` Dynamic Island + SwiftUI | **0.28 s** |
| **Accessibility (AX) snapshot** | `simbox turbo snapshot iphone18 --text` | Live SwiftUI tree (`@e6`, `@e7`) | **0.46 s** |
| Slim 9-platform Xcode 27.2 SDK | `xtool sdk install --slim` | All 9 Apple SDKs (`ready_sim: true`) | **3.1 GiB** |

> See [docs/MULTI_PLATFORM_NATIVE_SPEED.md](https://github.com/anshpay/simbox/blob/main/docs/MULTI_PLATFORM_NATIVE_SPEED.md) for the complete methodology, per-platform disk guards, and QEMU `vmapple-arm64` engineering notes.

---

## Architecture

```mermaid
flowchart TD
    CLI["simbox CLI<br/>native · dev · turbo · vm · host · doctor"]
    CLI --> NATIVE["Backend 1: Zero-VM Simulators & Dev<br/>x86sim + Rootless Darling + Swift/xtool"]
    CLI --> VM["Backend 2: Instant-On macOS VMs<br/>reims-vgpu + QEMU/KVM + Ambrosia vmapple"]

    NATIVE --> SIMS["Unmodified ARM64 Apple 27.2<br/>iOS · iPadOS · watchOS · tvOS · visionOS · iPhone Duo"]
    VM --> MACOS["Full macOS Guests<br/>macOS 26 Tahoe KVM (316ms wake) · macOS 27 ARM64"]

    SIMS --> HW["Hardware Portability Layer<br/>NVIDIA (host mem) · AMD RADV (udmabuf) · Intel ANV · CPU lavapipe · ARM64 KVM"]
    MACOS --> HW
```

---

## Quickstart

### 1. Install `simbox`

[Check Apple’s licensing restrictions](https://github.com/anshpay/simbox/blob/main/NOTICE.md#apple-licensing-risks) before using Apple software. The MIT license covers simbox source code only.

Requires **Python 3.12+** on Linux (zero runtime pip dependencies):

```bash
git clone https://github.com/anshpay/simbox.git
cd simbox
pip install -e .
```

### 2. Boot Your First Zero-VM Apple 27.2 Simulator (`x86_64` Linux)

```bash
# 1. Install SHA-256-verified managed x86sim engine into SIMBOX_HOME (pin with --tag if desired)
simbox engine install --backend x86sim

# 2. Check native readiness (Darling userns/setuid, Vulkan GPU, limits) & list presets
simbox native status
simbox native gpus
simbox native presets

# 3. Extract Apple's SimulatorHID & CoreSimulatorBridge from your own Xcode
#    (supports Xcode.xip, Xcode.app, XcodeSystemResources.pkg, or an existing simbox macOS VM)
simbox native setup-xcode --xip /path/to/Xcode.xip
# OR from a local simbox macOS VM:
simbox native setup-xcode --from-vm macos27

# 4. Fetch Apple Simulator Runtimes (no Apple ID required; built-in disk guards)
simbox native runtime fetch 24B8117        # iOS / iPadOS 27.2 (shared by iPhone 18 & iPad Pro M5)
# simbox native runtime fetch 24B91016s    # iPhone Duo (foldable dual-display)
# simbox native runtime fetch 24S118       # watchOS 27.2 (Apple Watch Ultra 4 / Series 12)
# simbox native runtime fetch 24K150       # tvOS 27.2 (Apple TV 4K)

# 5. Create, boot, screenshot, and benchmark (~10–30s warm boot)
simbox native create iphone18max --preset iphone-18-pro-max --gpu auto
simbox native boot iphone18max
simbox native screenshot iphone18max --out /tmp/iphone18max.png
simbox native benchmark iphone18max
```

---

## Mac-Free Apple Dev Loop (`simbox dev` & `simbox turbo`)

**Planning a TestFlight or App Store release?** Check the [submission risks](https://github.com/anshpay/simbox/blob/main/NOTICE.md#apple-licensing-risks) before using `simbox dev ship` or `simbox dev flutter ship`. Use an authorized Mac build environment and supported Xcode for release builds. Rebuilding later does not resolve earlier license violations.

```bash
# Audit & tune Linux host performance (Intel / AMD / NVIDIA / ARM64 + persistent Vulkan shader cache)
simbox host tune --apply

# Complete Mac-free Apple app development on Linux (Swift, xtool, 9-platform SDK, XCTest, RN/Expo, Flutter)
simbox dev status
simbox dev setup all --xip /path/to/Xcode.xip
simbox dev new MyApp
simbox dev build ./MyApp --device iphone18max
simbox dev test ./MyApp --device iphone18max --xctest

# Instant <300ms wake via zero-CPU freeze/thaw, warm KSM pools, AX snapshots & H.264 browser view
simbox turbo freeze iphone18max
simbox turbo thaw iphone18max
simbox turbo pool up 2 --model "iPhone 18 Pro" --preset lean
simbox turbo snapshot iphone18max --compact
simbox turbo serve start --listen 127.0.0.1:8080
simbox turbo profile iphone18max com.example.app --secs 10 --format speedscope --out profile.json
```

### Can I run a Kotlin or Compose Multiplatform iOS app?

[Kotlin/Native requires macOS to link final Apple binaries](https://kotlinlang.org/docs/native-target-support.html#hosts).
The slim SDK and `xtool` don't change that. On x86_64 Linux you can produce an
Apple-target `.klib` without cinterop dependencies, but simbox needs a complete app.

To try a prebuilt app, use your project's Gradle and Xcode build on macOS.
Choose an **arm64 iOS Simulator** destination (`iosSimulatorArm64` in Kotlin)
and copy the entire resulting `.app` directory to Linux, including any embedded
frameworks. A device build targets a different platform even when it uses arm64.

With `iphone18max` running from the quickstart, replace the example path and
bundle ID with your app's path and `CFBundleIdentifier` from its `Info.plist`.

```bash
simbox native install iphone18max ./MyApp.app
simbox native launch iphone18max com.example.MyApp
```

We haven't verified a Kotlin or Compose Multiplatform app end to end.
If you try it, please share your versions and whether the app launches,
renders and responds to input in [#39](https://github.com/anshpay/simbox/issues/39).

### Can I attach a SIM or provision an eSIM?

No. The simulated iPhone has no cellular modem. Connecting a modem to the Linux
host doesn't expose it to iOS apps through simbox. Changing a carrier label or
signal bars in a screenshot would only change the display.

### Instant-On macOS VMs (`simbox vm`)

```bash
simbox doctor
simbox profiles presets
simbox vm create macos26 --profile macos26-x64 --resolution macbook-pro-14
simbox vm start macos26

# Zero-CPU QMP RAM standby (~46 ms) + sub-second wake (~316 ms median to live SSH)
simbox vm standby macos26
simbox vm wake macos26 --wait-ssh --pin
simbox vm standby-bench macos26 --wait-ssh
```

---

## Hardware Portability

`simbox` never hardcodes a single GPU vendor or CPU architecture:

| Host Hardware | Simulator Backend (`simbox native`) | macOS VM Backend (`simbox vm`) | Automatic Host Tuning |
| --- | --- | --- | --- |
| **NVIDIA GPU** (`x86_64`) | Zero-copy `VK_EXT_external_memory_host` (no `/dev/udmabuf` needed) | `reims-vgpu` Vulkan Metal + KVM | Persistent 4 GiB NVIDIA shader cache |
| **AMD GPU (`RADV`)** (`x86_64`) | Zero-copy `VK_EXT_external_memory_dma_buf` via `/dev/udmabuf` | `reims-vgpu` Vulkan Metal + KVM | Mesa 4 GiB shader cache + `kvm_amd.avic` probe |
| **Intel GPU (`ANV`)** (`x86_64`) | Vulkan Metal acceleration (`Iris Xe`, `Arc`, `UHD`) | `reims-vgpu` Vulkan Metal + KVM | Mesa 4 GiB shader cache + APICv / EPT probe |
| **Headless / CI CPU** (`x86_64`) | Bundled `lavapipe` software Vulkan (`--gpu cpu`) | Headless QEMU (`--headless`, QMP `screendump`) | Works without `/dev/dri` or `/dev/fuse` |
| **ARM64 Linux** (`aarch64`) | Cleanly detects `aarch64` and routes to native KVM `macos27-arm64` | **Native ARM64 KVM** `macos27-arm64` + Metal | Detects native `aarch64` KVM automatically |

---

## One-Click Cloud Deploy

**Cloud deployment is in early testing. [Feedback welcome](https://github.com/anshpay/simbox/issues/new?template=deployment.yml)** — tell us what worked, where you got stuck, and which provider you tried. Please leave out tokens and logs.

**Before deploying**, verify [Apple’s hosting and hardware restrictions](https://github.com/anshpay/simbox/blob/main/NOTICE.md#apple-licensing-risks). A private cloud account does not grant permission to upload Xcode or run Apple software on Linux.

Start with the authenticated console on Linux amd64. It checks your host before you choose any downloads. The image includes no Apple software. A working console does not guarantee that a simulator can boot.

### Deploy with an AI agent

Copy this prompt into your coding agent. It can use the [setup guide](deploy/AGENT_SETUP.md) even without a local checkout.

```text
Set up Simbox for me. Follow the one-click deployment guide at
https://raw.githubusercontent.com/anshpay/simbox/main/deploy/AGENT_SETUP.md
Use my existing host if suitable. Ask before spending money or making the
console public. Keep secrets out of chat. Verify sign-in, tell me what
works on this host, and show me how to stop any charges.
```

### Run simulators from a restricted console

If the console reports `dev-only`, keep its isolation settings. [Pair your own Linux worker](deploy/README.md#remote-worker) to boot and control a simulator from the browser. The worker needs a working native Simbox setup and outbound HTTPS. The console host handles sign-in and relays commands and live snapshots.

### Choose a provider

**Check pricing before confirming.** The hosted shortcuts open a provider setup page and can create billable resources.

| Launch | What to expect |
| --- | --- |
| [Deploy on Railway](https://railway.com/new/template/p0lBDz) | Console and persistent storage verified. Local simulators unavailable on the tested host. Open **Simbox → Variables** for `SIMBOX_AUTH_TOKEN`. [Setup and limits](deploy/README.md#railway). |
| [Deploy to Render](https://render.com/deploy?repo=https://github.com/anshpay/simbox) | Paid service and 40 GB disk. Get the generated `SIMBOX_AUTH_TOKEN` from the service environment. |
| [Deploy to DigitalOcean](https://cloud.digitalocean.com/apps/new?repo=https://github.com/anshpay/simbox/tree/main) | Temporary console only. Set `SIMBOX_AUTH_TOKEN` before launch. Local data disappears on redeploy. |
| [Docker, Coolify, Dokploy or Linux VM](deploy/README.md#self-hosted) | Use Compose or Ubuntu cloud-init for a host you control. |
| [Fly.io or RunPod](deploy/README.md#other-providers) | Manual setup. Check storage, instance availability and permissions first. |

```bash
# Probe what your current Linux host/container supports:
simbox serve check

# Start the clean-room web console & BYO onboarding gateway locally:
export SIMBOX_AUTH_TOKEN="$(python3 -c 'import secrets; print(secrets.token_urlsafe(32))')"
printf 'Console token: %s\n' "$SIMBOX_AUTH_TOKEN"
simbox serve start --port 8080
```

See [`deploy/README.md`](deploy/README.md) for platform launch commands, environment variables, and the security model.

---

## Credits & Built On

`simbox` stands on the shoulders of extraordinary low-level open-source systems engineering. Huge shoutout to the upstream projects that make running Apple’s stack on Linux possible:

- **[`x86sim`](https://github.com/x86sim/x86sim)** — the ARM64 binary translator, Metal-over-Vulkan runtime, and zero-VM Apple 27.2 Simulator engine powering `simbox native`, `simbox turbo`, and `simbox dev`.
- **[`reims-vgpu`](https://github.com/steelbrain/reims-vgpu)** (by `@steelbrain`) — the paravirtualized Vulkan Metal GPU, `reims-ctl`, and Ambrosia `vmapple` / QEMU integration powering `simbox vm` for macOS 26 & 27.
- **[`xtool`](https://github.com/xtool-org/xtool)** — cross-platform Swift/Darwin SDK tooling for building, signing, and packaging iOS apps on Linux.
- **[`Darling`](https://www.darlinghq.org/)** & **[`QEMU`](https://www.qemu.org/)** — rootless Darwin userland execution and KVM/TCG virtualization foundations.

`simbox` focuses on the orchestration, reliability, host tuning, QMP zero-CPU standby/wake, multi-GPU portability, and unified developer UX layer tying them together.

---

## License

The source code in this repository is licensed under the [MIT License](https://github.com/anshpay/simbox/blob/main/LICENSE).

## Trademarks and forks

The MIT license applies **only to the source code**. It does not grant any rights to `simbox`'s trademarks, branding, or visual assets, including the **simbox** name, logos, and icons.

If you fork, redistribute, or build on `simbox`'s source code:

- **Use your own branding.** Replace the `simbox` name, logos, icons, and branding in any public fork, redistributed build, website, or package.
- **Be explicitly clear that your project is unofficial.** Do not use the `simbox` name, logo, or branding in your own projects without making it unmistakably clear that your project is unofficial and not affiliated with or endorsed by the `simbox` author.

Using our name, logo, or branding in a way that suggests official status or affiliation is trademark infringement and unlawful. **Any project indicating or implying that it is an official version of `simbox` when it is not will be pursued to the full extent of the law.**

See [TRADEMARK.md](https://github.com/anshpay/simbox/blob/main/TRADEMARK.md) for the full trademark and branding policy.

## Security, Disclaimers & Third-Party Notices

- **Disclaimer (Use at Your Own Risk):** This software is provided **"as is"** without warranty of any kind. The author and contributors are **not responsible or liable for anything you do with it** — including how you use, modify, deploy, or distribute it, any resulting issues or damages, or your compliance with applicable laws and third-party agreements.
- **Attribution (Recommended, Not Required):** Beyond retaining the standard MIT copyright and license notice in copies of the software, truthful plain-text attribution linking back to [`simbox`](https://github.com/anshpay/simbox) if you use or build on it is appreciated and recommended — though it is a friendly recommendation, not a strict requirement.
- **Independent Project & Apple Trademark Notice:** `simbox` is an independent project and is **not affiliated with, endorsed by, or sponsored by Apple Inc.** Apple, macOS, iOS, iPadOS, watchOS, tvOS, visionOS, iPhone, iPad, Apple Watch, Apple TV, Apple Vision Pro, Xcode, Swift, SwiftUI, and Metal are trademarks or registered trademarks of Apple Inc. See [NOTICE.md](https://github.com/anshpay/simbox/blob/main/NOTICE.md).
- **No Proprietary Apple Software Distributed:** This repository contains only original Python CLI/orchestration code. It does **not** bundle, mirror, or distribute macOS, Xcode, Apple SDKs, IPSWs, simulator runtimes, `SimulatorHID`, `CoreSimulatorBridge`, `*.usdz` models, credentials, or DRM-circumvention tools. Users are solely responsible for obtaining any Apple software through official channels and complying with Apple’s Software License Agreements.
- **Provenance & Safety:** External engines (`x86sim`, `reims-ctl`) are invoked strictly out-of-process. Managed installs verify SHA-256 checksums (pin exact releases with `--tag`). See [SECURITY.md](https://github.com/anshpay/simbox/blob/main/SECURITY.md) and [CONTRIBUTING.md](https://github.com/anshpay/simbox/blob/main/CONTRIBUTING.md).
