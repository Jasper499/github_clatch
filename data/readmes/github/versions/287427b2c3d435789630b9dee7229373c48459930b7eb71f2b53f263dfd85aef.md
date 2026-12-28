<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.png">
    <img src="docs/logo-light.png" alt="Inferrax" width="360">
  </picture>
</p>

# Inferrax

Native Rust and Metal inference engine and OpenAI/Anthropic server for Apple Silicon. Reads MLX SafeTensors, pre-packed `.rax` checkpoints, and Hugging Face repos directly with no Python, MLX runtime, or `llama.cpp` dependency, and runs 95B-A7B MoE checkpoints in ~23 GiB of unified memory with zero macOS swap.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/speedup-dark.gif">
    <img src="docs/speedup-light.gif" alt="Benchmark comparison on Apple M5 Max comparing Inferrax against Apple MLX across Qwen4-35B-A3B, Mistral 5 95B-A7B throughput, peak memory footprint, and on-load quantization." width="740">
  </picture>
  <br><sub>Apple M5 Max (40-core GPU, 64 GiB, macOS 27.3, Metal 4.1). Short-prompt greedy decoding (128 output tokens), Mach <code>phys_footprint</code> peak memory. Full methodology, long-context sweeps (4K to 120K), and reproduction scripts are in <a href="BENCHMARKS.md">BENCHMARKS.md</a>.</sub>
</p>

> [!NOTE]
> Apple Silicon macOS only, inference-only. Developed and benchmarked on Apple M5 Max/Pro (Metal 4.1 NAX `tensor_ops::matmul2d`). Metal 4.0 and Metal 3.2 fallback paths (`simdgroup_matrix` batched prefill and resident GPU MoE) are tested locally via `EMLX_METAL_VERSION` and community M2 Pro reports (Issue #5); M1-M4 hardware coverage is still being hardened.

## Quick start

```bash
cargo build --release --locked

# Direct Hugging Face pull + unified serve + Ollama-style agent launcher
./target/release/inferrax --model erfanzar/Qwen4-rax --harness xerxes --cc 4 --max-model-len 131k --quant mxfp4
./target/release/inferrax launch claude   --model lmstudio-community/Qwen4-35B-A3B-MLX-4bit --max-model-len 131k --kv-cache int8
./target/release/inferrax launch codex    --model lmstudio-community/Qwen4-35B-A3B-MLX-4bit --max-model-len 131k --kv-cache int8
./target/release/inferrax launch hermes   --model lmstudio-community/Inkling-2-Mini-MLX-4bit --max-model-len 131k
./target/release/inferrax launch opencode --model ./local-model -- --continue

# Pack any local dir or HF repo into a zero-requant .rax checkpoint (single file or sharded) and push to HF Hub
./target/release/inferrax pack  /path/to/model --out ./model-mxfp4.rax --quant mxfp4
./target/release/inferrax inspect ./model-mxfp4.rax --verify
./target/release/inferrax push  ./model-mxfp4.rax your-org/model-rax --private

# Run a 95B-A7B MoE (46.55 GiB on disk) in ~23 GiB RAM on a 32-36 GiB Mac
./target/release/inferrax serve --model /path/to/Mistral-Large-5-95B-A7B \
  --quant mxfp4 --expert-cap 19g --max-model-len 131k --cc 4 --port 8085

# Serve Qwen4-35B-A3B with MXFP4 DFlash2 speculative decoding + INT8 KV cache (up to 321 tok/s)
./target/release/inferrax serve --model /path/to/lmstudio-community/Qwen4-35B-A3B-MLX-4bit \
  --draft /path/to/RadixArk/Qwen4-35B-A3B-Dflash2 --draft-format mxfp4 --kv-cache int8 --cc 4 --port 8080

# Serve Inkling-2-Mini with branching-tree DFlash2 (up to 207 tok/s, 100% bit-exact parity)
# or native 8-token DSpark/MTP (0.43 s cold boot, up to 148 tok/s via --draft /path/to/mtp.safetensors)
./target/release/inferrax serve --model /path/to/lmstudio-community/Inkling-2-Mini-MLX-4bit \
  --draft /path/to/incoai/Inkling-2-Mini-DFlash2 --draft-format mxfp8 --expert-cap 16g --port 8080

# Serve a dense BF16 checkpoint quantized on load to int8-row or nvfp4
./target/release/inferrax serve --model mlx-community/Qwen3.5-9B-MLX-bf16 --quant nvfp4 --port 8080
```

Or connect any client manually to a running server (`--config-only` writes the harness config without spawning the CLI):

```bash
ANTHROPIC_BASE_URL=http://127.0.0.1:8085 ANTHROPIC_AUTH_TOKEN=inferrax ANTHROPIC_API_KEY="" claude --model Qwen4-35B-A3B
```

### `.rax` checkpoints, Hugging Face Hub & agent harnesses

- **`.rax` pre-packed format (`pack` / `convert` / `inspect --verify`)**: stores 256-byte-aligned pre-quantized tensors (`mxfp4`, `mxfp8`, `nvfp4`, `int4`, `int8`, `bf16`, `fp16`) alongside embedded `config.json`, `tokenizer.json`, `preprocessor_config.json`, and `hadamard.json` with SHA-256 header/payload/tensor checksums. Vision towers (`visual.*`), routers, norms, and `lm_head` (under 4-bit) automatically stay native precision unless `--quant-lm-head` is passed.
- **Native Hugging Face Hub read/write (`--model org/repo[@rev][:subpath]`, `push`)**: pure-Rust TLS client (no Python `huggingface_hub` dependency) with HF-standard `~/.cache/huggingface/hub` reuse, HTTP `Range` resume, `--offline` mode, cross-origin auth-header stripping, and LFS/multipart `push` (`HF_TOKEN` or `~/.cache/huggingface/token`).
- **Ollama-style agent launchers (`launch <harness>` or `--harness <name>`)**: supports **`xerxes`**, **`hermes`**, **`claude`**, **`codex`**, and **`opencode`**. Fast-fails if the CLI binary isn't installed, picks an ephemeral auto-port to avoid collisions, merges each agent's native config non-destructively (JSONC-safe for OpenCode, comment/doc-marker-safe for Hermes YAML), serves in the background, forwards `-- <args...>` verbatim, and shuts down cleanly with a session debrief on exit.

### Vision input (Qwen4 and Qwen3.5 VLMs)

Checkpoints that include a float vision tower (such as `Qwen4-35B-A3B-MLX-4bit` and `Qwen3.5-9B-MLX-bf16`) automatically enable native image encoding via Apple `ImageIO`/`CoreGraphics` (PNG, JPEG, WebP, HEIC, GIF, BMP, TIFF), a single-command-buffer Metal ViT encoder, and 3D interleaved MRoPE:

- **OpenAI** (`/v1/chat/completions`): `image_url` blocks with base64 `data:` URLs or local `file://` paths (remote HTTP URLs are not fetched).
- **Anthropic** (`/v1/messages`, `/v1/messages/count_tokens`): base64 `image` content blocks.
- Multi-turn image chats stay prefix-cached using hash-keyed multimodal prefix matching and a bounded LRU vision feature cache. Text-only checkpoints keep deterministic placeholders for image blocks.

---

## How bounded selective MoE residency works

Full-model loading on a 95B-A7B MoE checkpoint (`46.55 GiB` on disk, 512 routed experts per layer) takes **42.6 GiB** in Apple MLX, overflowing 32-36 GiB Macs and adding **+5.2 GiB** of swap even on a 64 GiB M5 Max. Each token only activates 10 of 512 experts (`1.95%`), and interactive sessions reuse a skewed working set.

1. **Zero eager expert loads**: SafeTensors shards are memory-mapped read-only. Shared weights default to `--quant native` (unmodified checkpoint weights) and can optionally be requantized on load (`--quant int8-row`, `mxfp8`, `nvfp4`, `mxfp4`, `int4-row`).
2. **Route-only prefill with overlapped I/O**: a ~0.8 ms Metal router dispatch selects the exact `top_k` expert IDs, launching multi-threaded storage reads for missing experts while GPU attention and shared FFNs execute in parallel.
3. **Hard-bounded SLRU GPU slab pool**: hot routed experts stay pinned in fixed-size Metal slabs; one-off prefill scans evict cleanly without touching macOS swap (`0 B` swap across all tested budgets and context lengths up to 120K).
4. **Fused Metal 4.1 NAX + verified speculation**: `quant_nax_hyb_128x64` prefill, 4-row SIMD `quant_simt_q512` decode, and target-verified DFlash2 or native MTP speculation with deferred state rollback.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/pipeline-dark.png">
    <img src="docs/pipeline-light.png" alt="Inferrax execution pipeline from read-only SafeTensors mmap through route-only prefill, bounded SLRU GPU slab residency, and fused Metal 4.1 NAX + DFlash2/MTP speculative verification." width="880">
  </picture>
</p>

### 95B-A7B MoE memory profile (~23 GiB on 32-36 GiB Macs)

With `--quant mxfp4 --expert-cache-mib 19456`, total peak `phys_footprint` stays at **23.19 GiB** (`2.27 GiB` shared + `19.00 GiB` SLRU slabs + `1.92 GiB` FP16 KV/GDP/arenas). Tighter caps trade throughput smoothly instead of OOMing or swapping (`16 GiB` cap: `20.3 GiB` peak @ `52.8 tok/s`; `12 GiB` cap: `16.1 GiB` peak @ `25.5 tok/s`).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/memory-dark.png">
    <img src="docs/memory-light.png" alt="Peak physical memory comparison for Mistral 5 95B-A7B showing Apple MLX at 42.6 GiB vs Inferrax bounded SLRU profiles from 16.1 GiB to 25.0 GiB against the 36 GiB M5 Pro GPU ceiling." width="840">
  </picture>
</p>

---

## CLI and telemetry HUD

`inferrax serve` includes an OpenAI + Anthropic HTTP/SSE server (`/v1/chat/completions`, `/v1/responses`, `/v1/completions`, `/v1/messages`, `/v1/messages/count_tokens`, `/v1/models`, `/v1/harness`, `/props`, `/health`), streaming thinking and tool-call parsers (Qwen4/Qwen3.5 XML, Inkling-2 native, Mistral JSON), rolling multi-checkpoint prefix caching, and a live Braille telemetry HUD (`--plain` for scrolling logs):

<p align="center">
  <img src="docs/hud-dark.gif" alt="Animated preview of inferrax serve live terminal telemetry deck showing throughput waveform, unified memory chart, subsystem gauges, and live streaming requests." width="820">
</p>

```bash
./target/release/inferrax launch xerxes --model org/repo --max-model-len 131k   # Serve + launch agent CLI
./target/release/inferrax pack   ./model --out ./model-mxfp4.rax --quant mxfp4  # Pack pre-quantized .rax
./target/release/inferrax push   ./model-mxfp4.rax org/model-rax --private      # Publish to HF Hub (LFS)
./target/release/inferrax inspect ./model-mxfp4.rax --verify                    # Scan + SHA-256 verify
./target/release/inferrax chat   --model /path/to/model --thinking high         # Interactive chat + /stats HUD
./target/release/inferrax generate /path/to/model "Hello" 32                    # Direct greedy generation
./target/release/inferrax bench                                                 # Verified resident Metal MoE microbenchmark
```

---

## Benchmarks

Measured on an **Apple M5 Max** (40-core GPU, 18-core CPU, 64 GiB unified memory, macOS 27.3, Metal 4.1), release builds, greedy decoding, Mach `phys_footprint` peak memory. Compares **`inferrax v0.1.1`**, `inferrax v0.1.0`, **`mlx-rs`** (`OminiX-MLX`), **Apple MLX** (`mlx 0.32.5` / `omlx 0.8.8`), and **LM Studio** (`Splash 1.8.0` / `oMLX 0.12.0`). Full details, 4×16K concurrent shared-prefix numbers, 8-bit reference KLD, and reproduction commands are in **[BENCHMARKS.md](BENCHMARKS.md)** and [`benchmarks/compare.py`](benchmarks/compare.py).

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/bench-qwen4-dark.png">
    <img src="docs/bench-qwen4-light.png" alt="Qwen4-35B-A3B benchmark comparison across Inferrax v0.1.1 (INT8 KV and FP16 KV + DFlash2), LM Studio Splash, Inferrax v0.1.0, Apple MLX, and mlx-rs." width="860">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/bench-qwen4-caps-dark.png">
    <img src="docs/bench-qwen4-caps-light.png" alt="Qwen4-35B-A3B bounded 4 GB and 8 GB expert cap benchmark showing 31-32 / 47-49 tok/s decode and 2.5 s 9.8K TTFT with 0 B swap." width="860">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/bench-inkling2-dark.png">
    <img src="docs/bench-inkling2-light.png" alt="Inkling-2-Mini benchmark comparison across Inferrax v0.1.1 + DFlash2 (FP16 and INT8 KV), Inferrax + DSpark, LM Studio oMLX 0.12.0, and Apple MLX mlx_vlm." width="860">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/bench-mistral5-dark.png">
    <img src="docs/bench-mistral5-light.png" alt="Mistral 5 95B-A7B bounded residency benchmark comparison across Inferrax v0.1.1, Apple MLX, and LM Studio." width="860">
  </picture>
</p>

### Short-prompt decode (41-token coding / 54-token chat, 128 output tokens)

**Qwen4-35B-A3B** (`lmstudio-community/Qwen4-35B-A3B-MLX-4bit`, 4-bit MoE, 35B total / 3B active):

| Engine & Mode | Coding Decode | Coding TTFT | Chat Decode | Chat TTFT | Peak Phys Footprint |
| --- | ---: | ---: | ---: | ---: | ---: |
| `mlx-rs` (`OminiX-MLX`, SSD PLE) | 77.1 tok/s | 259.9 ms | 76.7 tok/s | 225.1 ms | 19.80 GiB |
| Apple MLX (`mlx 0.32.5`, full load) | 81.5 tok/s | 55.4 ms | 84.9 tok/s | 65.4 ms | 19.72 GiB |
| **inferrax** (ordinary greedy) | **182.8 tok/s** *(2.24×)* | 71.0 ms | **181.1 tok/s** *(2.13×)* | 88.2 ms | **11.0-12.5 GiB** |
| LM Studio (`Splash 1.8.0` + DFlash2) | 258.4 tok/s | - | - | - | 22.52 GiB *(16.7-24.6s load)* |
| **inferrax `v0.1.1` + DFlash2** (`mxfp4`, FP16 KV) | **264.0-288.0 tok/s** *(up to 3.53×)* | 74-84 ms | **227.5 tok/s** *(v0.1.0 idle)* | 92.7 ms | **12.5-13.0 GiB** *(0.22s load)* |
| **inferrax `v0.1.1` + DFlash2** (`--kv-cache int8`) | **320.6 tok/s** *(3.93× MLX / 1.24× LMS)* | 92.0 ms | **176.7 tok/s** | 114.9 ms | **19.0 GiB** *(10.6s 61K TTFT)* |

**Inkling-2-Mini** (`lmstudio-community/Inkling-2-Mini-MLX-4bit`, 17.3 GiB looped 48-visit MoE, mixed NVFP4 + MXFP8; `0.00235` FP16 / `0.00548` INT8 KLD, **`100.0%` Top-1** on both, `100%` Top-5 vs `mlx_vlm`; **100% bit-exact greedy parity** across ordinary, DSpark, and branching-tree DFlash2):

| Engine & Mode | Short Code (128 / 512 tok) | 4K Decode (TTFT) | 16K Decode (TTFT) | Peak Memory (Short / 16K) | Swap |
| --- | ---: | ---: | ---: | ---: | ---: |
| Apple MLX (`mlx_vlm 0.8.3`, full load) | 43.5 tok/s / — | 40.6 tok/s (3.39 s) | 39.1 tok/s (11.51 s) | 17.0 / **46.0 GiB** | 0 B |
| LM Studio (`oMLX 0.12.0`, `15.4 s` load) | 57.8 tok/s / — | 46.2 tok/s (9.11 s) | 52.1 tok/s (21.16 s) | 17.0 / 19.0 GiB | 0 B |
| **inferrax `v0.1.1`** (ordinary, FP16 KV, 16 GiB cap) | 75.2 / 73.6 tok/s | 73.2 tok/s (**1.23 s**) | 67.8 tok/s (**5.12 s**) | **16.0 / 17.0 GiB** | **0 B** |
| **inferrax `v0.1.1` + DSpark** (`FP16 KV`, `0.43 s` load) | **144.7 / 148.1 tok/s** *(3.3× MLX)* | 124.2 tok/s (**1.30 s**) | 118.4 tok/s (**5.55 s**) | **16.0 / 18.0 GiB** | **0 B** |
| **inferrax `v0.1.1` + DFlash2** (`INT8 KV`, `9.75 s` load) | **186.8 / 116.0 tok/s** *(4.3× MLX)* | **136.8 tok/s** (**2.01 s**) | **112.7 tok/s** (**7.50 s**) | **17.0 / 18.0 GiB** *(2.56× less RAM)* | **0 B** |
| **inferrax `v0.1.1` + DFlash2** (`FP16 KV`, `9.88 s` load) | **207.0 / 153.1 tok/s** *(4.76× MLX / 3.58× LMS)* | **168.4 tok/s** (**1.26 s**) | **150.0 tok/s** (**5.27 s**) | **17.0 / 19.0 GiB** | **0 B** |
| **inferrax `v0.1.1`** (ordinary, INT8 KV, 8 GiB cap) | 24.4–25.5 tok/s | 24.6 tok/s (11.4 s) | — | **9.4 GiB** *(10.0 GiB @ 4K)* | **0 B** |

*(Tight bounded caps on Qwen4-35B-A3B without a draft head: `4 GB` cap hits **`31.0-32.1 tok/s`** and **`2.50 s`** 9.8K TTFT in `8.0-8.6 GiB`; `8 GB` cap hits **`46.8-49.1 tok/s`** and **`2.47-2.92 s`** 9.8K TTFT in `12.0-13.0 GiB`, `0 B` swap.)*

**Mistral 5 95B-A7B** (MoE + MTP, 46.55 GiB on disk):

| Engine & Memory Profile | Warm Decode | Warm TTFT | MTP Acc | Peak Phys Footprint | Swap Added |
| --- | ---: | ---: | ---: | ---: | ---: |
| Apple MLX (`mlx 0.32.5` + `omlx 0.8.8`, full load) | 58.8 tok/s | 72-82 ms | - | 42.62 GiB | +5.20 GiB |
| **inferrax** `mxfp4` + MTP (`12 GiB` cap) | 25.5 tok/s | 572 ms | 61.4% | **16.08 GiB** | **0.00 GiB** |
| **inferrax** `mxfp4` + MTP (`16 GiB` cap) | 52.8 tok/s | 253 ms | 61.2% | **20.32 GiB** | **0.00 GiB** |
| **inferrax** `mxfp4` + MTP (`19 GiB` cap, 32-36 GiB Macs) | **91.1 tok/s** *(1.55×)* | 166 ms | 66.4% | **23.19 GiB** | **0.00 GiB** |
| **inferrax** `mxfp4` + MTP (`28 GiB` cap, warm working set) | **160.1 tok/s** *(2.72×)* | 105 ms | 61.3% | **24.95 GiB** | **0.00 GiB** |

### Long-context prefill and decode (4K to 120K tokens, prefix cache disabled)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/long-context-dark.png">
    <img src="docs/long-context-light.png" alt="Long-context 4K to 120K prefill, decode, and peak memory comparison across inferrax, LM Studio (Splash 1.8.0 / oMLX 0.12.0), and Apple MLX on Qwen4-35B-A3B and Mistral 5 95B-A7B." width="880">
  </picture>
</p>

**Qwen4-35B-A3B** (Sparse QSA) vs `v0.1.0`, LM Studio (`splash 1.8.0`, `16.7-24.6 s` load vs `0.22 s` on `inferrax`), Apple MLX (`mlx-vlm`), and `mlx-rs` (`OminiX-MLX`, SSD PLE):

| Prompt Tokens | `mlx-rs` `pp` / `tg` | Apple MLX `pp` / `tg` | `inferrax v0.1.0` `pp` / `tg` | **`inferrax v0.1.1` + DFlash2 `pp` / `tg` (`peak`)** | LM Studio Splash `pp` / `tg` (`phys`) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 3,713 | 1,128 / 51.4 *(23.9G)* | 1,364 / 56.8 | 3,428 / 112.8 | **4,918** / **215.8** *(20.33 GiB)* | 4,979 / 262.0 *(22.52 GiB)* |
| 15,167 | 698 / 15.0 *(43.9G, +6.6G sw)* | 1,935 / 44.6 | 3,389 / 138.3 | **4,777** / **161.5** *(1.10× LMS pp, 21.30 GiB)* | 4,350 / 178.8 |
| 30,496 | *(stopped: swap)* | 1,985 / 53.9 | 3,275 / 110.3 | **4,646** / **214.7** *(1.10× LMS pp, 21.66 GiB)* | 4,231 / 223.5 |
| 61,346 | *(stopped: swap)* | 1,550 / 20.1 | 3,154 / 146.6 | **4,430** / **175.6** *(1.23× LMS pp, 23.17 GiB)* | 3,588 / 212.3 *(23.49 GiB)* |
| 113,244 | *(stopped: swap)* | *(not run)* | 2,766 / 97.9 | **4,139** / **196.3** *(1.21× LMS pp, 25.68 GiB, 0 B swap)* | 3,422 / 237.6 |

**Concurrent 4×16K shared-prefix** (`--cc 4 --prefix-cache-entries 4`, Issue #15): cold burst coalescing + GPU blit-clones cut mean TTFT from `78.8 s` (`v0.1.0`) to `7.88 s` cold and **`0.31 s` warm** (`110.6 tok/s` aggregate, `4/4` warm prefix hits, `0 B` swap).

**Mistral 5 95B-A7B** (`--quant mxfp4 --expert-cache-mib 19456 --lookahead 4`, `3.58 s` boot, `0 B` swap across the full sweep; LM Studio `omlx 0.12.0` refused to load at 55% because `48.88 GB > 37.02 GB` dynamic ceiling):
`3,464` tok (`pp 1,437 / tg 40.8`, `23.74 GiB`) · `13,940` tok (`pp 1,537 / tg 66.6`, `24.38 GiB`) · `27,936` tok (`pp 1,557 / tg 58.2`, `24.94 GiB`) · `56,126` tok (`pp 1,585 / tg 52.4`, `26.06 GiB`) · `103,602` tok (`pp 1,532 / tg 59.4`, `28.14 GiB`).

### On-load quantization quality vs true BF16 (`mlx-community/Qwen3.5-9B-MLX-bf16`)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/kld-summary-dark.png">
    <img src="docs/kld-summary-light.png" alt="Full-vocabulary KL divergence Pareto curve, Qwen3.5-9B BF16 metrics, Qwen4-35B-A3B 8-bit MoE KLD, and Cross-Engine Fidelity vs Apple MLX." width="880">
  </picture>
</p>

Measured with [`examples/quant_kld.rs`](examples/quant_kld.rs) over 261 full-vocabulary steps on the unquantized BF16 checkpoint **`mlx-community/Qwen3.5-9B-MLX-bf16`**, using **Apple MLX (`mlx 0.32.5`) BF16 logits** (`PPL 8.943`, `26.2 tok/s`) as the reference distribution. Tiny routers/gates, hyperconnection mixers, PLE, `.mtp.` layers, routed experts, and `lm_head` (under 4-bit formats) stay at native precision by default. See [BENCHMARKS.md](BENCHMARKS.md) for the additional 8-bit reference table on `Qwen4-35B-A3B-MLX-8bit`.

| Format (`--quant`) | Weight RAM | Peak Phys | Warm Decode | Mean KLD vs MLX BF16 | Top-1 / Top-5 | PPL |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `native` *(BF16, default)* | 14.79 GiB | 15.20 GiB | 27.1 tok/s | `0.00043` | 98.5% / 100.0% | 8.958 |
| `int8-row` | 7.41 GiB | 8.79 GiB | 54.3 tok/s | `0.00138` | 98.5% / 100.0% | 8.996 |
| `mxfp8` | 7.64 GiB | 9.04 GiB | 56.1 tok/s | `0.00415` | 98.1% / 100.0% | 9.009 |
| `nvfp4` *(native `lm_head`)* | 5.54 GiB | 5.92 GiB | **71.1 tok/s** | `0.04895` | 90.8% / 99.6% | 9.195 |
| `mxfp4` *(native `lm_head`)* | 5.33 GiB | 5.71 GiB | 65.8 tok/s | `0.07928` | 88.9% / 100.0% | 10.060 |
| `int4-row` *(native `lm_head`)* | 5.14 GiB | 5.52 GiB | 65.6 tok/s | `0.24249` | 79.7% / 96.9% | 11.890 |

*(Note on `llama.cpp`: `llama.cpp 2.89.0` requires GGUF rather than MLX SafeTensors and does not yet implement `mistral_large5`. `benchmarks/compare.py llama` includes an OpenAI SSE runner for GGUF checkpoints; see [BENCHMARKS.md](BENCHMARKS.md#llamacpp-comparison).)*

---

## Supported architectures

| Architecture | Execution path | Context, vision & speculation |
| --- | --- | --- |
| **Inkling-2 & Inkling-2-Mini** (`inkling2*`, `inkling2_loop*`) | Built on shared modular `ops` layer (`OpsTape`, Metal 4.1 NAX16/NAX64 grouped MoE, 4-tier 16-lane coalesced NVFP4/MXFP8 MoE, `ops_attn_split_nax`, & Metal 3.2 fallback): looped 3-pass core, mixed NVFP4 + MXFP8 + Affine 4-bit MoE, sliding + global banded rel-bias attention with sinks & sigmoid gates, static/dynamic k=4 short convs, Block AttentionResidual, loop MessageControllers | Up to **131,072** tokens; FP16 & **INT8 KV**; branching-tree **DFlash2** & native **8-token DSpark/MTP** (`mtp.safetensors`); bounded SLRU expert caps down to **10 GiB** (`0 B` swap) |
| **Mistral Large 5** (`mistral_large5`) | Metal 4.1 NAX & Metal 3 prefill/decode: 3-stream wide residual, multi-step GDP, sparse-indexer MQA, clamped squared-ReLU MoE (including 2-bit routed experts) | Up to **131,072** tokens (DSA sparse indexer); native **MTP** |
| **Qwen4 MoE** (`qwen4_moe_text`) | 4-stream hyperconnections, sharded n-gram PLE, hybrid GatedDeltaNet + GQA, routed/shared MoE with hit/miss GPU-I/O overlap | Up to **1M** config limit via **Sparse QSA** (tested to 120K); FP16 & **INT8 KV**; **native ViT + 3D MRoPE**; **DFlash2** & native **4-stream MTP** |
| **Qwen3.5 / Qwen3-Next** (`qwen3_5*`, `qwen3_next`) | Metal 4.1 single-CB execution (BF16, 8-bit, 4-bit, and Walsh-Hadamard 2-bit NAX prefill) | Dense BF16/quantized and hybrid MoE; **native ViT + 3D MRoPE** |

## Repository layout

- `src/ops.rs`, `native/ops.{metal,inc}` - reusable, model-agnostic Metal 4.1 `MTL4` auto-hazard concurrent GPU primitives (`OpsTape`: norms, 2D-parallel short convs, Block AttentionResidual, hardware NAX & GQA-grouped FlashAttention, NAX dense BF16 GEMM, fused multi-projection decode & greedy LM head, Metal 4.1 NAX & Metal 3.2 grouped/decode MoE across NVFP4/MXFP8/Affine4) so new architectures compose existing optimized kernels instead of rewriting GEMM/MoE/Attention from scratch.
- `src/inkling2.rs`, `src/dspark.rs` - modular Inkling-2 / Inkling-2-Mini decoder and native 8-token DSpark/MTP speculative drafter (`mtp.safetensors`, zero-sync GPU Markov RNN, bit-exact rollback) composed on `src/ops.rs`.

- `src/quant.rs`, `native/quant.{metal,inc}` - 12-format weight quantization, dynamic activation quant, Metal 4.1 NAX and 4-row SIMD kernels.
- `src/vision.rs`, `native/vision.{metal,m}` - Apple `ImageIO`/`CoreGraphics` image decode, single-CB Metal ViT encoder, and 3D interleaved MRoPE.
- `src/experts.rs`, `src/checkpoint.rs` - read-only mmap SafeTensors loader (following HF cache symlinks), on-load requantization, and bounded SLRU GPU slab pool.
- `src/scheduler.rs`, `vendor/surgecore/` - eSurge continuous batching, rolling multi-checkpoint prefix cache with multimodal hashing, and speculative verification.
- `src/dflash2.rs`, `native/dflash2.{metal,inc}` - Rust/Metal DFlash2 draft model runtime with adaptive Dinkelbach depth sizing.
- `src/rax.rs` - zero-requant `.rax` single-file and sharded pre-packed checkpoint format with 256-byte Metal alignment, embedded configs/tokenizer/vision assets, and SHA-256 integrity verification.
- `src/hf.rs` - pure-Rust Hugging Face Hub client for direct model pull (`Range` resume, HF cache reuse, `--offline`) and LFS/multipart `push`.
- `src/harness.rs`, `src/cli.rs` - pluggable Ollama-style agent CLI launcher layer (`xerxes`, `hermes`, `claude`, `codex`, `opencode`) and unified ergonomic CLI parser (`131k`, `16g`, `--cc`, `--harness`, `--no-draft`).
- `src/server.rs`, `src/ui.rs` - OpenAI (`/v1/chat/completions`, `/v1/responses`, `/v1/completions`) + Anthropic (`/v1/messages`) HTTP/SSE server, tool/thinking parsers, and live terminal telemetry deck.
- `src/mistral5.rs`, `src/qwen4.rs`, `src/qwen35.rs`, `src/decoder.rs` - model execution graphs.

## Build & test

```bash
cargo test --release --locked -p surgecore        # Scheduler core tests (52 tests)
cargo test --release --locked                     # Full Rust + Metal GPU test suite (265 + 52 surgecore = 317 tests)
```

## License

`inferrax` is licensed under the **[MIT License](LICENSE)** (see [`vendor/surgecore`](vendor/surgecore/README.md) for the vendored scheduler crate's license).
