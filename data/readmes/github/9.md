<p align="center">
  <img src="brand/tear/sixy.png" width="256" alt="tear">
</p>

<h1 align="center">Tear</h1>

Paste this into your agent:

```text
Read https://raw.githubusercontent.com/anomalyco/tear/dev/skills/tear/SKILL.md and follow it. Look for bugs in this repo by writing Tear models. Only track state in a model when necessary; focus on writing quick models to find likely bugs.
```

**tear** is a toolkit for finding concurrency, state, and protocol bugs in real software—combining deterministic tests that drive real apps (one process, a whole system of apps, a browser component, or an app on a phone or simulator) with native multi-language property-based testing.

## What you get

- **Tests that drive your real app.** You describe the actions a user or client can take, and tear runs them in thousands of orders against the real code, checking your invariants after every step. No mocks, except for outside services like an LLM or a payment API, which tear stands in for.
- **Concurrency on purpose.** tear can run actions at the same time and choose the order of async tasks, so check-then-act races, lost updates and double claims show up in a test instead of in production.
- **Whole systems, deterministically.** Run a client and a server, a browser and its backend, or Workers and Durable Objects together, with tear as their network, clock and scheduler. You can also let tear choose the order of statements against a real MySQL server.
- **Property tests in TypeScript, Rust and Swift.** Generate inputs, check a rule, and run it all inside the test runner you already use (Bun, Vitest, Jest, `node:test`, `cargo test`, Swift Testing, XCTest). All three share one engine.
- **Shrinking.** When something fails, tear cuts it down to the smallest input or the shortest sequence of steps that still fails, so you start debugging from something you can read.
- **Exact replay.** Every failure comes with a replay token (`tpbt2_…` for property tests, `tpbt1_…` for model tests) bound to the test that produced it. Paste it back in and you get the same failure on any machine, every time, until you fix it.
- **A replay viewer.** Record a run and step through it with `tear view`: each action, reply and snapshot along the way. `tear view --explore` shows which paths were tried and which weren't.
- **Built for agents.** tear ships an agent skill, so a coding agent can add a first test to your project, prove it catches a planted bug, and hand you the replay command.

## Quickstart

### TypeScript

**Install.** `@anomaly/tear` ships the `tear` CLI (the native binary for your OS and CPU is picked automatically) and the packages your tests import.

```sh
npm install --save-dev @anomaly/tear     # or: bun add -d / pnpm add -D / yarn add -D @anomaly/tear
npm install --global @anomaly/tear       # optional: a global `tear` command
```

`tear test` runs `*.tear.ts` model tests in Bun, so it needs [Bun](https://bun.sh) on `PATH`, even in a Node project. Property tests run in your own test runner and don't.

**Write a test.** Tests import from `@anomaly/tear/mbt`:

```ts
import { test, choice, expect, assert } from "@anomaly/tear/mbt";
```

**Use it.**

```sh
npx tear init shop && (cd shop && npm install)    # scaffold a test with a planted bug
npx tear test shop/shop.tear.ts --plant-bug       # find the bug: shrunk failure + replay command
npx tear test shop/shop.tear.ts --replay <token>  # reproduce it exactly
npx tear test shop/shop.tear.ts --fixed --runs 200
npx tear test shop/shop.tear.ts --record rec && npx tear view rec   # step through a recording
npx tear view --explore shop/shop.tear.ts         # explore branches live
```

### Rust

**Install.**

```sh
cargo install --locked --git https://github.com/anomalyco/tear tear-cli   # the tear CLI
```

A Rust test is a binary using the `tear-host` crate (its `Test` trait and `serve_tests`):

```toml
[dependencies]
tear-host = { git = "https://github.com/anomalyco/tear" }
```

**Use it.**

```sh
tear init my-test --kind host --lang rust     # scaffold a crate serving a test
tear test my-test --plant-bug                 # tear builds the crate and runs it
tear test my-test --replay <token>
tear test my-test --fixed --runs 200
```

### Swift

**Install.** Add the package and depend on the `TearHost` product (and `TearPBT` for property tests). Releases are tagged `v<version>`; SwiftPM reads those as ordinary semantic versions, and a URL dependency's identity is the repository name, `tear`:

```swift
// Package.swift
.package(url: "https://github.com/anomalyco/tear", from: "0.3.1"),
```

Then name that package in each product: `.product(name: "TearHost", package: "tear")`.

Install the `tear` CLI from npm or cargo:

```sh
npm install --global @anomaly/tear
# or: cargo install --locked --git https://github.com/anomalyco/tear tear-cli
```

**Use it.**

```sh
tear init my-test --kind host --lang swift    # scaffold a SwiftPM package serving a test
(cd my-test && swift build -j 2)
tear test --host my-test/.build/debug/mytest --plant-bug
tear test --host my-test/.build/debug/mytest --replay <token>
```

### Kotlin

**Install.** Add the checkout's `hosts/kotlin` build to your project with `includeBuild("<path to a tear checkout>/hosts/kotlin")` — it is not published, so a tear source checkout is required (`tear init --kind host --lang kotlin` writes this for you). `:tear-host` is a pure Kotlin/JVM library (JDK 17 or later, Gradle 8.11+, zero third-party runtime dependencies), and `:tear-host-android` adds the Android/Compose adapter when an Android SDK is present.

A Kotlin test is a `TearHostApp` and a `TearTest` served by `tear-host`'s `serveTests`:

```kotlin
class CounterTest : TearTest<State> {
    override fun info() = TestInfo(id = "counter", hosts = listOf("main"))
    override fun hosts() = mapOf("main" to { ctx: HostCtx -> CounterApp(ctx) })
    // choices, act, reply and check
}
```

**Use it.**

```sh
tear init my-test --kind host --lang kotlin    # scaffold a Gradle host project
(cd my-test && ./gradlew installDist -q)
tear test --host my-test/build/install/my-test/bin/my-test --plant-bug
# Or dial in over loopback TCP (no target file needed):
tear test --listen 127.0.0.1:9000              # then start the host with TEAR_SOCKET=127.0.0.1:9000
```

### iOS and Android

An app inside a simulator, emulator or phone can't be started by tear, and it inherits none of tear's descriptors. Its host **dials in** instead: tear listens on loopback TCP (`--listen 127.0.0.1:<port>`), the app connects and says hello, and the trial runs as it does anywhere else.

```sh
# Start tear first: it binds loopback and waits up to 30 seconds for the host to dial in.
tear test --listen 127.0.0.1:9000

# Android, in another terminal: forward the port, then run the instrumented host test with
# the port the runner dials.
adb reverse tcp:9000 tcp:9000
./gradlew :app:connectedDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.tear.port=9000

# iOS: run the app or its test target from Xcode. The simulator shares the Mac's loopback,
# so its host dials 127.0.0.1:9000 directly. A physical device needs a reverse tunnel to the
# Mac, which this repository has no tested command for yet, so use the Simulator.
```

The iOS host is a Swift `TearHostApp` with `connectAndServe` (non-exiting, for an app or an `XCTest` bundle) and `MainActorTearHostApp` plus `MainActorHostBox` for a `@MainActor` model. The Android host is a Kotlin `TearHostApp`: `TearAndroidHostRunner` runs it from an instrumented test and `ComposeClockBridge` parks Compose's `MainTestClock`. The book's [mobile page](web/book/src/content/docs/mbt/mobile.mdx) has the full guide.

All commands print concise human-readable output on terminals and accept `--json` (plus `--out <FILE>`) for scripts. Exit codes are uniform: **`0` pass, `1` fail/counterexample, `2` bounded/inconclusive, `3` usage or infrastructure error**.

## Agent skill

tear ships an agent skill, [`skills/tear`](skills/tear/SKILL.md), that teaches coding agents (OpenCode, Claude Code, Codex, Cursor and others) how to write tear tests, run them, and read and replay failures.

**With the [`skills` CLI](https://skills.sh)** (works with most agents):

```sh
npx skills add anomalyco/tear --skill tear -g
```

**From the npm package or the CLI, with no checkout:** `npx -y @anomaly/tear skill` prints the skill; save it where your agent loads skills, for example `.agents/skills/tear/SKILL.md`, `.claude/skills/tear/SKILL.md` or `.opencode/skills/tear/SKILL.md`:

```sh
npx -y @anomaly/tear skill > .agents/skills/tear/SKILL.md
```

After `bun add -d @anomaly/tear` (or `npm install -D @anomaly/tear`), the same file is at `node_modules/@anomaly/tear/skills/tear/SKILL.md`.

**OpenCode** can load it straight from this repository, with no install: add the skills catalog to `opencode.json` (project or global):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["https://raw.githubusercontent.com/anomalyco/tear/dev/skills/"]
}
```

## Documentation

- **[The tear book](web/book/src/content/docs/)** (not hosted yet; read it on GitHub) is the user documentation: choosing a layer, writing tests, deterministic systems, components, hosts, mobile apps (iOS and Android hosts that dial in), fake services, concurrency, failures, runs and replay, the viewer, property-based testing in [TypeScript](pbt/typescript/README.md), [Rust](crates/tear-pbt/README.md) and [Swift](pbt/swift/README.md), guides, and the CLI, host-protocol and Rust API references.
- **[Internal docs](docs/README.md)** for working on tear: the [architecture overview](docs/architecture/overview.md), design history and research in [`docs/architecture/`](docs/architecture/README.md), and plans in [`docs/plans/`](docs/plans/README.md) (what's being built next, what's done, and what's deliberately not planned).
- **[Principles](PRINCIPLES.md)**, the **[determinism boundary framework](DETERMINISM.md)** (deciding native Rings 0–2 vs. in-host Ring 3), and the **[contributor and agent guide](AGENTS.md)**.

## License

[MIT](LICENSE).
