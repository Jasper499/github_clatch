# Alma

Alma is an AI agent harness and the GUI client for [herdr](https://herdr.dev)
on macOS, Windows, Linux, iPhone and Android. It shows every Claude Code, Codex
and pi agent as a chat, tells you which one needs you, and lets you answer from
your desk or your phone. It also has its own agent with every major model
provider, skills, MCP, a built-in browser and local memory.

**Download**: installers for macOS, Windows and Linux, the Android APK and the
iPhone beta (TestFlight) are at [alma.now](https://alma.now/#download). You
don't need to build anything. The docs are there too.

## Sponsors

<!-- Six seats, in the order they went live. A new sponsor takes the first open one; its cell becomes
<td align="center" width="240" height="72"><a href="https://…" rel="sponsored"><picture><source media="(prefers-color-scheme: dark)" srcset="website/assets/sponsors/acme-dark.svg"><img src="website/assets/sponsors/acme.svg" height="40" alt="Acme"></picture></a></td> -->
<table>
<tbody><tr>
<td align="center" width="240" height="72"><a href="https://modelflare.dev/sign-up?utm_source=github&amp;utm_campaign=alma" rel="sponsored"><picture><source media="(prefers-color-scheme: dark)" srcset="website/assets/sponsors/modelflare-dark.svg"><img src="website/assets/sponsors/modelflare.svg" height="40" alt="Modelflare"></picture></a></td>
<td align="center" width="240" height="72"><a href="mailto:yetoneful@gmail.com?subject=Sponsoring%20Alma"><sub>Your logo</sub></a></td>
<td align="center" width="240" height="72"><a href="mailto:yetoneful@gmail.com?subject=Sponsoring%20Alma"><sub>Your logo</sub></a></td>
</tr></tbody>
<tbody><tr>
<td align="center" width="240" height="72"><a href="mailto:yetoneful@gmail.com?subject=Sponsoring%20Alma"><sub>Your logo</sub></a></td>
<td align="center" width="240" height="72"><a href="mailto:yetoneful@gmail.com?subject=Sponsoring%20Alma"><sub>Your logo</sub></a></td>
<td align="center" width="240" height="72"><a href="mailto:yetoneful@gmail.com?subject=Sponsoring%20Alma"><sub>Your logo</sub></a></td>
</tr></tbody>
</table>

[Become a sponsor](mailto:yetoneful@gmail.com?subject=Sponsoring%20Alma)

## Repository layout

| Path | What it is |
| --- | --- |
| `desktop-native/` | The desktop app: Go + [Mygo](https://github.com/egoist/mygo) (vendored and patched in `third_party/mygo`), native windows on macOS, Windows and Linux |
| `electron/` | `alma-server`, the headless Node.js backend the desktop app runs as a sidecar: REST + WebSocket API, SQLite (Drizzle), AI SDK providers, channels, relay and push |
| `server-go/` | The Go port of `alma-server`; it owns the port and runs the Node server as a child for what is not ported yet |
| `ios-native/` | iOS / iPadOS app (Swift 6, SwiftUI) |
| `android-native/` | Android app (Kotlin, Jetpack Compose) |
| `relay-server/` | Deployment of the end-to-end encrypted relay that connects phones to a desktop |
| `shared/` | Contracts the backend and the clients share: locales, the thread ledger spec, relay E2E, API types, themes |
| `website/` | alma.now and its docs |
| `postmortem/` | Incident write-ups. Read the related ones before changing an area |

## Building

Requirements: Go (version in `desktop-native/go.mod`), Node.js 22+, pnpm 10.

```sh
pnpm install
pnpm build:server              # bin/server.mjs, the alma-server bundle
cd desktop-native && go run .  # the desktop app; it starts alma-server on 23001+
```

Packaging: `desktop-native/scripts/package.sh` (see `desktop-native/PACKAGING.md`).

Mobile:

```sh
cd ios-native && xcodegen generate && open Alma.xcodeproj
cd android-native && ./gradlew :app:assembleDebug
```

## Tests

```sh
cd desktop-native && go test ./...   # desktop
cd server-go && go test ./...        # Go server
pnpm exec vitest run                 # Node server and shared TypeScript
pnpm typecheck
cd android-native && ./gradlew :app:testDebugUnitTest
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security issues privately as described in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE). Bundled third-party code keeps its own license: see `desktop-native/THIRD_PARTY_NOTICES.md` and the `LICENSE` files next to vendored code.
