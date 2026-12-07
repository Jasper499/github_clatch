<p align="center"><img src="assets/branding/wsm-icon.png" width="128" alt="WSM icon"></p>
<h1 align="center">WSM</h1>
<p align="center"><strong>Windows Subsystem for macOS</strong><br>Like WSL — but for macOS apps.</p>
<p align="center"><img src="assets/branding/release-badge.svg" alt="Release 0.2.6"> <img src="assets/branding/platform-badge.svg" alt="Windows x64 and Windows on ARM64"> <img src="assets/branding/runtime-badge.svg" alt="macOS Tahoe"></p>

WSM brings macOS applications to your Windows desktop. Inspired by the convenience of WSL, it manages a virtualized macOS runtime in the background and presents supported apps in their own windows alongside your Windows applications.

After setup, add an app through the WSM library or open a supported Mac installer from File Explorer. WSM integrates app windows with the Windows taskbar, offers Start menu and desktop shortcuts, and provides shared clipboard and Windows drive access. The runtime can pause when idle and resume when needed.

> **Still in development — for users and media:** WSM is not yet fully stable or a finished product. Version 0.2.6 improves responsiveness with approximately 60 fps app streaming and roughly 30 ms input-to-picture response in development measurements. It adds AMD and Windows-on-ARM support paths and regular iOS Simulator support. Hardware and application compatibility still vary; physical AMD/ARM64 validation remains limited, and software emulation on ARM64 is substantially slower.

Please search existing [issues](https://github.com/mxhm11cr/WSM/issues) before opening a new one. Add useful details and diagnostics to an existing report when it matches your problem, rather than posting duplicates or repeated requests for updates. This project is still at the beginning: we need time to investigate, test and improve it. Thank you for giving us room to work and helping with clear, respectful reports.

[Download 0.2.6](https://github.com/mxhm11cr/WSM/releases/download/v0.2.6/WSM-Setup-0.2.6.exe) · [Getting started](#getting-started) · [Discord](https://discord.gg/xYSAg4SfAJ) · [Features](#features) · [Screenshots](#screenshots) · [Performance](#performance) · [How it works](#how-it-works) · [FAQ](#faq)

## See it running

### iOS Simulator on Windows

https://github.com/user-attachments/assets/9007e6b3-848b-4b0f-9528-843d5ef581c4

[Watch the full iOS Simulator video](docs/media/ios.mp4)

iOS Simulator is now a supported feature, rather than experimental. For the best experience, use a PC with **at least 16 GB RAM**, and allocate **at least 8 GB RAM and preferably 6 or more vCPUs** to the macOS runtime in WSM Settings.

### Xcode on Windows

https://github.com/user-attachments/assets/7b23a0ef-dd69-4a2f-863e-96a033fb521e

[Watch the full Xcode video](docs/media/xcode.mp4)

### GarageBand on Windows

https://github.com/user-attachments/assets/bd40b507-60a3-48b9-a1b2-0593067ff6a4

[Watch the full GarageBand video](docs/media/garage.mp4)

### Logic Pro — community screenshot

![Logic Pro running in WSM — screenshot contributed by a user](docs/media/logicpro.webp)

Logic Pro screenshot contributed by a WSM user. Individual app results and workflows may vary.

### Safari on Windows

https://github.com/user-attachments/assets/e5e10dcc-f928-4ec8-910c-68377bc18349

[Watch the full Safari video](assets/videos/safari.mp4)

### WSM App Library

https://github.com/user-attachments/assets/dc418428-faef-4d71-acfd-998a7267f0c0

[Watch the full library video](assets/videos/library.mp4)

## Features

- **Individual app windows** — macOS applications appear alongside Windows applications, with their own taskbar icons.
- **Native-style sizing and menus** — resize app windows from their edges; app scaling follows Windows display scaling, and the app's real File, Edit and View menus appear on hover.
- **Fullscreen apps** — use the green window button, F11 or Alt+Enter; press Esc to return to the previous window size.
- **App library and installation** — manage apps from WSM or open supported `.dmg`, `.pkg`, and `.app` files.
- **System Apps folder** — 38 built-in macOS apps, including Finder, System Settings, Terminal, Activity Monitor, Console, Disk Utility, Calculator, Notes and Preview.
- **Xcode workflows** — automated first-launch component setup and license handling, including after Xcode updates.
- **iOS Simulator** — run simulator devices alongside Windows applications, with a lighter device profile and regular support in 0.2.6.
- **Responsive streaming and input** — approximately 60 fps app windows, lower key/click latency and preserved macOS animations in new installations.
- **GPU acceleration on supported hosts** — a virtual GPU exposes Metal support; graphics-driver and hardware compatibility still apply.
- **One installer for x64 and ARM64 PCs** — hardware virtualization on supported Intel/AMD systems, and a slower software-emulated runtime on Windows on ARM64.
- **Desktop integration** — shortcuts, clipboard sharing, AltGr input, file drag and drop, and Windows folders in Finder.
- **Runtime settings and updates** — choose CPU and memory allocations, reclaim memory when idle, change the runtime password and check for WSM updates.

## Getting started

### Requirements

- Windows 10 (21H2 or newer) or Windows 11 on Intel/AMD x64; Windows 11 on ARM64 with x64 emulation uses the same installer.
- For x64 hardware acceleration: virtualization enabled in firmware and Windows Hypervisor Platform available and running.
- 6 GB RAM minimum; more memory is recommended for multitasking.
- A Vulkan-capable GPU; an SSD and sufficient free disk space for macOS are recommended.
- An internet connection for initial setup.

### Xcode and iOS Simulator resources

| Workload | Minimum RAM in the Windows PC | RAM allocated to macOS | CPU allocation |
| --- | --- | --- | --- |
| Xcode without iOS Simulator | 8 GB | About 4 GB | Allocate according to the workload and available cores |
| iOS Simulator | 16 GB | At least 8 GB | 6 or more vCPUs recommended for the best experience |

These allocations are configured in WSM Settings. Leave enough memory and CPU resources for Windows and other applications. Large projects and multiple simulator devices can need more resources.

### Windows on ARM64

`WSM-Setup-0.2.6.exe` also installs on Windows on ARM64, including Snapdragon PCs. WSM runs through Windows' x64 emulation, while the x86-64 macOS guest uses QEMU's TCG software CPU emulation. Setup, first boot and CPU-heavy apps can take several times longer than on an x64 PC using WHPX. Graphics-driver availability remains relevant, and the x86-64 guest retains its app-architecture limitations.

The AMD/ARM support changes were developer-tested on an Intel PC; real AMD and ARM64 hardware coverage is still being expanded. Include a WSM diagnostic report when reporting a platform-specific failure.

### Installation

1. Download [WSM-Setup-0.2.6.exe](https://github.com/mxhm11cr/WSM/releases/download/v0.2.6/WSM-Setup-0.2.6.exe).
2. Run the installer and choose where to install WSM.
3. Open WSM and follow the setup wizard to prepare the macOS runtime.
4. Add a supported app or choose a built-in app from the library, then launch it from WSM or its shortcut.

The WSM package does not include a macOS disk image; setup downloads macOS from Apple. The first launch after a full shutdown takes longer than launching an app when the runtime is already running.

Allow approximately **40–60 minutes for the complete initial setup on an SSD on a hardware-accelerated x64 PC**, including the macOS download and installation. This is an estimate: internet speed, storage, hardware and background load affect the total, and slower drives or ARM64 software emulation can take substantially longer. Setup identifies the drive type and warns before using a slow drive. An initial clean runtime uses around 20 GB after setup in development testing; downloads and installation need additional temporary space, and installed apps increase usage.

To update an existing installation, save your Mac documents, quit WSM from the system tray and run the new installer over the same WSM installation. Keep the existing runtime disk; an ordinary WSM update does not require downloading or installing macOS again.

## Screenshots

**Xcode on the Windows desktop**

![Xcode on the full Windows desktop](docs/media/s4.png)

**GarageBand on the Windows desktop**

![GarageBand on the full Windows desktop](docs/media/s3.png)

**Mac App Store on the Windows desktop**

![Mac App Store on the full Windows desktop](assets/screenshots/s2.png)

**Safari on the Windows desktop**

![Safari on the full Windows desktop](assets/screenshots/s1.png)

## Performance

The following 0.2.6 development measurements describe the tested rendering/input path, not guaranteed timings for every host or application:

| Measurement | Previous tested path | 0.2.6 |
| --- | --- | --- |
| App window streaming | About 30 fps | About 60 fps |
| Key press to visible pixels | About 200 ms | 31 ms median |
| Click to visible pixels | — | About 29 ms |
| Full-screen content change | About 218 ms | About 57 ms |

Frames are read when macOS presents them, avoiding the earlier wait across display refreshes. Keyboard polling is now 1 ms rather than 8 ms. New installs retain macOS animations; existing installations keep their current Reduce Motion preference. The lighter iOS Simulator device profile reached about 57% runtime idle CPU with a device open in development testing; idle CPU use outside that workload was unchanged.

Initial setup on an SSD-equipped, hardware-accelerated x64 PC is estimated at **40–60 minutes in total**. For context, the following earlier **0.2.5 setup comparison on the same slower test PC** is retained; it is separate from the 0.2.6 input measurements:

| Measurement | Before | 0.2.5 |
| --- | --- | --- |
| Complete setup on the slower test PC | 139 min | 82 min |
| Installer preparation/copy phase | About 16 min | Under 4 min |
| Disk preparation | 94 s | 30 s |
| Disk selection | 65 s | 20 s |
| Offline setup | 4.5 min | About 3 min |

The installer normally runs directly from its installer disk, avoiding a roughly 17 GB copy and reducing peak setup disk usage by about the same amount. A copy-based fallback remains available if the direct path cannot be used.

Results depend on hardware, storage, app, and configuration. See [performance notes](docs/PERFORMANCE.md) for more context.

These are example measurements, not guaranteed timings or end-to-end latency for every app. Cold starts and first app launches can be much slower on a hard disk, and occasional input or display delays remain under investigation.

## How it works

WSM uses a virtualized macOS environment with hardware acceleration. Its host service manages the runtime, tracks macOS windows and forwards their contents and input to individual Windows windows. The manager provides setup and the app library; guest-side services handle application integration and shared resources.

```text
Windows desktop & WSM Manager
        ↓
Host service & window compositor
        ↓
Virtualized macOS runtime & guest services
        ↓
macOS applications
```

## Project structure

- `src/wsm-core` — host checks and runtime management.
- `src/wsm-runtime` — background service, app management, setup and streaming.
- `src/wsm-compositor` — Windows window composition.
- `src/wsm-manager` — setup wizard and app library interface.
- `src/wsm-guest` and `src/wsm-guest-agent` — guest-side scripts and integration.
- `src/wsm-services` and `src/wsm-proto` — services and shared protocol definitions.
- `tests` — core tests; `packaging` — release packaging.

## FAQ

### Is WSM a virtual machine?

WSM uses a virtualized macOS runtime behind the scenes. Its goal is to integrate individual applications into your Windows workflow, rather than require you to work inside a separate desktop.

### Will every Mac app work?

Compatibility varies with the app, its architecture, and its requirements. Some applications or integrations may not work yet.

### Can I access Windows files?

WSM exposes Windows drives inside macOS through `~/Windows`. An application may ask for permission to access a shared volume.

### Why is the first launch slower?

The macOS runtime needs to start after a full shutdown. Opening an app while it is already running or resuming from idle is generally faster. An SSD is recommended.

## Roadmap

- Continue improving input latency, scrolling, app loading and setup reliability.
- Broaden Xcode workflows and application compatibility across different hardware.
- Investigate additional macOS integrations such as iMessage and AirDrop; a bundled application alone does not guarantee that its online services work.
- Improve application compatibility and desktop integration.
- Explore a lighter runtime mode.

## Building from source

The native components use C++20, CMake, MSVC and WebView2. Extract the Microsoft.Web.WebView2 SDK into `third_party/webview2`, or configure `-DWSM_WEBVIEW2_DIR=<SDK directory>`. The Windows CI workflow documents a pinned SDK version and builds the native targets with selected headless tests. Release packaging additionally needs the prepared runtime binaries and firmware; CI does not prove that real macOS installation or app/device workflows work.

## Contributing, support and security

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a PR. Behavioral changes require real WSM testing before merging; untested work should remain a draft until a maintainer or trusted tester verifies it. Use the [issue forms](https://github.com/mxhm11cr/WSM/issues/new/choose) and [diagnostic instructions](SUPPORT.md) for setup and runtime problems. Please follow the [community conduct guidelines](CODE_OF_CONDUCT.md).

Join the [WSM Discord community](https://discord.gg/xYSAg4SfAJ) for discussion, community help and testing feedback. Reproducible bug reports should still use GitHub's issue forms so logs and progress stay together.

Report vulnerabilities privately following [SECURITY.md](SECURITY.md), rather than posting exploit details in public issues.

## License and attribution

Original WSM code and documentation are licensed under [Apache-2.0](LICENSE), unless otherwise stated. Preserve applicable copyright, license and attribution notices, including [NOTICE](NOTICE), and identify modifications as required by the license. Third-party components retain their own licenses; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Media, third-party application interfaces and trademarks are not relicensed as WSM source code.

## Acknowledgments

WSM builds on work from QEMU, reims-vgpu, OpenCore, EDK2 and other upstream projects. macOS and related marks belong to Apple Inc.; Windows belongs to Microsoft Corporation. WSM is an independent project and is not affiliated with either company.
