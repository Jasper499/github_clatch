# pretrain-index

**Live:** [https://pretrain-index.pages.dev](https://pretrain-index.pages.dev) · **Scalar API Docs:** [/docs/](https://pretrain-index.pages.dev/docs/) · **Remote MCP:** `https://pretrain-index.pages.dev/mcp` · **HF Dataset:** [Sudhendra/pretrain-index](https://huggingface.co/datasets/Sudhendra/pretrain-index) · **Codeberg Mirror:** [Sudhendra/pretrain-index](https://codeberg.org/Sudhendra/pretrain-index) · **Agent Playbook:** [/AGENTS.md](https://pretrain-index.pages.dev/AGENTS.md)

A Markdown-first, agent-optimized index and lite-graph of foundation model pre-training techniques—from classic foundations to bleeding-edge methods and practitioner lore, across all **8 pillars (27 categories)**, **9 modalities** (text, vision, audio, video, native multimodal, world models, robotics/VLA, bio/scientific), and **all scale regimes** (`<500M` speedruns to `100B+` frontier runs).

## Corpus Snapshot

- **354** primary-source pre-training technique specs (clean-room prose, code-vs-paper gotchas, knobs, 100-step smoke tests, **749** cited observations)
- **1,450** typed lite-graph edges (`949 synergizes_with`, `276 evolved_from`, `137 requires`, `88 conflicts_with`) — `0` isolated nodes, `0` chronology inversions, `0` asymmetric conflicts
- **24** frontier lab folders (`labs/<lab-id>/README.md` + **13** modular model sub-dossiers) tracking accelerator fleets (NVIDIA H100/H200/H800/GB200/GB300/Vera Rubin, Google TPU v4–v7 Ironwood & TPU 8t/8i, AWS Trainium1/2/3, AMD MI250X/MI300X, Microsoft Maia 200), interconnect topologies (InfiniBand, RoCEv2/MetaRoCE/Spectrum-X/HPN 7.0, 3D Torus ICI & Virgo DCN, NeuronLink-v2–v4, Slingshot), failure ops, and lab-specific pre-training alchemy through Dec 2026 across Google DeepMind, Anthropic, OpenAI, NVIDIA, Meta FAIR/MSL, DeepSeek, Moonshot Kimi, Hugging Face, Mistral, Zhipu GLM, MiniMax, Alibaba Qwen, xAI/SpaceXSI, ByteDance Seed, AllenAI OLMo, Apple, Microsoft, Cohere, Swiss AI, AWS, IBM, TII, Databricks, and Open Speedruns
- **39** end-to-end composed milestone recipes (2017 Transformer & BERT through GPT-3, Chinchilla, PaLM, Llama 3/4, DeepSeek-V3/V3.2/V4, Qwen 3, Kimi K2/K3, Gemma 3/4, MiniMax-01/M2, GLM-4.5/5, Apertus, Nemotron-H/3, OLMo 2/3, SmolLM 3, modded-nanogpt 2026, SD3/Flux, Wan 2.1, HunyuanVideo, LTX-2, SolarWM, V-JEPA 2, DINOv3, Moshi, π0 VLA, ESM3, AlphaFold 3, Evo 2)
- **14** symptom-driven triage & engineering playbooks
- **17** active frontier open problems & expired-bottleneck hypotheses
- **1,104** live-verified canonicalized primary sources (`npm run verify:sources`, browseable in [SOURCES.md](SOURCES.md) or `/api/v1/sources`)

## Sources, Methodology & Attribution

Transparency about where information comes from and how reliable each claim is sits at the core of `pretrain-index`:

- **Primary sources only:** Every technique (`354/354`), frontier lab dossier (`24/24`), and composed recipe cites verifiable, publicly accessible literature — peer-reviewed papers (`doi.org`, PMLR, USENIX), arXiv preprints and frontier technical reports (`arxiv.org`), and public open-source training codebases/logs (`github.com`, e.g., `KellerJordan/modded-nanogpt`, `karpathy/nanochat`, `ArcInstitute/evo2`, OLMo, DeepSeek, Meta, NVIDIA, Google DeepMind, Moonshot/Kimi, Physical Intelligence, Kyutai, Thinking Machines). See the complete auto-generated bibliography in [SOURCES.md](SOURCES.md) or browse interactively at [pretrain-index.pages.dev/#sources](https://pretrain-index.pages.dev/#sources).
- **Schema-enforced provenance:** Every empirical metric in `observations[]` is validated by [src/schema.ts](src/schema.ts) to require a valid `source_url` and a specific `locator` (`Table`, `Section`, `Fig.`, or `PR`).
- **Honest epistemic tiers (`T1`–`T5`):** Claims are explicitly separated into replicated controlled ablations (`T1`), single controlled ablations (`T2`), unablated frontier production adoption (`T3`), practitioner lore (`T4`), and untested hypotheses (`T5`) so tribal knowledge is never disguised as controlled proof.
- **How the initial corpus was compiled:** The v0.1 corpus was authored as clean-room original synthesis (CC0 1.0) using AI-assisted literature research grounded in primary sources, with zero copy-pasted paper text, zero NDA/proprietary material, and independent minimal pseudocode. Like any living technical reference, errors or stale verdicts can happen — if you spot a broken link, misattributed metric, or outdated scaling claim, please open a [Citation Audit issue](.github/ISSUE_TEMPLATE/broken-citation.md) or submit a PR.
- **Inspiration & credits:** Inspired in part by [lxe/inference-optimization](https://github.com/lxe/inference-optimization) for the agent-first knowledge-base format. All scientific credit belongs to the researchers and open-source engineers behind the cited papers, technical reports, and repositories listed in [SOURCES.md](SOURCES.md).

## What Makes It Different

- **Scale-regime explicit:** Every observation tracks parameter count, token horizon, and whether gains scale up or invert between `<500M` speedruns and `100B+` frontier runs.
- **5 optimization axes:** Separates sample efficiency, compute (IsoFLOP) efficiency, systems throughput/MFU, training stability, and downstream/inference coupling.
- **Typed lite-graph (zero graph-DB ops):** Four optional YAML edge lists (`requires`, `synergizes_with`, `conflicts_with`, `evolved_from`) compile into a SQLite edge table + `graph.json` for sub-millisecond stack conflict checks and historical lineage tracing.
- **Honest epistemic tiers (`T1`–`T5`):** Separates replicated ablations from frontier production adoptions, practitioner lore, and untested hypotheses.
- **Agent-native speed:** Static `/api/v1/manifest.json`, `/api/v1/index.jsonl`, `/api/v1/graph.json`, `/llms.txt`, `/AGENTS.md`, SQLite FTS5 REST API, interactive **Scalar OpenAPI 3.1 docs** at `/docs/`, a local CLI, and a **Model Context Protocol (MCP)** server over both `stdio` and Streamable HTTP (`/mcp`).

## Quickstart

Requires **Node.js 22.12+** (uses built-in `node:sqlite`, zero native builds).

```sh
npm install
npm run check        # validate schema + lite-graph + compile SQLite FTS5 & static artifacts
npm test             # run validation, SQLite/Worker parity, HTTP API, and MCP test suite
npm run verify:sources # live arXiv API title match + HTTP/DOI Handle verification across all canonical sources
npm start            # serves workbench UI, REST API, Scalar docs, and /mcp at http://127.0.0.1:4174
```

### Local Agent CLI

```sh
npm run cli -- search "logit explosion" --scale frontier
npm run cli -- search "rectified flow" --modality robotics-action
npm run cli -- diagnose loss-spike
npm run cli -- check-stack muon-optimizer qk-norm fp8-blockwise-training
npm run cli -- lineage qk-norm
npm run cli -- diff-recipes llama-3-stack deepseek-v3-stack
npm run cli -- labs --accelerator TPU
npm run cli -- lab deepseek
```

### MCP Server (`stdio` & Remote Streamable HTTP)

Exposes **13 read-only tools** (`get_manifest`, `search_techniques`, `get_technique`, `check_stack`, `trace_lineage`, `diagnose_symptom`, `list_recipes`, `get_recipe`, `diff_recipes`, `list_playbooks`, `list_open_problems`, `list_labs`, `get_lab`) and **3 resources** (`manifest`, `agents-playbook`, `lite-graph`).

- **Local stdio:**
  ```json
  {
    "mcpServers": {
      "pretrain-index": {
        "command": "npm",
        "args": ["--prefix", "/path/to/pretrain-index", "run", "--silent", "mcp"]
      }
    }
  }
  ```
- **Remote Streamable HTTP:** Connect any MCP client directly to `https://pretrain-index.pages.dev/mcp` (or `http://127.0.0.1:4174/mcp` locally).

### HTTP API & Scalar Docs

- Workbench UI: `https://pretrain-index.pages.dev/`
- Scalar API Reference: `https://pretrain-index.pages.dev/docs/`
- Streamable HTTP MCP: `https://pretrain-index.pages.dev/mcp`
- Agent Playbook: `https://pretrain-index.pages.dev/AGENTS.md`
- Compact Index (JSONL): `https://pretrain-index.pages.dev/api/v1/index.jsonl`
- Lite-Graph JSON: `https://pretrain-index.pages.dev/api/v1/graph.json`

### Deploy to Cloudflare Pages / Workers

`pretrain-index` compiles into a single self-contained edge bundle (~506 KB gzipped) with zero external database latency:

```sh
npm run build:worker   # builds corpus + Cloudflare Vite edge bundle
npm run deploy:pages   # deploys UI, REST API, Scalar /docs/, and /mcp to pretrain-index.pages.dev
```

## Repository Layout

- `taxonomy.yaml` — Canonical pillars, categories, modalities, scale regimes, axes, evidence tiers, symptoms, and edge relations.
- `techniques/<category>/<id>.md` — Canonical technique entries (Markdown + YAML frontmatter).
- `recipes/<id>.md` — End-to-end composed pre-training stacks across eras, scales, and modalities.
- `labs/<lab-id>/README.md` (+ optional `models/*.md`, `hardware.md`, `ops.md`) — Per-lab folders tracking hardware fleets, interconnect topologies, model-specific pre-training breakdowns, failure ops, and disclosure boundaries.
- `playbooks/<id>.md` — Symptom-driven diagnostic trees and hill-climbing workflows.
- `open-problems/<id>.md` — Active bottlenecks, expired assumptions, and candidate hypotheses.
- `SOURCES.md` — Auto-generated bibliography of all canonical primary sources (`npm run generate:sources`).
- `templates/` — Copy-paste templates for low-friction PRs.
- `src/` — Zero-bloat TypeScript validator, SQLite FTS5 + in-memory Worker compiler, Hono + Scalar API, MCP server, and CLI.
- `web/` — Zero-framework vanilla HTML/CSS/JS workbench.
- `tests/` — Automated `node:test` suite verifying schema, graph invariants, store parity, REST API, and MCP tools.

## License

Original prose, schemas, and code are dedicated to the public domain under [CC0 1.0 Universal](LICENSE). Cited papers, repositories, and external material remain under their respective licenses.
