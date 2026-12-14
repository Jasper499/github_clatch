<div align="center">

# P-Accept v3.0

### Know where your AI paper really stands — *before* you wait 6 months for reviews.

**Blind, peer-anchored acceptance probability & positioning for top AI conferences (`ICLR`, `NeurIPS`, `ICML`, `CVPR`, `ACL`) — and technically works for *any* peer-reviewed conference or journal (`ISCA`, `ASPLOS`, `MICRO`, `HPCA`, `OSDI`, `SOSP`, `CHI`, `CCS`, or any custom venue).**

[English](README.md) · [简体中文](README_CN.md) · [**Technical Report (PDF)**](docs/P_Accept_Technical_Report.pdf) · [**Example Review Report (PDF)**](examples/example_report_ICLR2025_Oral.pdf)

[![Version](https://img.shields.io/badge/version-v3.0-0f172a.svg)](pyproject.toml)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-1d4ed8.svg)](pyproject.toml)
[![License: MIT](https://img.shields.io/badge/license-MIT-0d9488.svg)](LICENSE)
[![Technical Report](https://img.shields.io/badge/Technical%20Report-v3.0%20PDF-dc2626.svg)](docs/P_Accept_Technical_Report.pdf)
[![Agent Skill](https://img.shields.io/badge/Agent%20Skill-Codex%20%C2%B7%20Claude%20%C2%B7%20Gemini%20%C2%B7%20Cursor-15803d.svg)](#1-use-directly-with-your-ai-agent-recommended)

</div>

---

![P-Accept At-a-Glance Benchmark Results](figures/hero_summary.png)

> *Full methodology, three-verifier Oracle analysis, v3.0 Stage-2 Best-Paper plateau standing, calibration theory, ablations, and multi-model benchmarks (`GPT-6.2-Sol`, `GPT-6.2-Astra`, `GPT-6.3-Astra`, `Gemini 4 Neon`) are in the **[P-Accept v3.0 Technical Report (PDF)](docs/P_Accept_Technical_Report.pdf)**.*

---

## How It Works & Why It Transfers to Any Venue

Asking an LLM to *"rate my paper 1–10"* in isolation fails because different models have wildly different harshness scales (**2+ point gaps** on identical papers), *"this is my draft"* cues trigger sycophancy or over-correction, and raw scores ignore real conference acceptance bars.

**P-Accept solves this by reframing review as a blind, peer-anchored comparison:** because your draft is ranked directly against ~10 real accepted papers from your target venue's previous year, model harshness cancels out and the relative standing naturally transfers across disciplines—even to closed-review venues with no public rejected papers, using only the venue's historical acceptance rate $\pi_v$.

![How P-Accept Works](figures/workflow_overview.png)

- **Built-In Preset Conference Catalog (Preset-First Same-Field Fetching):** Ships a compact, metadata-only catalog of **36 top conferences / 55,787 verified accepted main-track papers** (`data/presets/`: `ICLR`, `NeurIPS`, `ICML`, `COLM`, `AAAI`, `CVPR`, `ICCV`, `ECCV`, `ACL`, `EMNLP`, `KDD`, `ISCA`, `ASPLOS`, `MICRO`, `HPCA`, `DAC`, `OSDI`, `SOSP`, `SIGMOD`, `CHI`, `CCS`, `MICCAI`). Just pass your target venue and year—P-Accept **searches the preset catalog locally first** via TF-IDF (excluding self-matches and balancing Poster/Spotlight/Oral tiers), downloads the top-10 verified open-access PDFs directly (with exact-title arXiv resolution for ACM/IEEE & OpenReview papers, falling back to OpenAlex only for custom venues), and *then* locks into strict offline mode. If fewer than 10 public PDFs exist for a paywalled venue, P-Accept prints the exact closest preset paper titles & DOIs for `--refs-dir` rather than substituting off-topic papers.
- **Zero-Leak Blinding & Cohort Equalization:** Cryptographically shuffles candidate and peers into identical opaque slots (`Paper_01..Paper_N`, `doc_01..doc_N/page_m*.jpg`) and automatically equalizes text length & visual page-montage counts to match the target venue's format (so a 13-page draft never gets 2× more text than 6-page DAC/ASP-DAC peers).
- **Independent Aspects, Bidirectional Duels & Fast Caching:** Ranks all 6 aspects (`novelty`, `methodology`, `experiments`, `clarity`, `veto_resistance`, `overall`) via **KV-cached Read-Then-Fork independent calls** (preventing LLM cross-aspect "balancing" without 6× prefill cost), runs parallel **bidirectional `A/B + B/A` swapped Advocate vs. Skeptic duels** (exact zero position bias), and caches unchanged peer dossiers by SHA-256 content hash (`~/.cache/p-accept/eval_cache.jsonl`) for ~60–90s re-runs after draft edits.
- **Automatic Stage-2 Top-Tier (Best Paper + Oral / Nominees) Standing:** Whenever Stage 1 yields **Accept** or **Strong Accept**, P-Accept informs you that your draft has a strong chance of acceptance and automatically runs the same parallel blind cohort protocol against **10 disjoint top-tier peers** (**3 verified official Best / Outstanding / Honorable Mention papers + 7 same-field Oral/Spotlight peers** on AI venues, or **official Best Papers & Best Paper Nominees topped up from nearest sister venues** on architecture/systems venues like `ISCA`, `MICRO`, `ASPLOS`, `HPCA`, `OSDI`, `SOSP`) with a stronger prior-year bar-inflation penalty—measuring your **Accepted Score** *within* accepted papers without recalibrating or altering Stage 1's headline $P(\text{Accept})$ (pass `--oral-awards` to adjust Best-Paper slots, `--no-oral` to skip, or `--oral-refs-dir` for a custom local folder).
- **Strict Anti-Shortcut Protocol Lock:** Enforces the full Standard Protocol in code (`K >= 10` unique valid same-field peers, `M >= 3` permutations, vision ON, independent aspect forks ON, bidirectional `A/B + B/A` pairwise ON)—refusing silent degradation by AI agents without explicit user permission (`--allow-nonstandard-protocol`) and stamping a tamper-visible **Protocol Compliance Receipt** onto Page 1 of every report.
- **Evaluator Sanity Check & Peer-Tier Alignment:** Enforces pre-flight model capability gating and runtime reference-tier auditing (`src/p_accept/sanity.py`) while keeping Stage 1's reference sampling distribution intact. Before Stage A, pre-flight validation blocks known lightweight, distilled, or `<30B` models (`*-mini`, `*-nano`, `*-flash`, `*-haiku`, `*-lite`, `*-distill`), reserving overrides for explicit `--allow-weak-model "<reason>"`, while opaque or uncatalogued specs proceed as `unverified`. Right after Stage B blind ranking and before Stage C, runtime scoring across available `Award > Oral > Spotlight > Poster/Main` peer pairs computes concordance ($C_{\text{tier}}$), Somers' $D$, a permutation $p$-value, and a venue-noise Gaussian expectation: concordance `<35%` ($\ge 6$ pairs) halts before Stage C, `<55%` raises a warning banner, and single-tier pools report `insufficient_tiers` (`UNVERIFIED`).
- **Supports Any Venue:** Works out of the box for **19 built-in conferences** (`configs/venues.yaml`: `ICLR`, `NeurIPS`, `ICML`, `CVPR`, `ACL`, `ISCA`, `ASPLOS`, `MICRO`, `HPCA`, `DAC`, `ASP-DAC`, `DATE`, `ICCAD`, `OSDI`, `SOSP`, `SIGMOD`, `CHI`, `CCS`, `MICCAI`) and **any custom conference or journal** (`--accept-rate 0.25`), with forward-year recency-drift correction and forensic veto-consistency guards.

---

## What Your Agent Returns (Editorial Two-Part PDF Review Report — EN & 中文)

Just ask your AI agent to evaluate your manuscript PDF. P-Accept automatically outputs a clean, publication-grade two-part **PDF Review Report** (**Part I: Review Card** featuring a **unified Stage 1 + Stage 2 Positioning S-Curve** (`Paper Quality → P(Accept)`, showing Below Bar → steep Borderline → saturated Top-Tier Plateau against **3 Best/Award + 7 Oral/Spotlight** peers with a prior-year recency penalty) paired side-by-side with a **6-Axis Hexagonal Peer Profile**; and **Part II: Review Feedback**, supporting both English `--lang en` and Simplified Chinese `--lang zh`, alongside `.md` and `.json`):

![P-Accept Editorial PDF Review Report Preview](figures/report_pdf_preview.png)

| Positioning Tier | What It Means for Your Submission |
| :--- | :--- |
| **Strong Accept** | Well above accepted peers **and**, when Stage 2 is scored, Stage 2 Accepted Score **> 50%** — competitive for Oral / Spotlight / Best Paper *(if Stage 2 is unavailable, disabled or failed, the Stage 1 label is kept and the report shows the Stage 2 status in place of a score)* |
| **Accept** | Comfortably above the target venue's typical acceptance bar *(also caps Stage 1 Strong Accept drafts whose Stage 2 score is ≤ 50%)* |
| **Borderline Accept** | Right around the cutoff — reviewer assignment and rebuttal matter heavily |
| **Borderline Reject** | Below accepted peer median — targeted revisions recommended before submitting |
| **Reject** | Substantially below accepted peers — major technical or empirical rework needed |

*Inspect real v3.0 generated PDF & Markdown reports: **[ICLR 2025 Oral (`Kinetix` — Strong Accept, 91.3% · Stage 2 Accepted Score 70% PDF)](examples/example_report_ICLR2025_Oral.pdf)** ([中文 PDF](examples/example_report_ICLR2025_Oral_zh.pdf) · [MD](examples/example_report_ICLR2025_Oral.md)) · **[NeurIPS 2026 Best Paper (`Scale-Sensitive Shattering` — Strong Accept, 95.5% · Stage 2 Accepted Score 96% PDF)](examples/example_report_Scale_Sensitive_Shattering_ICLR2027.pdf)** ([MD](examples/example_report_Scale_Sensitive_Shattering_ICLR2027.md)) · **[Language Modeling (`Context Language Models / CLM`, ICLR 2027 — Strong Accept, 86.9% · Stage 2 Accepted Score 56% PDF)](examples/example_report_CLM_ICLR2027.pdf)** ([MD](examples/example_report_CLM_ICLR2027.md)) · **[Cross-Domain Architecture (`RPU` vs. ISCA — Borderline Reject, 17.7% PDF)](examples/example_report_RPU_vs_ISCA2025.pdf)** ([MD](examples/example_report_RPU_vs_ISCA2025.md)).*

---

## Get Started in 30 Seconds

```bash
git clone https://github.com/mikutyan4/P-Accept.git && cd P-Accept
uv venv && uv pip install -e ".[dev]" && source .venv/bin/activate
# Or with pip: python -m venv .venv && source .venv/bin/activate && pip install -e ".[dev]"
```

### 1. Use Directly with Your AI Agent *(Recommended)*

Install P-Accept as a native **Agent Skill** across Codex, Claude Code, Gemini/Antigravity, and Cursor in one command—then just ask your agent to review your paper:

```bash
p-accept install-skill --agent all
# Or directly: ./scripts/install_skill.sh all
```

| AI Agent | Just Ask |
| :--- | :--- |
| **Codex CLI** | *"Use P-Accept to evaluate my draft paper for ICLR 2027."* |
| **Claude Code** | *"Run a blind P-Accept review on `draft.pdf` for NeurIPS 2026."* |
| **Gemini CLI / Antigravity** | *"Benchmark `paper.pdf` for ICML 2026 with P-Accept and list what to fix."* |
| **Cursor** | *"Use the P-Accept workflow to evaluate my manuscript for CVPR 2026."* |

### 2. One-Command CLI or Guided Wizard

```bash
# Interactive step-by-step wizard (no flags to remember)
p-accept wizard

# Browse all 36 bundled preset conferences (55,787 verified accepted papers) or preview same-field peers first:
p-accept presets
p-accept search-peers --candidate ./my_draft.pdf --venue ICLR --year 2027 --top 15

# Or 1-command automatic CLI (searches presets first -> fetches 10 same-field prior-year peers -> runs offline -> outputs .pdf + .md + .json!):
p-accept evaluate --candidate ./my_draft.pdf --venue ICLR --year 2027 --out ./p_accept_report.pdf

# Any other venue or custom conference (supply historical acceptance rate pi_v):
p-accept evaluate --candidate ./my_draft.pdf --venue CHI --year 2026 --accept-rate 0.25 --out ./report.pdf

# Optional: use your own local folder of accepted PDFs (for paywalled venues) or 2-model ensemble:
p-accept evaluate --candidate ./my_draft.pdf --refs-dir ./refs_ISCA_2025 --venue ISCA --year 2026 \
  --model codex:gpt-6.2-sol --ensemble-model codex:gpt-6.2-astra --out ./report.pdf

# Re-render any existing JSON evaluation into an English or Chinese PDF anytime:
p-accept render-pdf ./report.json --lang en --out ./report.pdf
p-accept render-pdf ./report.json --lang zh --out ./report_zh.pdf
```

**Recommended Evaluator Models:** **GPT 6.3 Astra**, **GPT 6.2 Sol**, **Gemini 4 Neon**, **Gemini 4 Carbon**, **Opus 5.5**, and **Fable 5.2**. Known lightweight, distilled, or `<30B` local models (`mini`, `nano`, `flash`, `haiku`, `lite`, `distill`) are blocked pre-flight and require explicit authorization via `--allow-weak-model "<reason>"`.

By default, **`--model auto`** uses isolated host subagents when it detects Claude Code, Gemini CLI, Antigravity or Cursor. If your host hides its session markers, pass `--model host` or set `P_ACCEPT_HOST_MODEL` to the host model name. Otherwise auto tries Codex, API keys, Claude CLI and Ollama, then falls back to host subagents.

An explicit `--model` (`host:*`, `codex:*`, `openai:*`, `gemini:*`, `claude:*`, `deepseek:*` or `ollama:*`) takes precedence and may use that provider's quota. **Codex CLI** evaluations ignore your personal Codex config and default to `medium` reasoning. To change the level, pass a value your model supports, such as `--codex-reasoning-effort high`.

---

## Contributing

Contributions are welcome—especially bug fixes, new venue configurations in `configs/venues.yaml`, preset catalog updates, evaluator adapters, and calibration benchmarks. Please read [`CONTRIBUTING.md`](CONTRIBUTING.md) for our **Issue-First Policy**, **Fork & Local Dev Workflow**, **Blinding & Copyright Hygiene**, and **Pre-PR Verification Checklist** before opening a Pull Request.

---

## Documentation & License

| Resource | Description |
| :--- | :--- |
| **[Technical Report (PDF)](docs/P_Accept_Technical_Report.pdf)** | Full 16-page technical report: three-verifier Oracle analysis, theory, ablations & 3-model results |
| [`RESULTS.md`](RESULTS.md) | Complete numerical benchmark tables & 95% confidence intervals |
| [`main_idea.md`](main_idea.md) | Motivation & vision toward calibrated AI-for-Science verification |
| [`DATA_SOURCES.md`](DATA_SOURCES.md) | Public OpenReview & proceedings dataset reconstruction guide |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | Issue-first policy, dev workflow, blinding/copyright standards & pre-PR checklist |

Released under the **MIT License** ([`LICENSE`](LICENSE)). Copyrighted paper texts are never redistributed.
