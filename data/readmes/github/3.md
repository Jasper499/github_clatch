<div align="center">

<a href="https://github.com/51bodila/quant-trading-math">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img alt="Quant Trading Math: the math behind trading bots. 10 levels, 50 formulas, tested Python for any trading system" src="assets/banner-light.png" width="100%">
  </picture>
</a>

<br/>

[![Tests](https://github.com/51bodila/quant-trading-math/actions/workflows/tests.yml/badge.svg)](https://github.com/51bodila/quant-trading-math/actions/workflows/tests.yml)
[![Stars](https://img.shields.io/github/stars/51bodila/quant-trading-math?style=flat-square&logo=github&color=2563eb)](https://github.com/51bodila/quant-trading-math/stargazers)
![Formulas](https://img.shields.io/badge/formulas-50-2563eb?style=flat-square)
![Functions](https://img.shields.io/badge/python_functions-152-2563eb?style=flat-square&logo=python&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-150_tools-2563eb?style=flat-square)
![Tests](https://img.shields.io/badge/tests-226_passing-1a7f37?style=flat-square)
![Deps](https://img.shields.io/badge/deps-numpy_+_scipy-1F1E1D?style=flat-square)
[![License](https://img.shields.io/badge/license-MIT-1F1E1D?style=flat-square)](LICENSE)

[![Follow @51bodila](https://img.shields.io/badge/Follow-@51bodila-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=51bodila)
[![Interactive sheet](https://img.shields.io/badge/Interactive_sheet-quant--trading--math.fullist.dev-2563eb?style=for-the-badge)](https://quant-trading-math.fullist.dev)

</div>

---

## ⚡ What is this?

**The core math behind quant trading bots, in one repo.** 10 levels, 50 formulas. For every formula you get:

- 🧠 **What it means**, in one plain sentence
- 💰 **Where it makes money**, with the arithmetic worked step by step
- 🎯 **How interviews test it**, with the answer hidden until you click
- 🐍 **A tested Python function** you can import into any trading system, backtester or bot

Every number on the sheet is reproduced by a unit test. **226 tests, 152 functions, numpy + scipy only.**

🔌 **New: plug it into Claude, Cursor or Codex as an MCP server.** Your AI stops doing quant math in its head and calls 150 tested functions instead. [Set it up in 1 minute ↓](#-plug-it-into-your-ai-mcp)

## 🚀 Install

```bash
pip install git+https://github.com/51bodila/quant-trading-math
```

```python
import qtmath as qm

qm.kelly_fraction(p=0.55, b=1.0)                              # 0.10   bet 10% at even odds with a 55% edge
qm.black_scholes_call(S=100, K=100, r=0.05, sigma=0.2, T=1)  # 10.45  the classic call price
qm.sharpe_t_stat(0.2, 36)                                     # 1.2    monthly Sharpe 0.2 over 3 years is NOT significant
qm.prob_at_least_one_false_win(20)                            # 0.64   20 backtests at 5%: 64% chance of a fake winner
qm.parametric_var(sigma=0.02, value=1_000_000)                # 32897  one-day 95% VaR on $1M with 2% daily vol
qm.research.expected_max_sharpe(50, 0.5)                      # 1.14   the best of 50 random strategies "looks" this good
```

Every level is also a submodule: `qm.probability`, `qm.statistics`, `qm.linear_algebra`, `qm.optimization`, `qm.time_series`, `qm.stochastic`, `qm.derivatives`, `qm.risk`, `qm.microstructure`, `qm.research`.

---

## ✅ Check your strategy in one command

The formulas are only worth something when you apply them to your own numbers. Give `qtmath-check` the daily returns of your bot or backtest (a CSV with one column) and it runs the Level 2, 8 and 10 math on them:

```bash
qtmath-check my_returns.csv                 # you tested one idea
qtmath-check my_returns.csv --trials 50     # you picked the best of 50 backtests
```

You get: is the Sharpe significant, the Probabilistic and Deflated Sharpe (how much of it is luck after all the ideas you tried), how many years of data you need before it counts, max drawdown and time under water, VaR and ES, Kelly size, and one verdict: **edge looks real**, **promising but unproven** or **no evidence of edge**, with the reasons in plain English. Same strategy, same Sharpe 1.18: one idea tested → *promising but unproven*; best of 50 → *no evidence of edge*. [Full example →](examples/check_my_strategy.md)

In Claude or Cursor with the MCP server connected, just say: *"check my strategy, here are my daily returns, I tried about 20 variations"*.

It is a statistical check, not proof: it cannot see look-ahead bias, trading costs you forgot or a regime change.

---

## 🔌 Plug it into your AI (MCP)

LLMs are bad at arithmetic. Ask one for an option price or a Kelly size and it guesses. Connect this repo as an **MCP server** and Claude, Cursor or Codex calls the tested function instead: **150 tools**, one per function, each with the formula, units and an example in its description. No API keys, no extra dependencies.

**1. Install** (once)

```bash
pip install git+https://github.com/51bodila/quant-trading-math
```

**2. Connect your AI**

| App | How |
|---|---|
| **Claude Code** | `claude mcp add quant-math -- qtmath-mcp` |
| **Codex CLI** | `codex mcp add quant-math -- qtmath-mcp` |
| **Claude Desktop** | Settings → Developer → Edit Config, add the JSON below, restart |
| **Cursor** | Settings → MCP → Add new MCP server, or put the JSON below in `~/.cursor/mcp.json` |

```json
{
  "mcpServers": {
    "quant-math": { "command": "qtmath-mcp" }
  }
}
```

**3. Ask in plain words**

```text
Price a 1-year at-the-money call: spot 100, strike 100, rate 5%, vol 20%. Then its delta,
and the Kelly size for a 55% win rate at even odds.
```

The AI calls `black_scholes_call` → **10.45**, `delta` → **0.637**, `kelly_bet_fraction` → **0.10**, then explains them. Every one of those numbers is pinned by a unit test.

> `qtmath-mcp` not found? Use the full path to Python instead: `"command": "python", "args": ["-m", "qtmath.mcp_server"]`.

---

## 🗺️ The 10 levels

<p align="center">
  <img src="assets/quant-math-sheet.png" alt="The entire quant theory on one sheet: 10 levels and 50 formulas" width="460">
</p>

| Level | What it answers | The 5 formulas | Code |
|:-:|---|---|---|
| **[1 · Probability](levels/01-probability/README.md)** | *the language of uncertainty* | Bayes' rule · linearity of expectation · variance · total expectation · key distributions | [`level01_probability.py`](qtmath/level01_probability.py) |
| **[2 · Statistics](levels/02-statistics/README.md)** | *is it real or is it noise?* | standard error · t-stat of a Sharpe · OLS · correlation and R² · multiple testing | [`level02_statistics.py`](qtmath/level02_statistics.py) |
| **[3 · Linear algebra](levels/03-linear-algebra/README.md)** | *how everything moves together* | covariance matrix · portfolio variance · eigenvalues and PCA · inverse and conditioning · shrinkage | [`level03_linear_algebra.py`](qtmath/level03_linear_algebra.py) |
| **[4 · Calculus & optimization](levels/04-calculus-optimization/README.md)** | *find the best decision* | Taylor · gradient descent · Lagrange · mean-variance weights · convexity and Jensen | [`level04_calculus_optimization.py`](qtmath/level04_calculus_optimization.py) |
| **[5 · Time series](levels/05-time-series/README.md)** | *markets have memory, sometimes* | log returns · autocorrelation · ADF · cointegration and half-life · GARCH(1,1) | [`level05_time_series.py`](qtmath/level05_time_series.py) |
| **[6 · Stochastic calculus](levels/06-stochastic-calculus/README.md)** | *the math of random paths* | random walk · Brownian motion · GBM · Itô's lemma · gambler's ruin | [`level06_stochastic_calculus.py`](qtmath/level06_stochastic_calculus.py) |
| **[7 · Derivatives](levels/07-derivatives/README.md)** | *pricing the future* | Black-Scholes · put-call parity · the Greeks · implied vol · gamma P&L | [`level07_derivatives.py`](qtmath/level07_derivatives.py) |
| **[8 · Portfolio & risk](levels/08-portfolio-risk/README.md)** | *how much to bet, how much you can lose* | CAPM · Fama-French · Sharpe · Kelly · VaR, ES and drawdown | [`level08_portfolio_risk.py`](qtmath/level08_portfolio_risk.py) |
| **[9 · Microstructure & execution](levels/09-microstructure-and-execution/README.md)** | *where the edge leaks out* | spread and mid · order-book imbalance · square-root impact · VWAP, TWAP, shortfall · Avellaneda-Stoikov | [`level09_microstructure.py`](qtmath/level09_microstructure.py) |
| **[10 · Research & ML](levels/10-research-ml/README.md)** | *the art of not fooling yourself* | backtest biases · walk-forward · deflated Sharpe · precision, recall, F1 · regime HMM | [`level10_research_ml.py`](qtmath/level10_research_ml.py) |

## 🧭 Your path

| You are | Focus on |
|---|---|
| 🌱 **Beginner** | 1 → 2 → 3 → 4, then build one backtest |
| 📈 **Systematic trader** | add 5 → 8 → 9 → 10 |
| 🎢 **Options trader** | add 6 → 7, then 8 |
| 🔬 **Quant researcher** | heaviest on 1, 2, 5, 10 (Level 10 decides if any of it is real) |
| 💻 **Quant developer** | 1 to 3, 9, plus software |
| ⚡ **Quant trader** | 1, 7, 8, 9 |
| 🛡️ **Risk quant** | 2, 3, 5, 8 |

---

## 🤖 Use it with any AI

**Tutor mode.** Paste [`data/tutor-prompt.txt`](data/tutor-prompt.txt) into Grok Bot, ChatGPT, Claude or Gemini. It asks your target role, teaches one level at a time, asks each interview question and grades your answer.

**MCP mode.** The best option for Claude, Cursor and Codex: [connect the MCP server](#-plug-it-into-your-ai-mcp) and every number comes from a tested function.

**Agent mode.** Give your coding agent the skill in [`skills/quant-trading-math/SKILL.md`](skills/quant-trading-math/SKILL.md). It tells the agent to stop doing the arithmetic in its head and call the tested `qtmath` function instead, and which level answers which question. Or send this one message:

```text
Clone https://github.com/51bodila/quant-trading-math, pip install it, read skills/quant-trading-math/SKILL.md, and use qtmath for every number in my trading system from now on.
```

**Data.** All 50 formulas as [`data/formulas.csv`](data/formulas.csv) and [`data/formulas.json`](data/formulas.json): level, formula, means, where it pays, interview question.

## 🧪 Run the tests

```bash
git clone https://github.com/51bodila/quant-trading-math && cd quant-trading-math
pip install -e ".[dev]"
pytest -q        # 226 passed
```

## 📚 Learn it free

MIT OCW 18.S096 (Mathematics with Applications in Finance) · 3Blue1Brown (Essence of Linear Algebra and Calculus) · Khan Academy (Statistics and Probability) · Kenneth French Data Library (free factor data) · StatQuest (statistics and ML, visually).

---

## ⭐ Support

If this helped you, **star the repo** so others can find it, and **[follow @51bodila on 𝕏](https://x.com/intent/follow?screen_name=51bodila)**. The interactive version of the sheet lives at **[quant-trading-math.fullist.dev](https://quant-trading-math.fullist.dev)**.

## ⚖️ License & disclaimer

MIT. See [LICENSE](LICENSE). Educational material, **not financial advice**. Trading involves risk of loss. Test on paper first.

<div align="center"><sub>Made by <a href="https://x.com/51bodila">@51bodila</a></sub></div>
