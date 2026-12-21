<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/deskdive-logo-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/deskdive-logo-light.png">
  <img alt="DeskDive" src="assets/deskdive-logo-light.png" width="300">
</picture>

# DeskDive

**Native Rust open-source desktop control for Linux, macOS, and Windows.**
**Any model. One ~10–14 MB binary. Instant physical takeover and local confirmation.**

<sub>Upgrading from v0.3? Read the <a href="https://github.com/lymvista/DeskDive/discussions">v0.4.0 upgrade and architecture guide in Discussions</a>.</sub>

<p>
  English |
  <a href="README.zh-CN.md">简体中文</a> |
  <a href="docs/i18n/README.ja.md">日本語</a> |
  <a href="docs/i18n/README.ko.md">한국어</a> |
  <a href="docs/i18n/README.es.md">Español</a> |
  <a href="docs/i18n/README.pt-BR.md">Português</a> |
  <a href="docs/i18n/README.ru.md">Русский</a>
</p>

<p>
  <a href="https://github.com/lymvista/DeskDive/releases/tag/v0.4.1"><img alt="Release v0.4.1" src="https://img.shields.io/badge/release-v0.4.1-D94E28?style=flat-square"></a>
  <a href="LICENSE-MIT"><img alt="License: MIT OR Apache-2.0" src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-111214?style=flat-square"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/platform-Linux%20|%20macOS%20|%20Windows-555555?style=flat-square">
  <a href="skills/deskdive/SKILL.md"><img alt="Works with Claude Code, Codex, OpenCode, Cursor" src="https://img.shields.io/badge/works%20with-Claude%20Code%20|%20Codex%20|%20OpenCode%20|%20Cursor-111214?style=flat-square"></a>
</p>

<img alt="DeskDive driving Google Chrome and Excalidraw with click-through HUD exclusion, destructive review gate, and instant stop" src="assets/deskdive-demo.gif" width="880">

<sub>Live X11 capture driving Google Chrome + Excalidraw: click-through HUD excluded from frames, explicit `Confirm action?` gate on canvas reset, `10.74 ms` Stop ack, and `15.89 ms` Cancel ack.</sub>

</div>

DeskDive gives any AI model (or existing coding agent) low-latency screen observation, pointer/keyboard control, and click-through overlays with no Electron shell and no CUDA requirement. Physical mouse or keyboard input pauses execution immediately, and risky actions wait for a local `Confirm` click that external MCP clients cannot approve or bypass.

---

## Install

### Set up with your coding agent

Paste this into Claude Code, Codex, OpenCode, or Cursor (or add the skill directly with `npx skills add lymvista/DeskDive`):

```text
Read https://raw.githubusercontent.com/lymvista/DeskDive/main/skills/deskdive/SKILL.md and set up DeskDive for me. Install the binary, run `deskdive doctor --json`, and register it with `deskdive connect <claude-code|codex|opencode|cursor|antigravity>` without changing existing providers or environment variables.
```

### Install directly

```sh
# Linux or macOS (Linux release archives include Wayland support)
curl -fsSL https://raw.githubusercontent.com/lymvista/DeskDive/main/scripts/install.sh | sh

# From source (Rust 1.89+; add --features wayland on Linux)
cargo install --locked --git https://github.com/lymvista/DeskDive
```

```powershell
# Windows (PowerShell)
irm https://raw.githubusercontent.com/lymvista/DeskDive/main/scripts/install.ps1 | iex
```

Official prebuilt binaries and `SHA256SUMS` are published only on [GitHub Releases](https://github.com/lymvista/DeskDive/releases) and indexed at [lymvista.github.io/DeskDive](https://lymvista.github.io/DeskDive/). Third-party download websites and community packages are unaffiliated and may point to older releases; verify downloads against the release `SHA256SUMS` before running them.

<details>
<summary>Direct v0.4.1 release downloads and first-run platform notes</summary>

| Platform | Archive (`SHA256SUMS` alongside) | Target triple |
| --- | --- | --- |
| Windows x64 | [`deskdive-x86_64-pc-windows-msvc.zip`](https://github.com/lymvista/DeskDive/releases/download/v0.4.1/deskdive-x86_64-pc-windows-msvc.zip) | `x86_64-pc-windows-msvc` |
| macOS Apple Silicon | [`deskdive-aarch64-apple-darwin.tar.gz`](https://github.com/lymvista/DeskDive/releases/download/v0.4.1/deskdive-aarch64-apple-darwin.tar.gz) | `aarch64-apple-darwin` |
| macOS Intel | [`deskdive-x86_64-apple-darwin.tar.gz`](https://github.com/lymvista/DeskDive/releases/download/v0.4.1/deskdive-x86_64-apple-darwin.tar.gz) | `x86_64-apple-darwin` |
| Linux x86_64 | [`deskdive-x86_64-unknown-linux-gnu.tar.gz`](https://github.com/lymvista/DeskDive/releases/download/v0.4.1/deskdive-x86_64-unknown-linux-gnu.tar.gz) | `x86_64-unknown-linux-gnu` |
| Linux ARM64 | [`deskdive-aarch64-unknown-linux-gnu.tar.gz`](https://github.com/lymvista/DeskDive/releases/download/v0.4.1/deskdive-aarch64-unknown-linux-gnu.tar.gz) | `aarch64-unknown-linux-gnu` |

- **Windows**: Binaries are not Authenticode-signed yet. Verify against [`SHA256SUMS`](https://github.com/lymvista/DeskDive/releases/download/v0.4.1/SHA256SUMS) and click **More info -> Run anyway** if SmartScreen prompts.
- **macOS**: Clear quarantine (`xattr -d com.apple.quarantine "$(command -v deskdive)"`) after checking `SHA256SUMS`, then grant Screen Recording and Accessibility. See [docs/macos.md](docs/macos.md).
- **Linux X11 / Wayland**: Release archives include `--features wayland` and target `GLIBC 2.39` (Ubuntu 24.04). KDE Plasma users should run `deskdive register` once. See [docs/wayland.md](docs/wayland.md).

</details>

---

## Usage

| Mode | Start command | Description |
| --- | --- | --- |
| **Standalone** | `deskdive ui`<br>`deskdive run --text-only` | 3-step first-run wizard, 7 UI languages (incl. Russian), 4-view terminal console (`Live`, `Models`, `Activity`, `System`), optional local screen recording, voice or text sessions. |
| **Coding agent MCP** | `deskdive connect claude-code`<br><sub>Also: `codex`, `opencode`, `cursor`, `antigravity`</sub> | Registers `deskdive mcp` without changing existing providers (6 tools: `desktop_observe`, `desktop_act`, `overlay_annotate`, `session_status`, `session_resume`, `session_stop`). |
| **CLI &amp; local ACP** | `deskdive doctor --json`<br>`deskdive uplink list` | 19 commands with `--json` (`provider`, `credential`, `daemon`, `session`, `record`, `memory`, `usage`, `history`) plus local ACP uplinks for `qwen`, `gemini`, `claude-agent-acp`, `codex-acp`, and `qodercli`. |

Full walkthroughs and examples live in [docs/cli-and-tui.md](docs/cli-and-tui.md) and [docs/configuration.md](docs/configuration.md). To inspect your machine without API keys, run `deskdive doctor --json` or `deskdive self-check`.

---

## Architecture

![DeskDive v0.4 four-layer architecture](assets/deskdive-how-it-works.png)

DeskDive is split into four layers: entry points (`ui`, `cli`, `mcp`, `uplink`, native HUD/tray), a single-writer resident daemon with local safety gating, a 5-role inference router (`Speech`, `Brain`, `Decide`, `Motor`, `Verify`, where only `Brain` is required and default motor/verify run with zero CUDA), and four unified desktop backends (`X11`, `Wayland`, `macOS`, `Windows`). See [docs/architecture.md](docs/architecture.md) and the [v0.4.0 architecture note](https://lymvista.github.io/DeskDive/notes/v0-4-architecture/).

---

## Safety and data boundary

- **Physical takeover**: Moving your mouse past deadband or pressing any key pauses automation immediately and releases held inputs.
- **Instant stop**: Double `Escape` or clicking HUD `Stop` halts the session right away.
- **Local `Confirm` gate**: Risky actions pause until you click `Confirm` on the local desktop overlay. MCP callers and synthetic events cannot approve it. When a Wayland pointer backend cannot verify physical input origin, confirmation cards return `Unavailable`.
- **HUD exclusion**: DeskDive omits its own floating overlay from screenshot frames.

| Mode | Data leaving the machine | Destination |
| --- | --- | --- |
| `doctor` / `self-check` / `bench` | None (TCP check only for configured endpoints) | Local machine |
| Local `Ollama` + Whisper + `direct` / `os` | None | `127.0.0.1` / your LAN |
| Turn-based API (`DeepSeek`, OpenAI-compat, Anthropic) | HUD-excluded screenshots + prompt text | Configured endpoint |
| Live voice + screen (`Gemini 4 Live`, `Qwen Omni`) | Microphone audio + periodic frames | Configured realtime API |

---

## DeskDive vs OpenAI Skydive

![DeskDive v0.4 compared with OpenAI Skydive](assets/deskdive-benchmarks.png)

| Dimension | DeskDive | OpenAI Skydive |
| --- | --- | --- |
| **License** | `MIT OR Apache-2.0` | Proprietary |
| **Models** | Any model across 5 swappable roles | OpenAI models only |
| **Platforms** | Linux (X11 &amp; Wayland), macOS, Windows | macOS &amp; Windows ChatGPT app (no Linux) |
| **Distribution &amp; cost** | Single ~10–14 MB binary; $0 local or BYO keys | ChatGPT Pro (`$100–$500/mo`) or Business Premium (`$125/mo`); Plus / Business Standard 1 hr/wk promo until Jan 2, 2027 |
| **Interfaces** | TUI (7 languages), 19-command CLI (`--json`), MCP, local ACP | Consumer desktop UI |

*Comparison details as of December 20, 2026.*

---

## Verified across 4 desktop environments

| Environment | Binary size | Measured highlights | Support scope |
| --- | --- | --- | --- |
| **Linux X11** | `13.8 MiB` | `5.74 ms` 1080p capture, `10.74 ms` Stop ack, `24.83 ms` Dexter pointer | Full capture, input, HUD, and confirmation; GPU workers optional |
| **Linux Wayland** | `13.8 MiB` | KWin `ScreenShot2` `21.24 ms`, Sway live scale `1.0 <-> 1.5` | Built into Linux releases; confirmation stays fail-closed where physical origin is unavailable (`--session x11` uses XWayland) |
| **macOS Apple Silicon** | `10.2 MiB` | `5.57–10.63 ms p50` takeover release across 5 cases (Apple M4) | Clear quarantine and grant Screen Recording + Accessibility |
| **Windows 10/11** | `11.4 MiB` | Layered HUD (`100%`/`150%` DPI), tray recovery, `~872 ms` daemon start from TUI | Simultaneous mixed-DPI multi-monitor scoped for `v0.4.x` |

Complete methodology, Decider benchmarks, and platform notes live in [docs/benchmarks.md](docs/benchmarks.md).

---

## Documentation and community

- **Guides**: [Architecture](docs/architecture.md) · [Configuration (`v1` &amp; `v0.3` migration)](docs/configuration.md) · [CLI, TUI &amp; ACP](docs/cli-and-tui.md) · [Benchmarks &amp; notes](docs/benchmarks.md) · [macOS](docs/macos.md) · [Wayland &amp; X11](docs/wayland.md)
- **Web &amp; AI index**: [Website](https://lymvista.github.io/DeskDive/) · [v0.4.0 Architecture Note (7 languages)](https://lymvista.github.io/DeskDive/notes/v0-4-architecture/) · [`llms.txt`](https://lymvista.github.io/DeskDive/llms.txt) · [`SKILL.md`](skills/deskdive/SKILL.md)
- **Community &amp; governance**: [Discussions](https://github.com/lymvista/DeskDive/discussions) · [CONTRIBUTING.md](CONTRIBUTING.md) · [GOVERNANCE.md](GOVERNANCE.md) · [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) · [SECURITY.md](SECURITY.md) · [Code signing policy](SECURITY.md#code-signing-policy) · [NOTICE](NOTICE) · [`MIT`](LICENSE-MIT) OR [`Apache-2.0`](LICENSE-APACHE)
