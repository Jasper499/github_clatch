<div align="center">

# ◢ OpenTick

**A lightweight, self-hosted, open-source alternative to TradingView, written in Anthropic's [Rattle](https://github.com/anthropics/rattle).**

The whole terminal UI is **130 KB**, 30 days of live data for 4 markets takes **about 8 MB of RAM**, and it has **0 dependencies**.<br>
8 timeframes · 8 indicators · 11 drawing tools · price alerts · bar replay · depth of market · paper trading.<br>
One native binary. No signup, no API keys.

[![License: MIT](https://img.shields.io/badge/license-MIT-16c784)](LICENSE)
[![Written in Rattle](https://img.shields.io/badge/written%20in-Rattle-d97757)](https://github.com/anthropics/rattle)
[![Platform](https://img.shields.io/badge/platform-x86--64%20Linux-3b82f6)](#run-it-natively)
[![CI](https://github.com/RitOnchain/opentick/actions/workflows/ci.yml/badge.svg)](https://github.com/RitOnchain/opentick/actions/workflows/ci.yml)
[![Follow @RitOnchain on X](https://img.shields.io/badge/Follow-%40RitOnchain-000000?logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain)

**[▶ Live demo](https://ritonchain.github.io/opentick/)** · [Run it natively](#run-it-natively) · [API](#http-api) · [How it's built](#how-its-built) · **[Follow the creator](https://x.com/intent/follow?screen_name=RitOnchain)**

<img src="docs/screenshot.png" alt="OpenTick terminal: BTCUSD 15-minute candles with SMA, EMA, Fibonacci retracement and a trend line, RSI and MACD panes, a long position with its stop loss, and the order ticket" width="100%">

<br/><a href="https://quants.md"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/quants-explore-dark.png"><img alt="AI Trader Library, supported by quants.md. Explore now" src="assets/quants-explore-light.png" width="100%"></picture></a>

</div>

## OpenTick in numbers

| | |
|---|---|
| Terminal UI, chart engine included | **130 KB**, one HTML file compiled into the binary |
| Market data in memory | **about 8 MB** for 4 markets: 30 days of 1-minute candles plus 2 years of daily |
| Runtime dependencies | **0**: no npm, no CDN, no framework, no database |
| Install steps for users of the binary | **1**: copy one file and run it |
| Docker image | **`FROM scratch`**: the binary and nothing else |
| Rattle source | **about 3,600 lines** in 9 crates and their tests |
| Live demo | runs in your browser tab with **no server at all** |

## Why OpenTick

- **Tiny.** The whole terminal UI, chart engine included, is a single ~130 KB HTML file compiled into the binary. Live market state for four symbols is about 8 MB of RAM (30 days of one-minute candles plus two years of daily candles).
- **No dependencies.** No npm, no CDN, no framework, no database. Rattle has no package manager, so the server uses only Rattle's own standard library.
- **Fast.** On the author's own 32 GB x86-64 Linux machine, the Rattle build ran about 10× faster than Rust.
- **Checked by a machine.** Rattle proves the code memory-safe down to the x86-64 executable, and the core domain types carry `requires` / `ensures` contracts checked by the AnTT proof assistant.
- **Yours.** It runs on your machine. Your drawings and settings stay in your browser.

## Features

| | |
|---|---|
| **Charts** | Candlesticks with volume, 8 timeframes (1m, 5m, 15m, 30m, 1h, 4h, 1d, 1w), pan, zoom, pinch-zoom on touch, crosshair with OHLC readout, last-price, bid and ask tags |
| **Indicators** | SMA, EMA, Bollinger Bands, VWAP (daily session), RSI, MACD (12, 26, 9), Stochastic, ATR, each with adjustable periods |
| **Drawing tools** | Trend line, ray, extended line, horizontal line, vertical line, rectangle, Fibonacci retracement, long position, short position (risk:reward), measure, text note, magnet snapping to OHLC. Drawings are stored in time and price, so they stay on the level they mark across timeframes |
| **Price alerts** | Put an alert on any horizontal line, trend line or ray. The server watches every tick and notifies you when price crosses it (with a 30-second cooldown) |
| **Bar replay** | Pick any bar, hide everything after it, and play the chart forward at 1×, 2×, 5× or 10×, or step bar by bar. Replay moves the chart only: orders, positions and alerts keep running on current prices |
| **Paper trading** | $100,000 account. Market, Limit, Stop and Stop-Limit orders, stop loss and take profit, partial and full closes, editable SL/TP, 10× margin, 0.04% fees on entry and exit, order lines on the chart, fills and trade history. Margin is checked again when a pending order fills, and positions are liquidated (biggest loss first) if equity falls below half the margin they use. Money is fixed-point (micro-dollars), so balances never drift |
| **Depth of market** | 14-level L2 ladder with cumulative size, spread and order-book imbalance |
| **Watchlist** | BTCUSD, ETHUSD, SOLUSD and XRPUSD with live prices and 24-hour change |
| **Mobile** | The layout stacks on phones, and charts pan and pinch-zoom by touch |

The live demo uses real Binance prices. The native binary uses a built-in, reproducible data generator, so it works offline with no API key. To plug in a real exchange, implement the `MarketDataProvider` trait in [`crates/adapters`](crates/adapters/src/lib.rt).

## Try it in your browser

Open the **[live demo](https://ritonchain.github.io/opentick/)**. GitHub Pages can't run a native binary, so the page runs [`web/engine.js`](web/engine.js) instead: a line-for-line JavaScript port of the Rattle crates that answers the same API inside your tab.

The demo shows **real BTC, ETH, SOL and XRP prices** (against USDT): candles, live trades, best bid and ask, and the order book come from Binance's free public market data, which needs no API key. Your browser connects to Binance directly, so the demo has no server and costs nothing to run. Trading is always paper trading. If Binance can't be reached from your network, the demo switches to simulated prices. The badge at the top right always says which you're seeing: `LIVE · BINANCE DATA`, `DEMO · SIMULATED DATA` or `LIVE · NATIVE SERVER`. If the Binance stream goes quiet for 15 seconds, the badge shows `LIVE · RECONNECTING…`, prices stop moving your paper account until data flows again, and the stream reconnects on its own.

## Run it natively

OpenTick builds with Rattle, which runs on **x86-64 Linux** only. You need a CPU with AVX2, gcc, [Bazelisk](https://bazel.build/install/bazelisk) installed as `bazel`, and [rustup](https://rustup.rs). Bootstrapping the Rattle compiler is a one-time step that takes 4 to 6 hours and 32 GiB of RAM. After that, builds need 16 GiB.

```sh
# 1. Rattle, next to this repository (OpenTick finds it at ../rattle/rattle)
git clone https://github.com/anthropics/rattle.git
(cd rattle/antt && rustup target add x86_64-unknown-linux-musl)
(cd rattle/rattle && ./bootstrap.sh)          # once: 4-6 hours, 32 GiB

# 2. OpenTick
git clone https://github.com/RitOnchain/opentick.git
cd opentick
bazel run //crates/server:opentick            # builds, checks the proofs, and starts the server
```

Open **http://127.0.0.1:8080**.

| Setting | Default | |
|---|---|---|
| `OPENTICK_HOST` | `127.0.0.1` | Set `0.0.0.0` to reach it from other devices on your network |
| `OPENTICK_PORT` | `8080` | |
| `OPENTICK_TOKEN` | not set | When set, every API call needs this token. Open the page as `http://host:port/?token=YOUR_TOKEN` |

```sh
OPENTICK_HOST=0.0.0.0 OPENTICK_TOKEN=$(openssl rand -hex 16) OPENTICK_PORT=9000 bazel run //crates/server:opentick
```

### Security

- **Local by default.** The server listens on `127.0.0.1`, so only your own machine can reach it.
- **No cross-site trading.** Every `POST` must carry the `X-OpenTick` header, and its `Origin` (when the browser sends one) must be the server itself. A web page on another site can't send that header without the server's permission, which it never gives, so a page you visit can't place orders or reset your account.
- **No DNS rebinding.** Without a token, the server only answers requests addressed to `localhost` or an IP address, so a site that points its own domain name at your machine is refused.
- **Token for shared networks.** If you listen on `0.0.0.0`, set `OPENTICK_TOKEN`: anyone else on the network then needs the token. The server prints a warning if you don't. The token is also what lets you serve OpenTick under a domain name, behind your own reverse proxy.
- **Bounded.** At most 64 connections and 16 live streams at once; request headers must arrive complete within 16 KB and 10 seconds; request bodies are refused; at most 200 pending orders, 200 open positions and 200 alerts.
- **Strict input.** A malformed or out-of-range number is an error, never a silent default. Prices and quantities must be finite and at most 1,000,000,000, and prices must sit on the instrument's tick size.

### Share the binary

The build is one static executable with no libc, so it runs on any x86-64 Linux machine as it is, with no Rattle needed there:

```sh
bazel build //crates/server:opentick
cp -L bazel-bin/crates/server/opentick ~/opentick && ~/opentick
```

### Docker

```sh
bazel build //crates/server:opentick
mkdir -p build && cp -L bazel-bin/crates/server/opentick build/opentick
docker build -t opentick .
docker run --rm -p 127.0.0.1:8080:8080 opentick   # local only; add -e OPENTICK_TOKEN=... to share it
```

The image is built `FROM scratch`: it holds the binary and nothing else.

## Tests

```sh
bazel test //tests:conformance_test     # Rattle: indicators, engine, orders, book, alerts, replay, data
node web/engine.test.mjs                # the browser engine, held to the same numbers
```

CI runs the browser engine tests and checks that the built page matches its sources on every push.

## How it's built

```
crates/
├── types/        Domain types: candles, orders, positions, fills. Plain Rattle with AnTT contracts
├── series/       Candle storage, live tick ingestion, binary search by time, timeframe resampling
├── indicators/   SMA, EMA, RSI, MACD, Bollinger Bands, ATR, Stochastic, VWAP
├── geometry/     Hit testing and line-cross price alerts with cooldown
├── dom/          Depth-of-market ladder, spread, imbalance
├── engine/       Paper-trading engine: orders, margin, fees, SL/TP, fixed-point PnL
├── replay/       Bar replay controller: play, pause, step, seek, speed
├── adapters/     MarketDataProvider trait and the built-in offline data provider
└── server/       HTTP/1.1 + Server-Sent Events server, JSON API, embedded UI
tests/            Conformance tests (rattle_test)
web/              Terminal UI source and the browser engine
tools/            build_html.py (builds the page), dev-server.mjs (UI work without Rattle)
docs/             GitHub Pages demo
```

**How Rattle checks it.** Rattle proves every crate free of undefined behaviour, down to the x86-64 executable. The `types` crate is plain Rattle: its functions are `#[total]`, and their `ensures` clauses (for example, that a timeframe's interval is never zero) are proved by AnTT on every build. The other crates use Rattle's Rust dialect, where integer overflow and out-of-bounds indexing stop the program instead of corrupting memory, and the proofs cover memory safety. All prices, quantities and balances in the engine are integers in micro-units, with `i128` for products, so there is no floating-point drift in the account.

**Threads.** A ticker thread moves every market twice a second. Each tick extends the candles, marks the paper account to market (filling orders, triggering SL/TP and liquidating below maintenance margin), checks alerts and advances replays. A replay remembers the time of its bar, so it stays on that bar as history grows or old history is trimmed. Each HTTP connection gets its own thread, up to 64. All state sits behind one `Mutex`, so there is no lock ordering to get wrong; live streams build each update under the lock and write it to the socket after releasing it, so a slow client never holds anyone up.

**The UI.** [`web/terminal.src.html`](web/terminal.src.html) is plain HTML, CSS and a canvas chart. `python3 tools/build_html.py` inlines the engine and writes it to `crates/server/src/assets/terminal.html`, which the server embeds with `include_str!`, and to `docs/index.html`, the demo. To work on the UI without building Rattle, run `node tools/dev-server.mjs` and open http://127.0.0.1:8080. It serves the same API from the browser engine and labels itself `LIVE · DEV SERVER`.

## HTTP API

Parameters go in the query string. Prices and quantities are decimals.

| Method | Path | Parameters |
|---|---|---|
| GET | `/api/health` | |
| GET | `/api/instruments` | |
| GET | `/api/candles` | `symbol`, `tf` (`1m` … `1w`), `limit` (10-5000), optional periods `sma`, `ema`, `bb`, `bbk`, `rsi`, `atr`, `stochk`, `stochd` |
| GET | `/api/dom` | `symbol`, `levels` (1-50) |
| GET | `/api/account` | |
| GET | `/api/stream` | Server-Sent Events, twice a second: quotes, account and events (`alert`, `close` for SL/TP hits and liquidations, `rejected` for pending orders that lacked margin when their price came) |
| POST | `/api/orders` | `symbol`, `side` (required: `LONG`/`BUY` or `SHORT`/`SELL`), `kind` (`MARKET`, `LIMIT`, `STOP`, `STOP_LIMIT`), `qty`, `price`, `stop`, `sl`, `tp` |
| POST | `/api/orders/cancel` | `id` |
| POST | `/api/positions/close` | `id`, `qty` (a positive amount; omit it to close the whole position) |
| POST | `/api/positions/modify` | `id`, `sl`, `tp` |
| POST | `/api/account/reset` | |
| GET / POST | `/api/alerts` | List: `symbol`. Create: `symbol`, `kind` (`horizontal`, `trendline`, `ray`, `extended`), `p1`, `t1`, `p2`, `t2`, `label` |
| POST | `/api/alerts/delete` | `id` |
| GET / POST | `/api/replay` | `symbol`, `action` (`start`, `play`, `pause`, `step`, `speed`, `seek`, `stop`), `tf`, `index`, `value`. Replay moves the chart only |

Every `POST` needs the `X-OpenTick` header (see [Security](#security)); with `OPENTICK_TOKEN` set, every call also needs `X-OpenTick-Token`. Prices (`price`, `stop`, `sl`, `tp`) must be multiples of the instrument's `tick` from `/api/instruments`. In `/api/account`, orders carry `status` and `triggered` (a Stop-Limit whose stop was hit, now resting at its limit), closed trades carry `partial` and `remaining` (a partial close leaves the position open), and `rejected` lists pending orders the engine could not fill.

```sh
curl -X POST -H "X-OpenTick: 1" "http://127.0.0.1:8080/api/orders?symbol=1&side=LONG&kind=MARKET&qty=0.1&sl=95000&tp=110000"
```

## Disclaimer

OpenTick is a charting and paper-trading tool. The live demo shows real market prices from Binance's public data; the native binary's market data is generated. Every trade is simulated. Nothing here is financial advice.

## Creator

<a href="https://x.com/intent/follow?screen_name=RitOnchain"><img src="docs/creator.png" width="88" align="left" alt="RitOnchain" style="border-radius:50%;margin-right:16px"></a>

OpenTick is built by **[@RitOnchain](https://x.com/RitOnchain)**: open-source AI and trading tools, written up so anyone can follow along.

**[Follow @RitOnchain on X →](https://x.com/intent/follow?screen_name=RitOnchain)**

If OpenTick is useful to you, a ⭐ on this repo helps others find it.

<br clear="left">

## License

[MIT](LICENSE) © RitOnchain
