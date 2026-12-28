# HKV-CUDA-L4 + Hybrid CLS-v2: Constant-VRAM NVMe L4 KV-Cache Engine

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3776AB.svg)](pyproject.toml)
[![PyTorch 2.2+](https://img.shields.io/badge/PyTorch-2.2%2B-EE4C2C.svg)](pyproject.toml)
[![Triton 3.x](https://img.shields.io/badge/Triton-3.x-76B900.svg)](hkv_cuda_l4/triton_dequant.py)

`hkv_cuda_l4` is a PyTorch + Triton + Linux `O_DIRECT` NVMe L4 KV-cache engine for hybrid linear/full-attention LLMs (`Qwen4-35B-A3B-TableFree`). It holds active GPU state flat at **`~109 MiB`** (`20.86 GiB` steady query peak VRAM from `16k` to `133k` tokens) and `0` permanent host RAM, with zero retraining and zero backpropagation during prefill.

It builds on the NVMe L4 paging architecture pioneered in Ash Hart's MIT-licensed [HorizonKV (HKV)](https://github.com/ashhart/HKV), adding Linux `O_DIRECT` + Triton CUDA kernels, file-aligned `O(|diff|)` `update_diff()` tombstoning, multi-tenant HMAC isolation, and pluggable pre-prefill neurosymbolic compaction. The earlier `v0.6.x` `hybrid_cls_v2/` package remains in the repository for backwards compatibility.

---

## How It Works

Think of the architecture as a simple, lossless 4-tier office — **VRAM is the desk, NVMe L4 is the filing cabinet, an optional cold DB is the back room, and post-training just accelerates pulling the right pages onto the desk**:

- **The Desk (VRAM — `~109 MiB` flat active state):** Holds only what the model needs *right now* — the running linear summary (`SSM`), hot-pinned high-salience lines, the recent tail, and the active pages pulled for the current query (plus an optional bounded shared page cache across concurrent requests). Idle repos take **`0 B`** of GPU memory.
- **The Filing Cabinet (NVMe L4 — `O_DIRECT`, `0 B` host RAM):** Stores exact `int8` pages of the codebase on local SSD, indexed by Qwen4's native `QSAIndexer` + Level-2 `DC-Box` Super-Boxes. Edits use Git-style `update_diff()` — old file pages are masked to `-inf` and only the changed files are appended (up to `116×` faster, `0%` stale ghosting).
- **The Back Room (Optional Cold DB):** High-entropy noise (base64 blobs, hex walls, minified bundles) is shed upfront into a compact `# L<line>: [noise_shed:... sha256=...]` pointer. Storing those raw bytes in a content-addressed cold store avoids the `~2,700×` text-to-KV expansion while still letting a tool call pull the exact bytes back on demand — zero information lost.
- **The Neocortex (Optional Post-Training & Prefetch Accelerator):** Rather than asking lossy fast weights to *replace* the filing cabinet, post-training freezes the base model and trains only a tiny `~0.03%` projection to pull the right pages onto the desk earlier (3-layer-ahead async NVMe prefetch + local GPU page reselection) and sharper (`top_k: 512 → 64–128` plus optional `<= 16 MiB` fast-weight residual to cut NVMe transfer `4×–8×`). Crucially, the engine stays **fail-closed**: whenever lookahead misses a must-have block or a dense query needs more context, it falls back cleanly to exact synchronous `O_DIRECT` fetch, adaptive tail-mass widening (`64 → 128 → 256 → 512`), or a back-room cold lookup rather than guessing.

Stock `Qwen4-35B-A3B` has 30 constant-memory linear layers (Gated DeltaNet) and 10 full-attention layers equipped with a built-in `QSAIndexer` (top `512` 4-token blocks per query). `hkv_cuda_l4` wraps only those 10 full-attention layers in four parts:

1. **4 KiB-aligned `O_DIRECT` NVMe L4 store & 1-read `hot_state.bin` (`nvme_store.py`, `superbox.py`, `triton_dequant.py`):** Quantizes each 4-token K/V block to symmetric `int8` (`L{li}.kv`, `4,096 B/block`), compressed `QSAIndexer` keys (`L{li}.idx`, `128 B/block`), and scales + salience (`L{li}.scl`, `64 B/block`). Reads bypass the OS page cache (`O_DIRECT`) via `QD=16` concurrent `os.pread` and dequantize directly into `bf16` via a fused Triton kernel. In `v1.1.0`, `hot_state.bin` packs all layers' hot-pinned + rolling-tail blocks into a single SHA-256/HMAC-sealed sequential file so cold session open takes **1 sequential `O_DIRECT` read** instead of `1,280` scattered 4 KiB reads.
2. **Native `QSAIndexer` + Level-2 `DC-Box` Super-Boxes (`qwen4_hkv_cuda.py`, `superbox.py`):** Uses Qwen4's frozen `index_qk_proj`, `q_layernorm`/`k_layernorm`, and group-start RoPE to select each token's exact top-512 blocks without softmax dilution. For `S == 1` decode refreshes past `102K` tokens, `v1.1.0` adds immutable per-segment `B=64` Super-Boxes (`.sbox`, `260 B` each = `1.01 MiB/layer` at 1M tokens) using IEEE-754 outward-rounded `fp16` ceiling scales + Higham float32 margins (`0` upper-bound violations, Dual-Channel `UB ∪ Midpoint`, `0` tombstoned blocks selected).
3. **File-aligned `O(|diff|)` `update_diff()` (`diff_manifest.py`):** Aligns each file to a 4-token block boundary during `prefill_files()`. On edits, `update_diff()` masks old file blocks to `-inf` before `topk`, loads only the `61.9 MiB` linear SSM checkpoint, and prefills only the changed files into child delta segments — leaving parent `.kv`/`.idx`/`.scl`/`.sbox` files immutable with `0%` stale-code ghosting.
4. **Optional pre-prefill compaction + 3-regime ambient noise gate (`compactor.py`) & multi-tenant isolation (`router_bridge.py`):** Defaults to lossless verbatim source (`compactor=None`); opt-in compactors (`AmbientNoiseCompactor`, `PythonLockfileASTCompactor`, `CompositeCompactor`) shed high-entropy base64 blobs (`min(H0, zlib_bpb) >= 5.5`), long random hex walls, and minified single-line bundles (preserving `±120`-char windows around any crypto/auth/unsafe anchor!) and structurally compact Python/lockfiles (`3×–10×` less prefill and NVMe storage, failing closed to verbatim source on any parse error). Sealed partitions open `O_RDONLY | O_DIRECT` with HMAC-SHA256 manifests and private per-query `QueryDeltaCache` states.

---

## Memory Breakdown (Live 35B `Qwen4-35B-A3B-TableFree`, 4-bit Base, 48 GB L40S)

| Memory Tier | Measured Size | Notes |
|---|---:|---|
| **Idle GPU VRAM (per stored repo)** | **`0 B`** | Linear SSM (`61.88 MiB`) + KV blocks live on NVMe when idle. |
| **Active GPU session (full sum)** | **`108.9–109.7 MiB`** | Flat `16k → 133k`: `hot=5.00` + `tail=5.00` + `dec=37.0–37.8` + `ssm=61.88 MiB`. Zero hidden tensors. |
| **Query peak VRAM (`16k → 133k`)** | **`20.86 GiB`** | Identical to two decimal places across `8×` context growth (`23.69 GiB` peak during repo prefill vs. `24.39 GiB` stock at `8k`). |
| **Host RAM (`0 MiB` LRU mode)** | **`0 B` index** | `0 B–16 KiB` RSS drift across `32k → 133k` (`/proc/self/io` `read_bytes` matches `nvme_bytes_read` byte-for-byte). Optional `64 MiB` `.idx` LRU cuts TTFT. |
| **NVMe L4 disk (`O_DIRECT`)** | **`~10.5 KiB / tok`** | Lossless `int8`: `231.5 MiB` (`16k`) → `402.1 MiB` (`32k`) → `743.3 MiB` (`66k`) → `1,424.5 MiB` (`133k`). |

---

## Live 35B Benchmarks (`Qwen4-35B-A3B-TableFree`, Single 48 GB L40S)

All runs execute on a single 48 GB NVIDIA L40S + local NVMe SSD (`O_DIRECT=True`, `transformers 5.27.1`, `Triton 3.9.0`, `fla 0.5.1`, `enable_thinking=False`, without compiled `causal_conv1d`/`flash_attn`).
Raw sanitized receipt: [`benchmarks/results/l40s_hkv_cuda_v100_results.json`](benchmarks/results/l40s_hkv_cuda_v100_results.json).

### 1. Parity vs. Stock Full KV (`8,300` Tokens, Suite 1)

| Metric | Stock `Qwen4-35B-A3B` | `HKV-CUDA-L4` | Notes |
|---|---:|---:|---|
| **Generated tokens (`24` tok)** | baseline | **`100%` (`24 / 24`)** | Bit-for-bit identical output |
| **Top-1 match / Top-5 overlap** | baseline | **`True` / `0.80`** | `5 / 5` (`100%`) top-1 match across `8k`, `32k`, `64k` |
| **Logit cosine / Next-token KL** | `1.000` / `0.000` | **`0.9760` / `0.1009`** | `0.9815` (`0.031` KL) @ `32k`; `0.9807` (`0.028` KL) @ `64k` |
| **Repo prefill (`8,300` tok)** | `25,024 ms` | **`3,292 ms` (`7.6×`)** | Native `QSAIndexer` (`10 / 10` layers) |
| **Peak VRAM** | `24.39 GiB` | **`23.69 GiB`** | Active session state: `109.46 MiB` |

### 2. `16k → 133k` Memory & Decode Scaling (Suite 2)

| Context `L` | Active GPU State | Query Peak VRAM | NVMe Disk | RSS Drift (`0 MiB` LRU) | `0 MiB` LRU *(Uncached / Amort-16)* | `64 MiB` LRU *(Uncached / Amort-16)* |
|---:|---:|---:|---:|---:|---:|---:|
| `16,588` | `108.92 MiB` | `20.86 GiB` | `231.5 MiB` | `+4.0 MiB` | `2.13` / **`8.92 tok/s`** | `2.51` / **`9.08 tok/s`** |
| `33,272` | `109.07 MiB` | `20.86 GiB` | `402.1 MiB` | `0 B` | `2.08` / **`7.59 tok/s`** | `2.31` / **`9.02 tok/s`** |
| `66,636` | `109.66 MiB` | `20.86 GiB` | `743.3 MiB` | `+8 KiB` | `2.08` / **`8.67 tok/s`** | `2.24` / **`7.84 tok/s`** |
| `133,256` | **`109.70 MiB`** | **`20.86 GiB`** | `1,424.5 MiB` | `+16 KiB` | `1.89` / **`8.66 tok/s`** | `2.31` / **`8.99 tok/s`** |

- `Uncached` uses `decode_refresh_interval=1` (reads NVMe on every decode token). `Amort-16` uses `decode_refresh_interval=16` (reuses the fetched top-512 working set across 16 steps).

### 3. Multi-File Codebase + `update_diff()` Zero-Ghosting (Suite 3)

Modifies 2 buried files (`src/auth/policy.py`: `80 → 95`, `Cargo.lock`: `rsa → ml-kem-768`) via `engine.update_diff()` and verifies zero stale-code ghosting:

| Context `L` | Full Prefill → `update_diff()` | Speedup | Tombstoned Selected | Day-0 → Post-Diff Outputs | Recall / Ghost / False Holds |
|---:|---:|---:|---:|---|---|
| `33,280` | `16,703 ms` → **`443 ms`** | **`37.7×`** | **`0`** (`69` masked) | `80`, `rsa` (`DISPROVEN`) → `95`, `ml-kem-768` (`HOLDS`) | **`1.00` / `0.00` / `0`** |
| `66,520` | `40,078 ms` → **`345 ms`** | **`116.1×`** | **`0`** (`69` masked) | `80`, `rsa` (`DISPROVEN`) → `95`, `ml-kem-768` (`HOLDS`) | **`1.00` / `0.00` / `0`** |

- Parent base files (`L0.kv`) verified byte-for-byte immutable via SHA-256 before and after `update_diff()`.

### 4. 4-Way Concurrent Multi-Tenant Isolation (Suite 4, `8,192` Tokens)

Four concurrent threads query two distinct tenant partitions over shared `O_RDONLY | O_DIRECT` `ReaderHandle`s:
- `io_errors = 0`, `cross_tenant_bleeds = 0`, **`logit_cosine = 1.000000`** (`max_abs_diff = 0.0` vs. sequential ground truth across all 4 workers).
- Wrong HMAC key raises `PartitionTamperError` and fails closed (`verdict = "NOT_ESTABLISHED"`).

### 5. `v1.2.0` Production Serving, Encryption & Speculative Decoding Additions

Built and adversarially verified (`92` tests in `tests/`, `scripts/verify_receipts.py` checking `73/73` README cells automatically in CI):

- **Live 48 GB NVIDIA L40S `v1.2.0` CUDA + Triton 3.9.0 verification ([`benchmarks/results/l40s_hkv_cuda_v120_results.json`](benchmarks/results/l40s_hkv_cuda_v120_results.json)):** Full `tests/test_*.py` suite (`92` tests: `86` executed on CUDA/Triton 3.9.0 + `6` local-README-only skipped) passed in `99.97 s` alongside the live 35B `Qwen4-35B-A3B` 4-suite `O_DIRECT` benchmark: `hot_state.bin` single-read open cut cold session-open NVMe reads **`1,460–1,480 → 1`** (`124.9 → 44.8 ms` at 33k, `127.8 → 72.6 ms` at 133k) while preserving bit-exact `100%` token parity, flat `108.92–109.66 MiB` active GPU VRAM (`0 B` host RAM), `0` tombstoned blocks selected, `0` cross-tenant bleeds, and `0` false holds.
- **vLLM v1 continuous multi-tenant batching (`vllm_v1_connector.py`):** `HKVvLLMConnector` (`KVConnectorBase_V1`) + atomic HMAC-isolated `HKVSessionRegistry` (`sparse_demand` 16–32× concurrent multi-tenant batching, `paged_restore` prefix-immutable scatter, `indexer_patch_sha256` isolation, single-tenant tamper containment, and `speculative_unverified=True` write refusal).
- **3-layer-ahead async NVMe prefetch + shared GPU page cache + adaptive widening (`async_prefetch.py`, `shared_page_cache.py`):** MFlashKV-inspired `L - 3 → L` (`0→3, 4→7, …, 36→39`) background `O_DIRECT` prefetch overlapped behind 3 DeltaNet + MoE layers, HMAC-keyed `(partition_id, layer_idx, block_id)` LRU GPU page cache, exact local GPU reselection with fail-closed sync fallback, and zero-retraining adaptive tail-mass widening (`64 → 128 → 256 → 512`).
- **Live 35B `Qwen4-35B-A3B` Stage 1.5 Lookahead receipt ([`benchmarks/results/l40s_hkv_bw_v120_train_receipt.json`](benchmarks/results/l40s_hkv_bw_v120_train_receipt.json)):** On a single 48 GB L40S (`O_DIRECT=True`), frozen unmodified 35B `Qwen4-35B-A3B` already achieves **`KL = 0.0498`** at `top_k = 64` (`8×` less NVMe transfer), and training only the `0.054%` (`20.97 MiB` fp16) 3-layer-ahead lookahead projection for `13.0 s` (`24` steps, `0` base grads, `0` tombstone leaks) cuts loss **`4.496 → 1.498`**, lifts `Recall@128` **`76.90% → 81.30%`**, and lifts critical witness block coverage **`53.44% → 99.53%`** (`100.0%` steps 23–24).
- **Per-session AES-256-GCM AEAD + instant crypto-shredding & staggered decode refresh (`crypto.py`, `nvme_store.py`):** HorizonKV v0.3.0-inspired hardware AES-256-GCM (NIST SP 800-38D verified via `cryptography` or zero-dep OpenSSL `libcrypto`), HKDF-SHA256 per-`(partition_id, layer_idx, kind)` subkeys, split `.tag` layout keeping `0%` `.kv` `O_DIRECT` bloat (`0.49%` logical tag overhead), `< 1 µs` key-zeroization crypto-shredding, and `<= 1` layer/step staggered decode refresh.
- **DFlash 2 block-8 parallel speculative decoding (`speculative_dflash.py`, `benchmarks/bench_dflash2_speculative.py`):** Apache-2.0 DFlash 2 (`block_size=8`, `target_layer_ids=(19, 23, 27, 31, 35)`) bit-exact lossless verification + exact Hybrid DeltaNet SSM & `QueryDeltaCache` rollback (zero ghost state on partial rejection) + vLLM v1 `hc_mix` config helper.
- **Fused Triton Split-K INT8 GQA FlashDecode & automated receipt verification (`triton_dequant.py`, `scripts/verify_receipts.py`):** Single-pass SRAM int8 KV dequant + online fp32 GQA FlashDecode with `-inf` tombstone masking, plus cell-by-cell README receipt checking in CI.

---

## Quickstart (CPU, `< 5 s`)

```bash
pip install -e ".[dev]"

# Pure-stdlib O_DIRECT, HMAC manifest, DC-Box Super-Box, hot_state.bin & 3-regime noise tests (no GPU needed)
python3 -m unittest tests.test_hkv_cuda_l4.TestPureStdlibAlignmentAndManifest tests.test_hkv_cuda_l4.TestSuperBoxDCBoxAndHotStateV110 -v

# Full PyTorch + Triton + Toy 4-suite E2E test suite (18 tests)
python3 -m unittest tests/test_hkv_cuda_l4.py -v
```

### Reproduce on GPU (`Qwen4-35B-A3B-TableFree`, Linux + Local NVMe)

```bash
pip install -e ".[gpu]"

python3 benchmarks/bench_l40s_hkv_cuda.py \
  --mode gpu \
  --nvme-dir /mnt/nvme/hkv_bench \
  --lengths 16384,32768,65536,131072 \
  --output l40s_results.json
```

---

## Minimal Python API

```python
from hkv_cuda_l4 import (
    HKVCudaL4Config,
    NVMeL4BlockStore,
    PythonLockfileASTCompactor,
    Qwen4HKVCudaEngine,
)

cfg = HKVCudaL4Config.for_qwen4_35b(
    nvme_root="/mnt/nvme/hkv_store",
    idx_host_lru_bytes=64 * 1024 * 1024,  # 0 for strict zero host RAM
    decode_refresh_interval=16,           # 1 for uncached every-step NVMe refresh
)
engine = Qwen4HKVCudaEngine(cfg, store=NVMeL4BlockStore(cfg))

# 1. Prefill files once to NVMe L4 (compactor=None -> lossless; pass a PrePrefillCompactor to pre-compact)
handle = engine.prefill_files(
    model, tokenizer,
    files=[("src/auth/policy.py", policy_v0), ("Cargo.lock", lock_v0)],
    tenant_id="org", repo_id="repo", commit_sha="sha-0",
    compactor=None,
)

# 2. Query with flat ~109 MiB active GPU state
res = engine.generate(model, handle, query_ids, max_new_tokens=32)

# 3. Incremental O(|diff|) commit update (parent stays immutable; old blocks masked to -inf)
child = engine.update_diff(
    model, tokenizer,
    parent_handle=handle,
    modified_files=[("src/auth/policy.py", policy_v1)],
    deleted_files=[],
    new_commit_sha="sha-1",
)
```

---

## Limitations & Tradeoffs

1. **Uncached decode is NVMe I/O bound:** With `decode_refresh_interval=1` (forcing 10-layer NVMe `pread` on every single generated token), decode runs at `1.9–2.5 tok/s`. With `decode_refresh_interval=16`, decode runs at `8.7–9.1 tok/s` without compiled `causal_conv1d`/`flash_attn`.
2. **MoE routing jitter on raw 248k-vocab cosine:** On a 40-layer 256-expert NF4 MoE, symmetric `int8` KV quantization flips occasional top-8 expert boundaries (`0.976–0.981` full-vocab cosine, `0.028–0.101` nats KL) while keeping `24/24` (`100%`) bit-exact generated tokens and `5/5` (`100%`) top-1 & verdict parity. Dense non-MoE models (`ToyQwen4HybridLM`) hit `0.999995` cosine (`KL = 1e-6`).
3. **Architecture scope:** `hkv_cuda_l4` targets hybrid linear + sparse full-attention models (`Qwen4-35B-A3B` with native `QSAIndexer`; JL fallback for models without a native indexer). Best throughput requires local Linux NVMe with `O_DIRECT` plus compiled `causal_conv1d`/`flash_attn`.
4. **Backwards compatibility:** The earlier `v0.6.1` fixed-`27 MiB` LoRA + salience library (`hybrid_cls_v2/`), paper (`paper.pdf`), and historical receipts remain untouched under `hybrid_cls_v2/` and `benchmarks/results/`.

---

## Raw Receipts & Docs

- [`benchmarks/results/l40s_hkv_cuda_v100_results.json`](benchmarks/results/l40s_hkv_cuda_v100_results.json) — `v1.0.0` live 48 GB L40S `Qwen4-35B-A3B` 4-suite `O_DIRECT` NVMe receipt (verified cell-by-cell by `scripts/verify_receipts.py`)
- [`benchmarks/results/l40s_hkv_cuda_v120_results.json`](benchmarks/results/l40s_hkv_cuda_v120_results.json) — `v1.2.0` live 48 GB L40S `Qwen4-35B-A3B` CUDA + Triton 3.9.0 4-suite `O_DIRECT` NVMe receipt (`hot_state.bin` `1,480 → 1` read open)
- [`benchmarks/results/l40s_hkv_bw_v120_train_receipt.json`](benchmarks/results/l40s_hkv_bw_v120_train_receipt.json) — `v1.2.0` live 48 GB L40S `Qwen4-35B-A3B` Stage 1.5 3-layer-ahead lookahead & bandwidth training receipt
- [`benchmarks/results/l40s_low_vram_v061_results.json`](benchmarks/results/l40s_low_vram_v061_results.json) · [`l40s_neocortex_ablation_results.json`](benchmarks/results/l40s_neocortex_ablation_results.json) · [`l40s_pure_intrinsic_results.json`](benchmarks/results/l40s_pure_intrinsic_results.json) — historical `v0.5–v0.6` CLS-v2 receipts
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) · [`docs/PRODUCTION_VALIDATION.md`](docs/PRODUCTION_VALIDATION.md)

## License & Acknowledgments

Released under the **[MIT License](LICENSE)** (`Copyright (c) 2026 Symbolia`).

`hkv_cuda_l4/` builds on and credits:
- **[HorizonKV (HKV)](https://github.com/ashhart/HKV)** (`Copyright (c) 2026 Ash Hart`, MIT License) — NVMe Direct-I/O L4 block paging, Qwen4 `QSAIndexer` sparse KV layout, Level-2 `DC-Box` Super-Box pruning (Quest ICML 2024 / ArkVale NeurIPS 2024), 1-read hot-state open, AES-256-GCM AEAD + crypto-shredding, staggered decode refresh, Split-K INT8 GQA FlashDecode, and cell-by-cell `verify_receipts.py`.
- **MFlashKV** (`saladday1/Qwen4-35B-A3B-MFlashKV`, Apache-2.0 License) — 3-layer-ahead async NVMe prefetch, shared GPU page cache, and exact local GPU page reselection.
- **DFlash 2** (`RedHatAI/Qwen4-35B-A3B-speculator.dflash2` / `RadixArk/Qwen4-35B-A3B-Dflash2`, Apache-2.0 License) — parallel block-8 speculative decoding over `target_layer_ids=(19, 23, 27, 31, 35)`.
