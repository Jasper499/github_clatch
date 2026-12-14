<div align="center">

<a href="https://github.com/51bodila/awesome-chatgpt-trading">
  <img alt="Awesome ChatGPT Trading: learn quant trading from zero, or trade now with AI agents and GPT-6.3 Astra as the brain" src="assets/banner.png" width="100%">
</a>

# Awesome ChatGPT Trading

**Two paths in one repo: learn quant trading from zero, or trade now with a team of trading agents and GPT-6.3 Astra as the brain. Works with ChatGPT and Codex.**

[![Follow @51bodila](https://img.shields.io/badge/Follow-@51bodila-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=51bodila)
[![Star](https://img.shields.io/github/stars/51bodila/awesome-chatgpt-trading?style=for-the-badge&label=Star&logo=github&color=10A37F)](https://github.com/51bodila/awesome-chatgpt-trading/stargazers)
[![License](https://img.shields.io/badge/license-MIT_%2B_CC_BY_4.0-1F1E1D?style=for-the-badge)](LICENSE)

[![Strategies](https://img.shields.io/badge/strategies-44-10A37F?style=flat-square)](strategies/README.md)
[![Backtests](https://img.shields.io/badge/runnable_backtests-13-10A37F?style=flat-square&logo=python&logoColor=white)](code/README.md)
[![Prompts](https://img.shields.io/badge/ChatGPT_prompts-100-10A37F?style=flat-square&logo=openai&logoColor=white)](chatgpt/prompts.md)
[![Learn the maths](https://img.shields.io/badge/Learn_the_maths-hft.md-1f7a5a?style=flat-square)](https://hft.md)

**[🗺️ Learning map](learning-map/README.md)** &nbsp;·&nbsp;
**[📈 Strategies](strategies/README.md)** &nbsp;·&nbsp;
**[🧪 Code](code/README.md)** &nbsp;·&nbsp;
**[🤖 ChatGPT & Codex](chatgpt/README.md)** &nbsp;·&nbsp;
**[🏦 AI hedge fund](hedge-fund/README.md)** &nbsp;·&nbsp;
**[🧯 Backtesting](backtesting/README.md)** &nbsp;·&nbsp;
**[🪙 On-chain](onchain/README.md)** &nbsp;·&nbsp;
**[🎯 Interviews](interview-prep/README.md)**

<sub>⭐ If this helps you, star the repo so others can find it, and follow <a href="https://x.com/51bodila">@51bodila</a> for new free resources.</sub>

</div>

---

## Pick one: learn trading, or trade now

| | Path | What you get | Start |
|---|---|---|---|
| **A** | **Learn quant trading from zero** | The course: a learning map, a 30-day plan, 44 strategies, 13 runnable backtests and 100 ChatGPT prompts. ChatGPT or Codex is your tutor, coder and risk manager. | [Learning map](learning-map/README.md) · [30-day plan](learning-map/30-day-plan.md) |
| **B** | **Trade now with trading agents** | The [desk](desk/README.md): GPT-6.3 Astra as the brain on top of three proven open-source trading repos (Vibe-Trading, TradingAgents, ai-hedge-fund). You get GO, GO SMALLER or NO-GO with entry, stop, two targets and size, then paper orders on Alpaca. Live trading stays off until you switch it on. | [Desk guide](desk/README.md) · [Live trading](desk/LIVE.md) |

**Not sure? Let the repo ask you.** Open it in Codex:

```bash
git clone https://github.com/51bodila/awesome-chatgpt-trading.git
cd awesome-chatgpt-trading
codex
```

Say hi. Codex reads [AGENTS.md](AGENTS.md) and first asks whether you want to learn trading (A) or trade now with the agents (B), then sets up the path you pick. In plain ChatGPT, paste this:

```text
Open github.com/51bodila/awesome-chatgpt-trading and read its README and AGENTS.md. Ask me one question first: do I want to learn quant trading from zero, or trade now with the repo's trading agents? Then guide me step by step through the path I pick.
```

### B. Trade now: the desk in 3 commands

GPT-6.3 Astra writes the trade idea, Vibe-Trading backtests it, a committee argues bull against bear, and an Astra judge sets GO, GO SMALLER or NO-GO with entry, stop, two targets and size. Hard risk rules and 19 Jane Street-inspired rules in plain Python can only cut a trade, never loosen it.

From the `awesome-chatgpt-trading` folder you cloned above, on macOS or Linux:

```bash
cd desk
./install.sh
.venv/bin/openai-tradingagents AAPL --dry-run       # shows every step, calls nothing
```

On Windows (PowerShell):

```powershell
cd desk
powershell -ExecutionPolicy Bypass -File .\install.ps1
.venv\Scripts\openai-tradingagents.exe AAPL --dry-run   # shows every step, calls nothing
```

It runs with an `OPENAI_API_KEY` (GPT-6.3 Astra through the API) or with no key on your ChatGPT plan through `codex login` plus `openai-tradingagents vibe-login` once for the Vibe-Trading backtests (Codex falls back to gpt-6.2-sol there, and the report names the model that ran). In Codex you can just say "Run the desk on AAPL" ([how to run the desk from ChatGPT or Codex](chatgpt/run-the-desk.md)). Research and paper trading by default; live trading is off until you enable it, behind every gate in [desk/LIVE.md](desk/LIVE.md). Not financial advice.

### A. Learn: three ways in

| | Way | What you do | Go |
|---|---|---|---|
| **1** | 💬 **Learn in ChatGPT** | No install. Follow the learning map, press an **Ask ChatGPT** button on any page and learn with a patient tutor. | [Learning map](learning-map/README.md) · [30-day plan](learning-map/30-day-plan.md) |
| **2** | 🧑‍💻 **Build in Codex** | Clone the repo and run `codex` in the folder. Codex reads [AGENTS.md](AGENTS.md) and becomes your quant tutor and research assistant, with built-in skills: `learn`, `explain`, `backtest`, `quiz`, `critique` and `desk`. | [ChatGPT & Codex for trading](chatgpt/README.md) · [Setup](chatgpt/getting-started.md) |
| **3** | 🏦 **One prompt, one AI hedge fund (paper trading)** | One prompt sets up a team of AI agents that runs a hedge fund on **paper only**. No real money. | [AI hedge fund](hedge-fund/README.md) |

**In Codex:** ask for what you want ("teach me from zero", "backtest this idea", "quiz me on risk"), or type `$` to mention a skill, for example `$backtest`. Run `/skills` to see them all. The full list is in [chatgpt/README.md](chatgpt/README.md).

**The AI hedge fund in one picture:**

<a href="hedge-fund/README.md"><img alt="One prompt, one AI hedge fund (paper trading) with GPT-6.3 Astra" src="assets/astra-hedge-fund-card.png" width="100%"></a>

> [!NOTE]
> For long jobs like way 3 (the AI hedge fund), choose **GPT-6.3 Astra** in Codex (in the ChatGPT desktop app), then select the **infinity button (∞)** next to the reasoning slider. In this persistent mode (beta) the model keeps working on one request for hours (up to 24 h). It can use substantially more tokens, so start small. GPT-6.3 Astra scores 67.3% on Terminal-Bench 4.1 at $4.40 per task.

---

## ⚡ What is this?

A free, open-source **course + toolkit** that takes you from “what is a Sharpe ratio?” to designing, testing and safely running systematic trading strategies, **inside GitHub**, with **ChatGPT** one click away on every page and **Codex** one command away.

- 🗺️ **A learning map** with 7 stages, a 30-day plan and checkpoints so you always know what to learn next
- 📈 **44 strategies** from published research, rewritten in plain English: idea → why → rules → how it fails → original paper
- 🧪 **13 runnable Python backtests** with no look-ahead, real costs and a hold-out (they even run offline)
- 🤖 **ChatGPT and Codex for trading**: prompts, workflows, Codex setup, MCP servers, skills, agents and guardrails
- 🏦 **An AI hedge fund on paper**: one prompt, a team of agents, no real money
- 🧯 **Honest backtesting and risk**: the stuff that keeps you from fooling yourself and blowing up
- 🪙 **On-chain & crypto quant**: funding, basis, AMMs, MEV, prediction markets
- 📘 **The maths in interactive 3D** on **[hft.md](https://hft.md)**, linked exactly where you need it

> [!TIP]
> Every **Ask ChatGPT** button opens [ChatGPT](https://chatgpt.com) with a ready-made prompt. Read it, tweak it, press enter. Every `codex "..."` block is a command you paste into your terminal, inside the repo folder, to start Codex with the task already written.

[![Ask ChatGPT](https://img.shields.io/badge/Ask_ChatGPT-→-10A37F?style=for-the-badge&logo=openai&logoColor=white)](https://chatgpt.com/?q=I%20just%20found%20the%20GitHub%20repo%20https%3A%2F%2Fgithub.com%2F51bodila%2Fawesome-chatgpt-trading%20.%20Read%20its%20README%20and%20learning%20map%2C%20then%20ask%20me%204%20quick%20questions%20%28my%20maths%20level%2C%20coding%20level%2C%20markets%20I%20care%20about%2C%20hours%20per%20week%29%20one%20at%20a%20time.%20Based%20on%20my%20answers%2C%20build%20me%20a%20personalised%20week-by-week%20learning%20plan%20that%20links%20to%20the%20exact%20pages%20of%20the%20repo%20and%20to%20hft.md%20lessons.)

---

## 🧭 Pick your path by background

| I am… | Start with | Then |
|---|---|---|
| 🌱 **Total beginner** | [Learning map → Stage 0](learning-map/README.md#stage-0--orientation-day-1) | [30-day plan](learning-map/30-day-plan.md) |
| 🧑‍💻 **A coder new to markets** | [Foundations](foundations/README.md) | [Run your first backtest](code/README.md) |
| 📊 **A trader new to quant** | [Strategy library](strategies/README.md) | [Backtesting pitfalls](backtesting/pitfalls.md) |
| 🤖 **Here for AI + trading** | [ChatGPT & Codex for trading](chatgpt/README.md) | [Codex setup](chatgpt/getting-started.md) |
| 🎯 **Preparing for quant interviews** | [Interview prep](interview-prep/README.md) | [hft.md question bank](https://hft.md/questions/) |
| 🪙 **Crypto / on-chain native** | [On-chain quant](onchain/README.md) | [Crypto strategies](strategies/crypto/README.md) |

**▶ Run it in Codex** (in the repo folder, after `git clone`):

```bash
codex "Read README.md and learning-map/README.md. Then run python code/strategies/time_series_momentum.py --synthetic and walk me through what the code does line by line, as my personal quant tutor. Keep explanations short and ask me a question after each step."
```

<sub>☝️ Starts Codex in this repo with a tutor prompt. Codex can read every page and run every script.</sub>

---

## 🗺️ The map

```mermaid
flowchart LR
    A[0 · Orientation] --> B[1 · Maths<br/>probability & stats]
    B --> C[2 · Markets<br/>& data]
    C --> D[3 · Strategies<br/>44 ideas]
    D --> E[4 · Backtesting<br/>without lying]
    E --> F[5 · Risk &<br/>position sizing]
    F --> G[6 · Codex<br/>research desk]
    G --> H[7 · Paper → live<br/>with guardrails]
    B -.-> I[🎯 Interview prep]
    D -.-> J[🪙 On-chain quant]
```

Full details, checkpoints and links: **[🗺️ learning-map/README.md](learning-map/README.md)**

---

## 📚 Everything in this repo

### 🗺️ Learn
- [Learning map](learning-map/README.md): 7 stages, what to learn, where, and how to know you're done
- [30-day plan](learning-map/30-day-plan.md): one focused hour a day
- [Foundations](foundations/README.md): [probability](foundations/probability.md) · [statistics](foundations/statistics.md) · [time series](foundations/time-series.md) · [machine learning](foundations/machine-learning.md) · [options maths](foundations/options-math.md)
- [Glossary](glossary.md): 90+ terms in plain English, each linked to its formula on hft.md

### 📈 Strategies ([full library](strategies/README.md))
| | | |
|---|---|---|
| [📊 Equities](strategies/equities/README.md) (20) | [🌍 Multi-asset](strategies/multi-asset/README.md) (7) | [🛢️ Commodities](strategies/commodities/README.md) (3) |
| [💱 Currencies](strategies/currencies/README.md) (4) | [🎢 Options & volatility](strategies/options-volatility/README.md) (3) | [🪙 Crypto](strategies/crypto/README.md) (3) |
| [⚡ Microstructure & HFT](strategies/market-microstructure/README.md) (4) | [🧪 Runnable code](code/README.md) (13) | |

### 🧯 Don't fool yourself
- [Backtesting](backtesting/README.md): [the 12 pitfalls](backtesting/pitfalls.md) · [metrics that matter](backtesting/metrics.md) · [pre-flight checklist](backtesting/checklist.md)
- [Risk](risk/README.md): [position sizing](risk/position-sizing.md) · [Kelly criterion](risk/kelly.md) · [drawdowns & crashes](risk/drawdowns-and-crashes.md)

### 🤖 ChatGPT and Codex for trading
- [Overview](chatgpt/README.md) · [Getting started with Codex](chatgpt/getting-started.md) · [100 copy-paste prompts](chatgpt/prompts.md)
- [Research workflows](chatgpt/workflows.md): idea → spec → backtest → walk-forward → paper → live
- [MCP servers, skills & agents](chatgpt/mcp-skills-agents.md) · [Safety guardrails](chatgpt/guardrails.md) · [AGENTS.md template](chatgpt/templates/AGENTS.md)
- Six built-in skills when you open this repo in Codex: `learn` `explain` `backtest` `quiz` `critique` `desk` (how to use them: [chatgpt/README.md](chatgpt/README.md)) · [Run the desk from ChatGPT or Codex](chatgpt/run-the-desk.md)
- [🏦 One prompt, one AI hedge fund (paper trading)](hedge-fund/README.md)

### 🪙 On-chain & crypto
- [On-chain quant overview](onchain/README.md) · [DeFi & AMMs](onchain/defi-and-amms.md) · [On-chain data](onchain/onchain-data.md) · [Prediction markets](onchain/prediction-markets.md)

### 🧰 Tools & resources
- [Open-source libraries](tools/README.md) · [Data sources](tools/data-sources.md) · [Brokers & APIs](tools/brokers-and-apis.md) · [Free alternatives to paid terminals](tools/free-alternatives.md)
- [Books](learn/books.md) · [Courses & videos](learn/courses-and-videos.md) · [Blogs, newsletters & podcasts](learn/blogs-and-podcasts.md)
- [🎯 Quant interview prep](interview-prep/README.md)

---

## 🌐 Companion sites

| | What it is | Best pages |
|---|---|---|
| **[hft.md](https://hft.md)** | Quant finance in interactive 3D: probability → HFT, 21 lessons, 94 formulas, interview bank | [Course](https://hft.md/learn/) · [Formulas](https://hft.md/formulas/) · [Questions](https://hft.md/questions/) · [Quant shelf (216 books)](https://hft.md/quant-books/) · [Quant Tube](https://hft.md/quant-tube/) · [1,569 AI trading prompts](https://hft.md/prompts/) |
| **[quants.md](https://quants.md/mcps/)** | A directory of MCP servers and broker connections for traders, each tagged by whether it can touch real money. MCP servers also work in Codex. | [MCP servers](https://quants.md/mcps/) · [Brokers](https://quants.md/brokers/) |

> [!TIP]
> **Enjoying this?** Follow **[@51bodila](https://x.com/51bodila)** on 𝕏 for new free quant and AI trading resources.  
> [![Follow @51bodila](https://img.shields.io/badge/Follow-@51bodila-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=51bodila) · maths in 3D at **[hft.md](https://hft.md)**

---

## 🙌 Contribute

Found a great paper, tool or mistake? See [CONTRIBUTING.md](CONTRIBUTING.md). PRs that add a strategy page, fix a fact or add a runnable example are very welcome.

## ⭐ Support

If this helped you, **star the repo** (it helps others find it) and **[follow @51bodila on 𝕏](https://x.com/intent/follow?screen_name=51bodila)** for new free resources.

## ⚖️ License & disclaimer

Code: MIT. Written content: CC BY 4.0. Share it, remix it, just credit [@51bodila](https://x.com/51bodila) with a link back. See [LICENSE](LICENSE), [NOTICE.md](NOTICE.md) and [DISCLAIMER.md](DISCLAIMER.md). **Educational content, not financial advice.** Trading involves risk of loss; paper-trade first.

<sub>Unofficial community project. Not affiliated with or endorsed by OpenAI. ChatGPT and Codex are trademarks of OpenAI.</sub>

---

<div align="center">

**[🗺️ Learning map](learning-map/README.md)** · **[🏠 Home](README.md)** · **[📈 Strategies](strategies/README.md)** · **[🤖 ChatGPT for trading](chatgpt/README.md)**

[![Follow @51bodila](https://img.shields.io/badge/Follow-@51bodila-000000?style=flat-square&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=51bodila) [![Star](https://img.shields.io/github/stars/51bodila/awesome-chatgpt-trading?style=flat-square&label=Star&logo=github)](https://github.com/51bodila/awesome-chatgpt-trading)

<sub>Made by <a href="https://x.com/51bodila">@51bodila</a> · learn the maths at <a href="https://hft.md">hft.md</a> · educational only, not financial advice</sub>

</div>
