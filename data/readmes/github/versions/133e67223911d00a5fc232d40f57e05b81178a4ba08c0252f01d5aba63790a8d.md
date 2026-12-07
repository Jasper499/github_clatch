# vphone-windows

**English** | [简体中文](README.zh-CN.md)

**[Site](https://atomsprout.com/vphone-windows/)** · **[Documentation](https://atomsprout.com/vphone-windows/docs/guide/overview)** · **[How it works](https://atomsprout.com/vphone-windows/blog/2026/12/06/how-it-works)** · **[FAQ](https://atomsprout.com/vphone-windows/docs/guide/faq)** · **[Demo video](https://www.youtube.com/shorts/Ipp85Rp3m1o)**

Run a full iOS 27 virtual iPhone as a normal windowed app on x86-64 Windows, with the screen
rendered by the host GPU.

<p>
  <img src="docs/images/window-home.png" width="260" alt="The vphone-windows window showing the iOS 27 home screen">
  <img src="docs/images/window-settings.png" width="260" alt="Settings in the vphone-windows window">
  <img src="docs/images/window-safari.png" width="260" alt="Safari showing Wikipedia in the vphone-windows window">
</p>

> **Status: 0.3.2, early proof of feasibility.** It boots and is usable on one machine. There is
> an installer for the emulator, but you still make the phone image yourself. It is not fast and
> has had only a few hours of testing. See [What works](#what-works) and
> [Known limits](#known-limits) before expecting anything.

## What it is

vphone-windows is a native Windows port of the [vphone-linux](https://github.com/YahiaAngelo/vphone-linux)
stack. Nothing runs inside WSL or a Linux VM at run time.

| Layer | What does it | Windows work in this repo |
|---|---|---|
| CPU | QEMU's TCG JIT translates arm64 to x86-64 (the `qemu-vphone` fork) | Native MSYS2/Clang build; guest RAM as a shareable section; automatic P-core placement on hybrid CPUs |
| GPU | `apple-gfx` device → reims-vgpu → metal2vulkan → the Windows Vulkan driver | Windows host support for both libraries (memory views, Win32 surface, threads, clocks) |
| Window and input | SDL3 window opened by the graphics library; USB touch and keyboard | Launcher, QMP helper scripts |
| VM image | vphone-linux's `create-vm.sh` (firmware restore and patching) | Still made in WSL2, then copied to Windows |

This project is not affiliated with vphone-cli or vphone-linux. The name is similar because the
goal is the same.

## What works

Tested on one machine: Windows 11, Intel hybrid CPU (16 P-threads used), 32 GB RAM, RTX 4080 SUPER,
iOS 27.0.1 (iPhone17,3 image, 2x display scale).

- Boots to the lock screen in about a minute; the launcher then sets the clock and unlocks.
- Home screen, Settings, Safari (real web pages), Weather with live data, home-screen widgets,
  video playback in Safari.
- Sound: iOS plays through a virtio sound device. It is quiet; the volume is not tuned yet.
- Touch (tap, swipe, long press) with the mouse on the window, and keyboard input.
- Battery level in the status bar, from an emulated battery that can be changed while running.
- One window with an icon: a menu bar on top, the iPhone picture, and a status bar at the bottom.
  - **Phone** menu: Home (Ctrl+H), Lock / Wake (Ctrl+L), Volume up (Ctrl+Up), Volume down
    (Ctrl+Down), Mute (Ctrl+M), Screenshot (Ctrl+S), Open screenshot folder, Shut down.
    **Phone > Auto-lock** offers Never / 2 / 5 minutes, from the phone's next start.
  - **View** menu: Actual size, 75%, 50%, Fit to screen. The window can also be resized by
    dragging; the picture scales with it. It opens at a size that leaves part of the screen free.
  - **Help** menu: Website, Discord, Telegram, Report a problem, Check for updates, About.
  - The status bar shows what iOS is doing ("iOS is starting", "Ready"), the result of an action
    (the volume level, where a screenshot was saved), install progress and plain failure
    reasons, and the current zoom.
- New-version check: when the window opens it asks GitHub's public release list once whether a
  newer version exists and, if so, shows "Version X is available" as a link in the status bar.
  Help > Check for updates does the same on demand. Nothing is sent except that request.
- Clean shutdown: closing the window asks, then shuts iOS down; so do Phone > Shut down and
  `app\vphone.cmd -Stop` (about 20 seconds).
- **Speed: slow compared with a real phone.** With `tools/bench.py`, measured from the launch
  call six minutes after boot, with trimmed services and QEMU pinned to performance cores,
  an app appears in about 3.5–5 seconds; scrolling in an open app runs at about 70 frames per
  second. The earlier figures used a different method: from a tap, early after boot, with
  default services and no pinning. Idle on the home screen uses 0.4–0.6 host cores with trimmed
  services (0.58–0.69 before). The launch range is approximate: Settings reached
  5.53 seconds. The phone is slower in the first minutes after boot.

<p>
  <img src="docs/images/home-weather.jpg" width="200" alt="Home screen with battery and Weather widget">
  <img src="docs/images/weather.jpg" width="200" alt="Weather">
  <img src="docs/images/video.jpg" width="200" alt="Video in Safari">
</p>

Current measurements are in [docs/benchmarks.md](docs/benchmarks.md); the earlier log is in
[docs/experiment-log.md](docs/experiment-log.md).

## Games and apps

See [app and game compatibility](docs/compatibility.md) for the ten apps tried on the test
machine. All installed. The Metal apps work as far as tested, including RetroArch through
MoltenVK; OpenGL ES apps do not. The two SDL2 black screens likely have the same cause, but
that is unconfirmed. From 0.3.0 the window automatically sets the launch watchdog scale to 10,
from the phone's next start; osu! and RetroArch then start. No game was played through:
RetroArch menu taps did not register, and actual gameplay speed is still unknown.

## Known limits

- **Sound is quiet.** The volume is not tuned yet. `sound=off` on the machine turns the sound
  device off; `audiodev=<id>` picks a QEMU audio backend.
- **Camera opens but shows no picture.** Nothing feeds it frames yet.
- **Slow for a few minutes after boot.** iOS background services keep several cores busy; frame
  rates are roughly a third lower until they finish.
- **Location Services are off in a fresh image.** Weather needs them on and a location set (see
  `app/vphoned.py location`), then its permission prompts answered once.
- **The installer has no phone image.** It contains the emulator, not iOS. Making the image still
  needs WSL2 and a few hours.
- **The installer was tested on one machine only.**
- **The window is drawn by a helper process.** If that helper is closed forcibly, the picture
  goes away while iOS keeps running. `vphone.cmd -Stop` still shuts it down cleanly.
- **No long-run stability testing.**
- The Windows code in the graphics libraries is new and only partly reviewed.

## Controlling the phone from scripts

iOS in this image runs a control daemon (vphoned, from vphone-cli). QEMU exposes it on a local
TCP port, and two small clients talk to it:

- `app\vphone-ctl.ps1` (no dependencies): `-Button home`, `-Unlock`, `-Clock`, `-Screenshot f.jpg`,
  `-Stop`, `-Rpc <method> -Params '<json>'`. `-Attend` and `-Bar` open the phone's window (menu
  bar, picture, status bar); the launcher uses them.
- `app/vphoned.py` (Python): the same plus `location <lat> <lon>`, `top` (busiest processes inside
  iOS) and `methods` (everything the daemon offers).

The battery is set through QEMU's control socket, for example
`qom-set /machine/battery charge 80` and `qom-set /machine/battery connected false`.

## Getting it running

### Install and first start

There are two parts: the app, which is a normal installer, and a **phone folder** with iOS in
it, which you make once on your PC. The app does not ask for a firmware file and you never pick
one by hand: the script that makes the phone folder downloads the right firmware from Apple.
There is no ready-made phone folder to download, because it would contain Apple's iOS, which
this project may not redistribute; see
[Why there is no ready-made phone](https://atomsprout.com/vphone-windows/docs/guide/why-no-phone-image).

**What you need:** Windows 10/11 x64; a Vulkan graphics card with
`VK_EXT_external_memory_host` (tested on NVIDIA only); 16 GB RAM or more; WSL2.
For the phone-folder button, allow at least 100 GiB free in WSL and 70 GiB at the
Windows destination. Windows 10 is unverified.

**1. Install the app.** Download `vphone-windows-<version>-setup.exe` from the
[releases page](https://github.com/atomsprout/vphone-windows/releases/latest) and run it. It is
not code-signed, so SmartScreen warns: choose "More info", then "Run anyway". It installs for
the current user, without administrator rights, to `%LOCALAPPDATA%\Programs\vphone-windows`,
and adds Start-menu shortcuts ("vphone-windows", "Choose VM folder", README, Uninstall).

**2. Make the phone folder (once, a few hours, mostly waiting).** This is done in WSL2 with
[vphone-linux](https://github.com/atomsprout/vphone-linux/tree/vphone-windows), which restores Apple's firmware
onto a disk image and patches it to boot in the emulator.

Open the app and click **Make a phone folder...** next to **Choose phone folder...**.
After setting up WSL2 with Ubuntu 25.04 or later as the default distro, choose an empty Windows
destination and click **Start**. The default is `%LOCALAPPDATA%\vphone-windows\phone`.
Allow at least 100 GiB free in WSL and 70 GiB at the Windows destination, a few hours, and about
13.5 GB of firmware downloads plus tools and sources. The dialog shows a live log; **Cancel**
stops the build. Start again with the same destination to resume completed steps. When it
finishes, the app selects and remembers the folder for you, so skip the manual copy below.
For the length of the run, the app grants the Linux user password-free sudo and removes it
afterwards. Only steps 1–4 were exercised on the test machine; the multi-hour build and the
copy were not run through the button.

Alternatively, use these manual steps:

In an administrator PowerShell, install Ubuntu 25.04 or later (24.04 is too old), then restart:

```powershell
wsl --install -d Ubuntu
```

In the Ubuntu terminal:

```bash
git clone -b vphone-windows https://github.com/atomsprout/vphone-linux.git && cd vphone-linux
./setup/setup.sh
./setup/create-vm.sh --device iPhone17,3 --ios 27.0.1 --scale 2 --name ios27
```

`setup.sh` installs packages and builds the tools (it asks for your Linux password; do not run
it with `sudo`). `create-vm.sh` downloads the firmware, builds the phone and boots it once
inside WSL2. iPhone17,3 with iOS 27.0.1 is the combination this project is tested with; use it
unless you have a reason not to. If either script fails, its own
[README](https://github.com/atomsprout/vphone-linux/tree/vphone-windows#readme) is the place to look.

On 2026-12-06, the fixed `setup.sh` completed end to end in 21 minutes from a fresh
clone of atomsprout/vphone-linux branch `vphone-windows` in WSL2 (kernel 6.18.58.1,
Ubuntu 26.04), with system packages and the Swift toolchain already installed.
`apfs.ko` was built against Microsoft's kernel source and loaded into the running
kernel; `OpenAVB.bin` and `OpenSEP.bin` were present. A first run on clean Ubuntu
(package installation and timing) remains unverified. The test phone was made with
the original vphone-linux; the fork does not change `create-vm.sh`, but that script
has not been rerun from the fork. See the [phone-folder guide](docs/guide/phone-folder.md).

The firmware comes straight from Apple's servers. `create-vm.sh` fetches these two files itself
(about 13.5 GB together) and keeps them in `~/.cache/vphone`; the addresses are here so you can
see exactly what is downloaded:

- iPhone firmware, iPhone17,3, iOS 27.0.1 (24A446), 12.3 GB:
  <https://updates.cdn-apple.com/2026FallFCS/38dca0ee-bb5d-4132-ad13-62d57bcd6d32/iPhone17,3_27.0.1_24A446_Restore.ipsw>
- cloudOS 26.4, 1.2 GB (the graphics driver is taken from it):
  <https://updates.cdn-apple.com/private-cloud-compute/c0ecdb4b310cf5239ab2b248dd3098eec297dc5aa3bbe6ada27273262b0b8b64>

There is no ready-made phone folder to download: it would contain Apple's iOS, which this
project may not redistribute.

**3. Copy the phone folder to Windows.** Stop the phone that `create-vm.sh` left running in
WSL2 (see the vphone-linux README), then copy the folder to a Windows drive, for example:

```bash
mkdir -p /mnt/c/vphone
cp -r --sparse=always ~/vphone-setup-work/devices/ios27 /mnt/c/vphone/
```

The folder holds `Disk.img` (the phone's storage, up to 64 GB), `nvram.bin`, `ecid`,
`config.plist`, `SEPStorage` and the boot ROMs. Keep them together.

**4. Start.** Open "vphone-windows" from the Start menu. The first time, a dialog asks for the
phone folder: choose the one you copied (`C:\vphone\ios27` in the example), the folder that has
`Disk.img` directly inside. The choice is remembered. The window shows the iOS home screen
after about a minute; the first few minutes are slow while iOS settles.

**Every day.** Start it from the Start menu. Click and drag with the mouse as a finger, type
with the keyboard. The **Phone** menu has Home, Lock / Wake, volume, Screenshot and Shut down;
**Phone > Auto-lock** offers Never / 2 / 5 minutes, from the phone's next start;
the Auto-lock menu has not been clicked by hand.
**View** sets the window size. Closing the window asks, then shuts iOS down cleanly. To use a
different phone folder, run "Choose VM folder" from the Start menu. From a terminal:
`vphone.cmd -VM <folder>` and `vphone.cmd -Stop` in the install folder.

**Install an app.** Choose **Phone > Install app...**, or drag an `.ipa` onto the
window. From a terminal in the install folder, run
`python vphoned.py install APP.ipa`. Only app files that are not encrypted work.
**Phone > Apps...** lists installed apps and lets you remove them. Install progress and plain
failure reasons appear in the status bar. Dropping a file on the phone picture and the Apps
dialog are still untested by hand.

**If it does not start**

| What you see | What to do |
|---|---|
| "VM folder ... has no Disk.img" (or `nvram.bin`, `ecid`, `config.plist`) | The wrong folder was chosen, or the copy was incomplete. Run "Choose VM folder" and pick the folder that contains those files. |
| "already running" | An earlier phone is still running. Use Phone > Shut down, or `vphone.cmd -Stop`. |
| The window stays black for more than a few minutes | Look at `qemu.err.log` and `serial.log` in the phone folder. A graphics card or driver without `VK_EXT_external_memory_host` is the usual cause. |
| `setup.sh` fails building `linux-apfs-rw` with "No targets specified and no makefile found" | Newer WSL can mount `/lib/modules/<release>/build` with only `include/` and no Makefile. Upstream checked only whether the directory exists; nothing was missing or deleted on the machine. Make a phone folder with [this project's fork](https://github.com/atomsprout/vphone-linux/tree/vphone-windows): it builds against Microsoft's kernel source when that Makefile is absent. Existing upstream checkouts are accepted as is; they are not updated automatically. |
| `create-vm.sh` stops at `prepare` with a GPU driver error ("cannot be extracted with a temporary VM yet" or "is incomplete or invalid") | The vphone-linux checkout is too old, or the extracted driver folder is missing a file. Use this project's fork and update it; see [Troubleshooting](https://atomsprout.com/vphone-windows/docs/guide/troubleshooting). |
| Anything else | Ask on [Discord](https://discord.gg/eGzEaP6TzR) or open an [issue](https://github.com/atomsprout/vphone-windows/issues), with those two log files. |

Once running, the app contacts GitHub once per start to check for a newer version (see
[What works](#what-works)). The source of the emulator and of the two graphics libraries is
attached to each release as `<component>-<version>-source.tar.gz`.

### Build from source

The Windows sources are pinned submodules under `external/`; no patches are needed.
Allow about **7 GB for source plus build** (excluding tools, packaging output and the phone
image), and **some tens of minutes the first time; later builds only redo what changed**.
The release build and installer were verified on Windows 11 on 2026-12-06.
See [docs/build.md](docs/build.md) for the full guide, options and troubleshooting.

**1. Install tools.** Install MSYS2 and Rust through Windows rustup, and install NSIS
if you want an installer. Open **MSYS2 CLANG64** from the Start menu, not Git Bash
or PowerShell. Run `pacman -Syu`, reopening CLANG64 and repeating if requested,
then install the [packages in step 1](docs/build.md#step-1-install-tools). In CLANG64:

```bash
export PATH="$(cygpath -u "$USERPROFILE")/.cargo/bin:$PATH"
rustup toolchain install nightly-2026-11-03 --profile minimal
rustup target add --toolchain nightly-2026-11-03 x86_64-pc-windows-gnullvm
```

The prerequisite list has only been used on a machine that already had everything
installed. If a step fails because a package is missing, open an
[issue](https://github.com/atomsprout/vphone-windows/issues) with the missing package name.

**2. Get the source.** In CLANG64, from the directory where you want the checkout:

```bash
git clone https://github.com/atomsprout/vphone-windows.git
cd vphone-windows
git submodule update --init --depth 1
```

**3. Build.** At the repository root in CLANG64:

```bash
bash build/build.sh
```

The result is `_work\out\qemu-release\qemu-system-aarch64.exe`.
Use `--debug` for assertions, or `--out /d/builds/vphone` for another output directory.
The output path must have no spaces and must be outside `external/`.

**4. Run without installing.** Open **Windows PowerShell**, change to the same repository
root, and replace the example phone folder with yours:

```powershell
.\app\vphone.cmd -VM "C:\vphone\ios27"
```

This uses the freshly built release executable. Building does not make a phone image;
make it once in WSL2 using the [phone-folder guide](#install-and-first-start).

**5. Make the installer.** With NSIS installed, in **Windows PowerShell** at the repository
root (set `MSYS2_ROOT` to your MSYS2 installation if it is not `D:\msys64`):

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File installer\build.ps1
```

The portable folder, installer and three source archives go under `dist/`; the version
comes from `app/VERSION`. For custom or debug executables, pass `-Qemu` to the launcher
and installer as described in the [full guide](docs/build.md).

## Repository layout

| Path | Contents |
|---|---|
| `app/` | Windows launcher (`vphone.cmd`, `vphone.ps1`), control tools (`vphone-ctl.ps1`, `vphoned.py`), packaging script (`package.ps1`) |
| `installer/` | NSIS installer script and build script |
| `build/` | Unified build script and build instructions |
| `external/` | Pinned atomsprout forks: vphone-linux, QEMU, reims-vgpu and metal2vulkan |
| `experiments/E-graphics-port` | Graphics port notes |
| `experiments/F-native-build` | Native QEMU build and audio notes |
| `experiments/G-vk-hostptr-probe` | Probe: importing shared-section memory into Vulkan |
| `tools/` | Benchmark (`bench.py`) and per-thread CPU use (`thread-cpu.ps1`) |
| `docs/experiment-log.md` | The experiment log: methods, measurements and conclusions |
| `docs/research-*.md` | Research notes and the early plan |
| `docs/` | Guides, reference, roadmap, licensing notes and images; index in [docs/README.md](docs/README.md) |
| `AGENTS.md` | Working rules for coding agents and contributors |
| `website/` | English Docusaurus site, home-page video, blog and site images; build guide in [docs/site.md](docs/site.md) |

## Roadmap

The plan, with what is realistic and the open tasks for each version, is in
[docs/ROADMAP.md](docs/ROADMAP.md). The goals are speed, installing apps (done in 0.2), and games.

- **0.3.2, done:** fixes for making the phone on recent WSL; a first start that fails in WSL
  finishes on Windows; documentation site.
- **0.3.1, done:** pinned forks, a unified Windows build, and matching packaging and launcher paths.
- **0.3.0, done:** compatibility results, phone-folder button, install status, Auto-lock and
  automatic launch watchdog scale. Only button steps 1–4 were exercised; the multi-hour build
  and copy were not run through it.
- **0.3.3, setup that is verified.** Run the phone-folder button from nothing, also on a clean
  WSL install; settle the first start that fails inside WSL; offer the fork fixes upstream.
- **0.4, setup that is short.** Prebuilt WSL tools so nobody compiles; a ready WSL environment;
  moving a phone folder to another PC; installer signing; research into making the phone
  without WSL. Apple's firmware is still downloaded and restored on your own machine.
- **0.5, speed: the single thread.** Profile and optimize the launch path, keep the VM resident
  and compiled shaders between runs. Aim: repeat launches in 2.5 seconds (today 3.3); not
  promised. Measure an osu! song and a RetroArch core in actual play; menus were not the limit.
- **0.6, games: make the reachable ones playable.** Metal games are reachable; OpenGL ES games
  are not until OpenGL ES is solved. First investigate system OpenGL ES on the paravirtual GPU
  or document a hard limit: injecting ANGLE's Metal backend or building it into apps is not
  possible for third-party binaries. Then fix RetroArch touch, followed by multi-touch, key
  mapping, controller, landscape, motion input and sound.

Not planned: Apple ID sign-in, the App Store and iMessage. A virtual phone does not pass
Apple's device check and no workable route is known.

Installing is for app files that are not encrypted. App Store downloads are protected by
FairPlay and this project does not remove that.

## Legal

- No Apple files are distributed. Firmware is downloaded from Apple by the user.
- No App Store and no Apple ID sign-in.
- The code written for this repository is MIT-licensed ([LICENSE](LICENSE)). Changes in the
  forks under `external/` keep those projects' licences; see
  [docs/LICENSING.md](docs/LICENSING.md).

## Credits

This builds directly on [vphone-linux](https://github.com/YahiaAngelo/vphone-linux) and its QEMU
fork, [vphone-cli](https://github.com/Lakr233/vphone-cli),
[reims-vgpu](https://github.com/steelbrain/reims-vgpu) and
[metal2vulkan](https://github.com/steelbrain/metal2vulkan), and on QEMU.

Thanks to weishu ([@weishu1024](https://x.com/weishu1024)) for the many discussions we had early on, and for the insights and ideas that came from our discussions.
