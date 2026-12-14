<div align="center">

<a href="https://github.com/RitOnchain/awesome-free-ai-apis">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <img alt="Awesome Free AI APIs: every free LLM API key worth having, verified, with Claude Code setups" src="assets/banner-light.png" width="100%">
  </picture>
</a>

<br/>

[![Awesome](https://awesome.re/badge-flat2.svg)](https://github.com/RitOnchain/awesome-free-ai-apis)
[![Stars](https://img.shields.io/github/stars/RitOnchain/awesome-free-ai-apis?style=flat-square&logo=github&color=D97757)](https://github.com/RitOnchain/awesome-free-ai-apis/stargazers)
[![Providers](https://img.shields.io/badge/free_providers-89-D97757?style=flat-square)](providers/README.md)
[![Models](https://img.shields.io/badge/free_models-458-D97757?style=flat-square)](models/README.md)
[![No card](https://img.shields.io/badge/no_credit_card-82-D97757?style=flat-square)](providers/no-card.md)
[![Verified](https://img.shields.io/badge/last_verified-2026--12--10-1f7a5a?style=flat-square)](changelog/free-tier-changes.md)
[![Checks](https://img.shields.io/github/actions/workflow/status/RitOnchain/awesome-free-ai-apis/checks.yml?branch=main&style=flat-square&label=checks&logo=github)](https://github.com/RitOnchain/awesome-free-ai-apis/actions/workflows/checks.yml)
[![License](https://img.shields.io/badge/license-MIT_%2B_CC_BY_4.0-1F1E1D?style=flat-square)](LICENSE)

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain)
[![Learn the maths](https://img.shields.io/badge/Learn_the_maths-hft.md-1f7a5a?style=for-the-badge)](https://hft.md)
[![Claude Code tools](https://img.shields.io/badge/Claude_Code_tools-quants.md-2b4c7e?style=for-the-badge)](https://quants.md)

**[🔑 Providers](providers/README.md)** &nbsp;·&nbsp;
**[🧠 Models](models/README.md)** &nbsp;·&nbsp;
**[🤖 Claude Code](guides/claude-code-with-free-models.md)** &nbsp;·&nbsp;
**[🚀 Quickstart](guides/quickstart.md)** &nbsp;·&nbsp;
**[🔁 Failover](guides/failover-and-rate-limits.md)** &nbsp;·&nbsp;
**[💻 Local](local/README.md)** &nbsp;·&nbsp;
**[🪦 Graveyard](changelog/graveyard.md)**

<sub>⭐ If this saves you money, star the repo so others can find it, and follow <a href="https://x.com/RitOnchain">@RitOnchain</a> for new free AI APIs almost every day.</sub><br/><br/><a href="https://oneclickaeo.ai"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/sponsors/oneclickaeo-supported-dark.png"><img alt="Supported by OneClick AEO" src="assets/sponsors/oneclickaeo-supported-light.png" width="100%"></picture></a>

</div>

---

## ⚡ What is this?

The most complete, **hand-verified** list of AI APIs you can use **for free**, plus everything you need to actually use them: base URLs, model IDs, real limits, copy-paste code, and setups for **Claude Code**, Cursor, Codex and every major framework.

- 🔑 **89 providers**: 32 permanent free tiers, 29 with renewing credits, 28 one-time trials. **82 need no credit card.**
- 🧠 **458 free model routes** (263 distinct models): chat, reasoning, coding, vision, embeddings, speech, image and video
- 🤖 **10 providers speak the Anthropic API**, so they plug straight into **Claude Code**
- 📄 **A page for every provider**: what's free, limits, sign-up friction, base URL, every model ID, curl + Python + Claude Code snippets
- 🔁 **Failover-ready**: the same model free on up to 15 hosts, plus a runnable router that rotates when you hit a 429
- 🪦 **Honest about change**: 259 logged changes and a graveyard of 26 free tiers that ended
- 🚫 **No resellers of closed models.** Nothing here hands out "free GPT/Claude" from a stolen or shared key.

> [!TIP]
> **Fastest path:** grab a free key from [Google AI Studio](providers/google-ai-studio.md), [Groq](providers/groq.md) or [OpenRouter](providers/openrouter.md) (no card, 2 minutes), then run [`examples/python/basic.py`](examples/python/basic.py). Want zero sign-up? [BlockRun](providers/blockrun.md) and [Kilo AI Gateway](providers/kilo-ai-gateway.md) work with **no account at all**.

[![Ask Claude](https://img.shields.io/badge/Ask_Claude:_build_my_free_AI_stack-→-D97757?style=for-the-badge&logo=claude&logoColor=white)](https://claude.ai/new?q=I%20just%20found%20https%3A%2F%2Fgithub.com%2FRitOnchain%2Fawesome-free-ai-apis%20%2C%20a%20verified%20list%20of%2089%20free%20AI%20API%20providers.%20Ask%20me%203%20quick%20questions%20one%20at%20a%20time%20%28what%20I%27m%20building%2C%20my%20country%2C%20whether%20I%20can%20add%20a%20card%20or%20verify%20a%20phone%29.%20Then%20pick%20my%20best%203%20free%20providers%20from%20that%20list%20with%20a%20failover%20order%2C%20tell%20me%20exactly%20where%20to%20get%20each%20key%2C%20and%20give%20me%20one%20Python%20file%20that%20calls%20them%20with%20automatic%20fallback%20on%20HTTP%20429.)

---

## 🧭 Pick your path

| I want… | Start with | Then |
|---|---|---|
| 🚀 **A free key in 2 minutes** | [Quickstart](guides/quickstart.md) | [Choosing a provider](guides/choosing-a-provider.md) |
| 🤖 **Free models inside Claude Code** | [Claude Code with free models](guides/claude-code-with-free-models.md) | [Anthropic-compatible providers](providers/anthropic-compatible.md) |
| 🛠️ **Cursor / Codex / OpenCode / Cline** | [Coding tools setup](tools/coding-tools.md) | [Failover & rate limits](guides/failover-and-rate-limits.md) |
| 🧱 **To build an app or agent** | [Frameworks](guides/frameworks.md) | [Python examples](examples/README.md) |
| 💳 **No card, no phone, no hassle** | [No-card providers](providers/no-card.md) | [Permanent free tiers](providers/permanent-free.md) |
| 🔢 **Embeddings / RAG for free** | [Embedding models](models/embeddings.md) | [Privacy & commercial use](guides/privacy-and-commercial-use.md) |
| 🔒 **Unlimited & private** | [Local & self-hosted](local/README.md) | [Claude Code offline](guides/claude-code-with-free-models.md#option-c-fully-local-and-offline) |
| 🇪🇺 **EU hosting / GDPR** | [OVH AI Endpoints](providers/ovh-ai-endpoints.md) · [Munito](providers/munito.md) · [Regolo](providers/regolo-ai.md) | [Privacy guide](guides/privacy-and-commercial-use.md) |

[![Open in Claude Code](https://img.shields.io/badge/Open_in_Claude_Code-→-191919?style=for-the-badge&logo=claude&logoColor=D97757)](https://claude.ai/code/new?q=Read%20README.md%2C%20data%2Fproviders.json%20and%20guides%2Fchoosing-a-provider.md.%20Ask%20me%203%20quick%20questions%20%28what%20I%20am%20building%2C%20my%20country%2C%20whether%20I%20can%20add%20a%20card%20or%20phone%29%20one%20at%20a%20time%2C%20then%20recommend%20my%20best%203%20free%20providers%20with%20a%20failover%20order%2C%20and%20write%20me%20a%20working%20.env%20and%20a%20Python%20client%20that%20rotates%20between%20them.&repo=RitOnchain%2Fawesome-free-ai-apis)

<sub>☝️ Opens this repo in Claude Code. Claude reads every provider and builds you a personal free-API stack with working code.</sub>

---

## 🏆 Best picks by need

| If you want… | Use | Sign-up | Free models |
|---|---|---|---|
| **Best all-rounder (long context, images)** | [Google AI Studio](providers/google-ai-studio.md) | No card | Gemini 3.8 Flash, Gemini 3 Flash Preview, Gemini 3.1 Flash-Lite |
| **Fastest responses** | [Groq](providers/groq.md) | No card | GPT-OSS 120B, Qwen3.8 27B, GPT-OSS 20B |
| **Many free models behind one key** | [OpenRouter](providers/openrouter.md) | No card | Gemma 4 31B IT, Gemma 4 26B A4B IT, Nemotron 3.5 Super VL |
| **Large open models (GLM, Mistral Large, Nemotron)** | [NVIDIA NIM](providers/nvidia-nim.md) | Phone check | GLM-5.3 Flash, Gemma 4 31B IT, MiniMax M3.1 Flash |
| **Try it with no account at all** | [Kilo AI Gateway](providers/kilo-ai-gateway.md) | No card | Nemotron 3.5 Super VL, Nemotron 3 Ultra 550B A55B, Nemotron 3.5… |
| **Claude Code (native Anthropic endpoint)** | [Z.AI (GLM)](providers/z-ai.md) | Email sign-up | GLM-4.6V-Flash (vision), GLM-4.5-Flash, GLM-4.7-Flash |
| **Text, image and speech models in one free plan** | [Cloudflare Workers AI](providers/cloudflare-workers-ai.md) | No card | GPT OSS 120B, Qwen3.8 27B, GLM 4.7 Flash |
| **Hosted in the EU** | [OVH AI Endpoints](providers/ovh-ai-endpoints.md) | Email sign-up | GPT OSS 120B, Qwen3.8 27B, Gemma 4 26B A4B |
| **Unlimited and private (runs on your computer)** | [Ollama](local/README.md) | No card | GPT-OSS 120B, Qwen3.8 27B, GPT-OSS 20B |

---

## 🟢 Permanent free tiers (32)

Ongoing free access with rate limits that **reset**. These are the ones to build on.

<sub>**Sign-up:** 🔓 no account · ✉️ email/OAuth only · 📱 phone verification · 💳 card on file (usually not charged). **Anthropic API** = works with Claude Code directly. 🆕 = added this month.</sub>

| Provider | What's free | Limits | Sign-up | OpenAI API | Anthropic API | Free models |
|---|---|---|---|---|---|---|
| [OVH AI Endpoints](providers/ovh-ai-endpoints.md) | 26 free models, no card | 2 RPM per IP per model (anonymous, free); 400 RPM with a key (pay-as-you-go) | ✉️ Email | ✅ | — | 26 |
| [Cloudflare Workers AI](providers/cloudflare-workers-ai.md) | 16 free models, no card | Varies by model · 10,000 neurons/day | ✉️ Email | ✅ | — | 16 |
| [Kilo AI Gateway](providers/kilo-ai-gateway.md) | 11 free models, no card | 200 requests/hour per IP on free models (anonymous use allowed) · Default free… | ✉️ Email | ✅ | — | 11 |
| [Cohere](providers/cohere.md) | 10 free models, no card | 20 requests/minute · 1,000 API calls/month (trial key) | ✉️ Email | ✅ | — | 10 |
| [BlockRun](providers/blockrun.md) 🆕 | 9 open models free with no key, no sign-up and no wallet | No published cap | 🔓 No account | ✅ | — | 9 |
| [Google AI Studio](providers/google-ai-studio.md) | 8 free models, no card | Varies by model (per-model limits are now shown only inside AI Studio) ·… | ✉️ Email | ✅ | — | 8 |
| [Merkium](providers/merkium.md) 🆕 | All of Merkium's own models are available through the API at no charge | 30 requests/minute per API key (HTTP 429 with Retry-After) | ✉️ Email | ✅ | — | 7 |
| [Groq](providers/groq.md) | 6 free models, no card | 30 RPM; 8K TPM on most chat models (varies by model) · 1,000 requests/day and… | ✉️ Email | ✅ | — | 6 |
| [LLM.kiwi](providers/llm-kiwi.md) | 5 free models, no card | Baseline rate limits (figures not published) | ✉️ Email | ✅ | — | 5 |
| [NovAI](providers/novai.md) 🆕 | 5 free models (text, vision, image, video) with a daily call cap | 5 requests/minute · 10 free-model calls/day (5 free video generations/day),… | ✉️ Email | ✅ | — | 5 |
| [Pollinations.ai](providers/pollinations-ai.md) | 5 free models, no card | API key required (anonymous access removed); no card · Free usage paid from… | ✉️ Email | ✅ | — | 5 |
| [AI Horde (OpenAI-compatible front)](providers/ai-horde.md) | 4 free models, no card | Queue-based; anonymous requests have the lowest priority, registered users… | ✉️ Email | ✅ | — | 4 |
| [SEA-LION API](providers/sea-lion-api.md) | 4 free models, no card | 10 requests/minute per user (increase on request: sealion@aisingapore.org) | ✉️ Email | ✅ | — | 4 |
| [Agnes AI](providers/agnes-ai.md) | 3 free models, no card | About 30 RPM per account (video 2 RPM), per third-party listings | ✉️ Email | ✅ | — | 3 |
| [Aion Labs](providers/aion-labs.md) | 3 free models, no card | Daily free credit allowance (amount not published by Aion Labs) | ✉️ Email | ✅ | — | 3 |
| [FreeInference](providers/freeinference.md) | 3 free models, no card | No published daily cap | ✉️ Email | ✅ | ✅ | 3 |
| [Logfare](providers/logfare.md) 🆕 | Free standard-tier models with fair-use limits | Fair-use limits (figures not published) | ✉️ Email | ✅ | ✅ | 3 |
| [NLP Cloud](providers/nlp-cloud.md) | Free plan with limited throughput, no card | Variable, very limited throughput; 2 parallel requests | ✉️ Email | ✅ | — | 3 |
| [Z.AI (GLM)](providers/z-ai.md) | 3 free models, no card | ~1 request/second (Flash models) · ~1,000 requests/day (Flash tier) | ✉️ Email | ✅ | ✅ | 3 |
| [Kado](providers/kado.md) | 2 free models, no card | 60 requests/min and 5 concurrent requests per end user · 1,000 requests per… | ✉️ Email | ✅ | — | 2 |
| [OpenTyphoon (Typhoon API)](providers/opentyphoon.md) | 2 free models, no card | 5 requests/second, 200 RPM (text models); 20 RPM for OCR · No daily cap… | ✉️ Email | ✅ | — | 2 |
| [Plugsky](providers/plugsky.md) | 2 free models, no card | 30 RPM · 500 requests/day (about 100/day for accounts created from 2 Nov 2026) | ✉️ Email | ✅ | — | 2 |
| [KRAFTON Raon](providers/krafton-raon.md) 🆕 | Raon-1 mini API is free for a limited time | Not published | ✉️ Email | ✅ | — | 1 |
| [Mixlayer](providers/mixlayer.md) | 1 free model, no card | Per-organization, per-model RPM/TPM (values shown in console only) | ✉️ Email | ✅ | — | 1 |
| [Routeway](providers/routeway.md) | 1 free model, no card | 5 RPM on :free models · 200 requests/day | ✉️ Email | ✅ | — | 1 |
| [ModelScope](providers/modelscope.md) | 21 free models, no card | Concurrency limited dynamically according to platform load · Counted in… | 📱 Phone | ✅ | — | 21 |
| [NVIDIA NIM](providers/nvidia-nim.md) | No published credit amount: free, rate-limited trial endpoints for… | ~40 RPM (varies per model, not published) | 📱 Phone | ✅ | — | 16 |
| [SiliconFlow](providers/siliconflow.md) | $1; Duration: One-time (starter credit for all accounts) | Fixed limits on free models, shown in the console after login | 📱 Phone | ✅ | — | 7 |
| [Zhipu BigModel (China)](providers/zhipu-bigmodel.md) | 6 free models, no card | Low concurrency on free Flash models (GLM-4.7-Flash reported at 1 concurrent… | 📱 Phone | ✅ | — | 6 |
| [iFlytek Spark Lite](providers/iflytek-spark-lite.md) | 1 free model, no card | Not published | 📱 Phone | ✅ | — | 1 |
| [SenseNova (SenseTime)](providers/sensenova.md) | 1 free model, no card | Not published | 📱 Phone | ✅ | — | 1 |
| [Nous Portal](providers/nous-portal.md) | $0 plan, but a payment method is required at sign-up (Stripe $0… | Standard rate limits (figures not published) · Free models only (no monthly… | 💳 Card | ✅ | — | 4 |

<sub>Every provider name links to its page with base URL, all model IDs and copy-paste code. Full details: [all providers](providers/README.md).</sub>

## 🔁 Renewable credits (29)

A free allowance that **refills** every day, week or month.

| Provider | What's free | Limits | Sign-up | OpenAI API | Anthropic API | Free models |
|---|---|---|---|---|---|---|
| [OpenRouter](providers/openrouter.md) | 14 free models, no card | 20 requests/minute · 50 requests/day (up to 1000 with $10 topup) | ✉️ Email | ✅ | ✅ | 14 |
| [MegaNova AI](providers/meganova-ai.md) | 10 free models, no card | Tier 1 (free): 20-200 RPM · Tier 1: 50-500 free-model requests/day (varies by… | ✉️ Email | ✅ | — | 10 |
| [Vercel AI Gateway](providers/vercel-ai-gateway.md) | $5/month; Duration: Monthly (stops once you buy AI Gateway credits) | Lower per-model limits than the paid tier (429 on excess) · $5 monthly credit;… | ✉️ Email | ✅ | — | 10 |
| [LLMTR](providers/llmtr.md) | 9 free models, no card | Per-model daily allowance (e.g. 200K tokens/day on dated previews) | ✉️ Email | ✅ | — | 9 |
| [AIHubMix (free models)](providers/aihubmix.md) | 8 free models, no card | 5 RPM per account on most *-free routes · 100 requests/day and 1M tokens/day… | ✉️ Email | ✅ | ✅ | 8 |
| [Requesty](providers/requesty.md) | 8 free models, no card | 20 RPM on free models (60 RPM for paying orgs) · 200 requests/day (new orgs) /… | ✉️ Email | ✅ | — | 8 |
| [Hanzo AI](providers/hanzo-ai.md) | 5 free models, no card | 50 requests/day (provider's published figure) | ✉️ Email | ✅ | — | 5 |
| [Inpherio](providers/inpherio.md) | 5 free models, no card | Up to 50 calls/hour per model (each model has its own limit); one free request… | ✉️ Email | ✅ | — | 5 |
| [OrcaRouter](providers/orcarouter.md) | 5 free models, no card | 10 RPM without top-up (Hy4 preview: 50 RPM) · 50 requests/day without top-up… | ✉️ Email | ✅ | — | 5 |
| [Runcrate (free inference)](providers/runcrate.md) | Free inference on selected open models (limits shown in the dashboard) | Not published | ✉️ Email | ✅ | — | 5 |
| [BazaarLink](providers/bazaarlink.md) | 4 free models, no card | 10 RPM (20 RPM with any credit), 2 concurrent requests · 60 weighted units/day… | ✉️ Email | ✅ | — | 4 |
| [Inferbase](providers/inferbase.md) | 4 free models, no card | 100 managed requests per day · $0.50 of managed model usage per day; 5,000… | ✉️ Email | ✅ | — | 4 |
| [BeatAPI](providers/beatapi.md) 🆕 | 3 free text models for a limited time, no top-up needed | 1 successful free request/minute before the first top-up (up to 10 after) ·… | ✉️ Email | ✅ | — | 3 |
| [Kiosapi.id](providers/kiosapi-id.md) | 3 free models, no card | 5 requests/minute (free models) · 50 requests/day per account shared across… | ✉️ Email | ✅ | — | 3 |
| [Token Harbor](providers/token-harbor.md) | 3 free models, no card | 60 requests/min and 1,800/hour per account (100/min, 3,000/hour per IP) · Free… | ✉️ Email | ✅ | ✅ | 3 |
| [AnyAPI](providers/anyapi.md) 🆕 | Free plan: 100K AnyTokens per day plus all models marked (free) | Limited API calls on the Free plan (figures not published) · 100K AnyTokens/day | ✉️ Email | ✅ | — | 2 |
| [SimpleLLM](providers/simplellm.md) | 2 free models, no card | Account-specific (read via GET /v1/rate-limit) · Free-model hourly/daily… | ✉️ Email | ✅ | — | 2 |
| [CheapLLM](providers/cheapllm.md) | Free daily allowance on DeepSeek V4.1 Flash 1017 (amount not… | No per-key RPM/TPM cap; one request at a time per account | ✉️ Email | ✅ | — | 1 |
| [Synap](providers/synap.md) 🆕 | Daily free token allowance on Qwen3 Coder 30B, served on its own GPUs | 10 requests/minute per key; max 4,096 output tokens per request · 100K tokens… | ✉️ Email | ✅ | — | 1 |
| [Zro (MoonMath)](providers/zro.md) | 1 free model, no card | Daily usage allowance (amount not published) · Resets every day (Flash models… | ✉️ Email | ✅ | — | 1 |
| [Bytez](providers/bytez.md) | $1 of free credit every 4 weeks (each grant expires after 4 weeks) | 1 concurrent request (open models); 10 requests/second (closed models) ·… | ✉️ Email | ✅ | — | — |
| [AMD Radeon Cloud (Token Factory)](providers/amd-radeon-cloud.md) | 7 free models, no card | 20 RPM per account, 30 RPM per API key, 120 RPM per IP, 8 concurrent requests… | 📱 Phone | ✅ | — | 7 |
| [Munito AI](providers/munito.md) 🆕 | Free tier for new accounts with a verified phone number, when… | Daily free allowance (amount not published on the pricing page) | 📱 Phone | ✅ | ✅ | 5 |
| [Gonka Broker](providers/gonka-broker.md) | 3 free models, no card | Network limits (see docs.gonkabroker.com Limits & Quotas) · Monthly free token… | 📱 Phone | ✅ | ✅ | 3 |
| [Moark (Gitee AI)](providers/moark.md) | 3 free models, no card | 100 free calls/day per user (free experience access token) | 📱 Phone | ✅ | ✅ | 3 |
| [Sail Research](providers/sail-research.md) | $5 free credits every month (payment method attached); Duration:… | Not published | 💳 Card | ✅ | — | 6 |
| [IBM watsonx.ai (Lite plan)](providers/ibm-watsonx-ai.md) | 5 free models | About 2 requests/second (Lite) · 300,000 tokens/month + 20 CUH/month | 💳 Card | — | — | 5 |
| [Modal](providers/modal.md) | Monthly free compute credits on the Starter plan (amount on… | No per-token quota; Starter allows up to 10 concurrent GPUs | 💳 Card | — | — | 5 |
| [AxForge](providers/axforge.md) | 3M free serverless tokens every 30 days (launch offer; $0 card check) | 120 calls/minute per key for each kind of call; 1 concurrent call on free… | 💳 Card | ✅ | — | 4 |

<details>
<summary><b>🎁 One-time trial credits (28)</b>: click to expand</summary>

<br/>

A one-time credit or token grant for new accounts. Good for testing big models; not for production.

| Provider | What's free | Limits | Sign-up | OpenAI API | Anthropic API | Free models |
|---|---|---|---|---|---|---|
| [Scaleway Generative APIs](providers/scaleway-generative-apis.md) | 1M tokens (+60 min audio transcription), all serverless models;… | Organization quota in tokens/minute (see console) | ✉️ Email | ✅ | — | 19 |
| [UncensoredLabs](providers/uncensoredlabs.md) | Free trial access for new accounts (amount not published) | No daily quota published | ✉️ Email | ✅ | — | 8 |
| [Baseten](providers/baseten.md) | Free credits for new accounts (amount not published) | 15 RPM (Basic unverified); 120 RPM (Basic verified); may vary by model | ✉️ Email | ✅ | — | 7 |
| [BF16](providers/bf16.md) | Free starter credit for new accounts (amount not published) | 180 requests/minute, 3 concurrent requests | ✉️ Email | ✅ | — | 7 |
| [Fireworks AI](providers/fireworks-ai.md) | Free starter credit for new accounts (amount no longer stated by… | 10 RPM (no payment method) / up to 6,000 RPM (with card + credits) | ✉️ Email | ✅ | — | 7 |
| [AMD Token Lab](providers/amd-token-lab.md) | Free access through AMD Developer member perks (amount not published) | 20 requests/minute per key | ✉️ Email | ✅ | — | 6 |
| [Baichuan AI](providers/baichuan-ai.md) | Trial credits for new accounts (terms not published) | Not published | ✉️ Email | ✅ | — | 6 |
| [Regolo.ai](providers/regolo-ai.md) | 30-day trial, 1M tokens/day, no card; Duration: 30 days | 1M tokens per day during the 30-day trial | ✉️ Email | ✅ | — | 6 |
| [Voyage AI (embeddings & rerankers)](providers/voyage-ai.md) | First 200M tokens free per model (voyage-4 family, rerank-2.5); 50M… | Reduced until a payment method is added (Tier 1 = 2000 RPM, 2M-16M TPM) | ✉️ Email | ✅ | — | 6 |
| [Google Vertex AI express mode (Gemini Enterprise Agent Platform)](providers/google-vertex-ai-express-mode.md) | Free-tier quota access, no billing account; Duration: Up to 90 days… | Gemini 2.5 models: 10 RPM; Gemini 3 models: dynamic limits · Free-tier quotas… | ✉️ Email | — | — | 5 |
| [Jina AI (Embeddings / Reader API)](providers/jina-ai.md) | Free tokens on an auto-generated key (amount not stated on page);… | Free key: 100 RPM, 100K TPM (embeddings); IP limit 10,000 req/60s | ✉️ Email | ✅ | — | 5 |
| [VLM Run Gateway](providers/vlm-run-gateway.md) | 100 free credits on sign-up (~$1, at $0.01/credit); Duration:… | Anonymous: 10/min, 30/hr per IP; with free key: 240/min, 10,000/hr ·… | ✉️ Email | ✅ | — | 5 |
| [Qwen (Alibaba)](providers/qwen.md) | ~1M tokens per model, 90 days (Singapore; newer models only since… | 60 RPM | ✉️ Email | ✅ | — | 4 |
| [Dahl Inference](providers/dahl-inference.md) | 100M free tokens (one-time launch promotion) | No daily cap: one-time 100M token promotion | ✉️ Email | ✅ | — | 3 |
| [Friendli AI](providers/friendli-ai.md) | Trial credits at onboarding (amount not published); Duration: One-time | Tier 0: adaptive (60 RPM from Tier 1) | ✉️ Email | ✅ | — | 3 |
| [Inception Labs](providers/inception-labs.md) | 100M tokens; Duration: One-time (new accounts) | 1,000 RPM, 1M input tokens/min, 100K output tokens/min (Free Tier) · No daily… | ✉️ Email | ✅ | — | 3 |
| [Novita AI](providers/novita-ai.md) | No automatic sign-up credit; $10 per referral (both sides);… | 60 RPM | ✉️ Email | ✅ | — | 3 |
| [Wallaby](providers/wallaby.md) 🆕 | $0.50 free trial credit, no card | Not published | ✉️ Email | ✅ | ✅ | 2 |
| [HPC-AI Model APIs](providers/hpc-ai-model-apis.md) | $2 free voucher on signup ($4 with an invite code, per third-party… | Not published | ✉️ Email | ✅ | — | 1 |
| [Cerebrium](providers/cerebrium.md) | No sign-up credit shown on the pricing page (Hobby plan: free… | Pay-per-second compute | ✉️ Email | — | — | — |
| [Mixedbread](providers/mixedbread.md) 🆕 | $5 one-time credit on the free Starter plan, no card | Limited on Starter | ✉️ Email | ✅ | — | — |
| [Replicate](providers/replicate.md) | Limited free runs on select models; Duration: One-time | Varies by model | ✉️ Email | — | — | — |
| [Upstage](providers/upstage.md) | $10 sign-up credit (announced by Upstage; not shown on the pricing… | Per-second limits by usage tier (see upstage.ai/pricing) | ✉️ Email | ✅ | — | — |
| [Hyperbolic](providers/hyperbolic.md) | $1 after phone verification (Free Tier); Duration: One-time | 300 requests/minute per API key | 📱 Phone | ✅ | — | 5 |
| [Volcengine Ark (ByteDance Doubao)](providers/volcengine-ark.md) | Free trial token quota for new accounts (amount not published) | Up to 500 RPM and 1M TPM for the listed models (not guaranteed) | 📱 Phone | ✅ | — | 3 |
| [Sarvam AI](providers/sarvam-ai.md) | INR 100 free credits on signup; Duration: One-time; credits do not… | Not published | 📱 Phone | ✅ | — | 2 |
| [Cerebras](providers/cerebras.md) | $5 after adding a verified payment method (expires after 30 days);… | 5 RPM, 30K uncached / 90K total TPM, 1M tokens per hour and per day (Free… | 💳 Card | ✅ | — | 2 |
| [Tencent Cloud TokenHub](providers/tencent-cloud-tokenhub.md) | 1M free tokens per language model, once per account per model;… | Not published | 💳 Card | ✅ | — | — |

</details>

🆕 **New this month:** [AnyAPI](providers/anyapi.md) · [NovAI](providers/novai.md) · [Synap](providers/synap.md) · [BlockRun](providers/blockrun.md) · [Merkium](providers/merkium.md) · [Munito AI](providers/munito.md) · [Logfare](providers/logfare.md) · [BeatAPI](providers/beatapi.md) · [KRAFTON Raon](providers/krafton-raon.md) · [Mixedbread](providers/mixedbread.md) · [Wallaby](providers/wallaby.md)

---

## 🤖 Free models in Claude Code

Claude Code talks to the Anthropic Messages API. These free providers expose one **natively**: set three variables and go.

```bash
export ANTHROPIC_BASE_URL="https://api.z.ai/api/anthropic"   # any URL from the table below
export ANTHROPIC_AUTH_TOKEN="your-free-key"
export ANTHROPIC_MODEL="glm-4.7-flash"
claude
```

| Provider | ANTHROPIC_BASE_URL | Free limits |
|---|---|---|
| [FreeInference](providers/freeinference.md) | `https://freeinference.org/anthropic` | No published daily cap |
| [Logfare](providers/logfare.md) 🆕 | `https://logfare.ai` | Fair-use limits (figures not published) |
| [Z.AI (GLM)](providers/z-ai.md) | `https://api.z.ai/api/anthropic` | ~1 request/second (Flash models) · ~1,000 requests/day (Flash tier) |
| [OpenRouter](providers/openrouter.md) | `https://openrouter.ai/api` | 20 requests/minute · 50 requests/day (up to 1000 with $10 topup) |

Every other provider works through a small proxy, and local models work fully offline: **[full Claude Code guide →](guides/claude-code-with-free-models.md)** · [all 10 Anthropic-compatible providers →](providers/anthropic-compatible.md)

---

## 🧠 The most widely available free models

The same model on many hosts = free **failover**. [All 458 free models →](models/README.md) · [Full multi-provider table →](models/multi-provider.md)

| Model | # free providers | Max context | Vision |
|---|---|---|---|
| **Qwen3.8 27B** | 15 | 262K | — |
| **GLM 5.3 Flash** | 15 | 1M | — |
| **GPT OSS 120B** | 14 | 131K | — |
| **DeepSeek V4.1 Flash** | 14 | 1.1M | ✅ |
| **Gemma 4 31B** | 12 | 262K | — |
| **GLM 4.7 Flash** | 9 | 202K | — |
| **Gemma 4 26B** | 8 | 262K | — |
| **GLM 5.3** | 8 | 1M | — |
| **DeepSeek V4 Flash** | 7 | 1M | — |
| **Llama 3.3 70B** | 6 | 131K | — |
| **DeepSeek V4 Flash 0731** | 6 | — | — |
| **DeepSeek V4.1 Flash 1017** | 6 | 1.1M | ✅ |

**By type:** [👁️ Vision](models/vision.md) · [🔢 Embeddings & rerank](models/embeddings.md) · [🎙️ Speech & audio](models/speech-and-audio.md) · [🎨 Image & video](models/image-and-video.md)

---

## 💻 Unlimited and private: run it locally

10 tools that give you an OpenAI-compatible server on `localhost`, with no limits and no sign-up: [Ollama](https://ollama.com/) · [LM Studio](https://lmstudio.ai/) · [llama.cpp](https://github.com/ggml-org/llama.cpp) · [GPT4All](https://gpt4all.io/) · [Jan.ai](https://jan.ai/) · [Off Grid AI Desktop](https://github.com/off-grid-ai/OGAD) · [KoboldCpp](https://github.com/LostRuins/koboldcpp) · [llamafile](https://github.com/mozilla-ai/llamafile) · [Text Generation WebUI](https://github.com/oobabooga/textgen) · [BentoML](https://github.com/bentoml/BentoML). [Local guide →](local/README.md)

---

## 📚 Guides

| Guide | What you get |
|---|---|
| [🚀 Quickstart](guides/quickstart.md) | Your first free API call in 2 minutes (Python, JS, curl) |
| [🧭 Choosing a provider](guides/choosing-a-provider.md) | A decision tree: speed, context, privacy, region, card/phone |
| [🤖 Claude Code with free models](guides/claude-code-with-free-models.md) | Native Anthropic endpoints, proxies for everything else, fully offline mode |
| [🛠️ Coding tools](tools/coding-tools.md) | Cursor, Codex CLI, OpenCode, Claude Code: exact config |
| [🧱 Frameworks](guides/frameworks.md) | LangChain, LlamaIndex, CrewAI, Pydantic AI, Vercel AI SDK, LiteLLM, n8n, Dify… |
| [🔁 Failover & rate limits](guides/failover-and-rate-limits.md) | Beat HTTP 429: rotation, backoff, a LiteLLM router config |
| [🔒 Privacy & commercial use](guides/privacy-and-commercial-use.md) | Who logs your prompts, who trains on them, what you can ship |
| [❓ FAQ](guides/faq.md) | Is it really free? Why did my key stop working? And more |
| [🧪 Examples](examples/README.md) | Runnable Python, Node and curl, including an automatic failover client |

---

## 🪦 The graveyard

Free tiers die fast. **26 have ended**, most recently **Hetzner Inference API** (2026-12-08), **Arli AI** (2026-11-28), **Inferaft** (2026-11-26), **IteraCompute** (2026-11-25), **Ollama Cloud** (2026-11-21), **Mistral (La Plateforme)** (2026-11-21). [See them all →](changelog/graveyard.md) · [Full change log (259 entries) →](changelog/free-tier-changes.md)

---

## 🌐 More from @RitOnchain

| | What it is | Best pages |
|---|---|---|
| **[hft.md](https://hft.md/)** | Quant finance and the maths behind AI in interactive 3D: 21 lessons, 94 formulas, interview bank | [Course](https://hft.md/learn/) · [Formulas](https://hft.md/formulas/) · [Questions](https://hft.md/questions/) · [1,569 AI prompts](https://hft.md/prompts/) |
| **[quants.md](https://quants.md/)** | The library of Claude Code components: MCP servers, skills, agents, hooks, commands | [MCP servers](https://quants.md/mcps/) · [Skills](https://quants.md/skills/) · [Agents](https://quants.md/agents/) · [Starter stacks](https://quants.md/collections/) |
| **[awesome-claude-trading](https://github.com/RitOnchain/awesome-claude-trading)** | Learn quant trading with Claude: 44 strategies, 13 runnable backtests, 100 prompts | [Learning map](https://github.com/RitOnchain/awesome-claude-trading/blob/main/learning-map/README.md) |
| **[100x-claude-engineer](https://github.com/RitOnchain/100x-claude-engineer)** | A Claude Code plugin: code like a team of 100 senior engineers | [Install](https://github.com/RitOnchain/100x-claude-engineer#install) |

---

## 🙌 Contribute

Found a new free API, a changed limit or a dead link? [Open an issue](https://github.com/RitOnchain/awesome-free-ai-apis/issues/new/choose) or send a PR: edit one entry in [`data/providers.json`](data/providers.json), run `python scripts/build.py`, done. Rules in [CONTRIBUTING.md](CONTRIBUTING.md). In Claude Code, `/add-provider <url>` does it for you.

## ⭐ Support

If this helped you, **star the repo** (it helps others find it) and **[follow @RitOnchain on 𝕏](https://x.com/intent/follow?screen_name=RitOnchain)** for new free AI APIs, models and Claude tricks almost every day.

## ⚖️ License & disclaimer

Code: MIT. Written content and data: CC BY 4.0. Share it, remix it, just credit **@RitOnchain** with a link back. See [LICENSE](LICENSE) and [DISCLAIMER.md](DISCLAIMER.md). Free tiers change without notice; always check the provider's own terms before relying on one. Use free tiers fairly: please don't abuse them, or we all lose them.

Unofficial community project. Not affiliated with or endorsed by Anthropic or any provider listed. Claude is a trademark of Anthropic, PBC; other names are trademarks of their owners.

---

> [!TIP]
> **Free limits change every week.** I post new free AI APIs, models and Claude tricks almost every day on 𝕏: **[follow @RitOnchain](https://x.com/intent/follow?screen_name=RitOnchain)**. Learn the maths behind AI and quant in 3D at **[hft.md](https://hft.md)** · Claude Code tools at **[quants.md](https://quants.md)**

**[🏠 Home](README.md)** · **[🔑 Providers](providers/README.md)** · **[🧠 Models](models/README.md)** · **[🤖 Claude Code](guides/claude-code-with-free-models.md)** · **[🚀 Quickstart](guides/quickstart.md)** · **[💻 Local](local/README.md)** · **[🪦 Graveyard](changelog/graveyard.md)**

[![Follow @RitOnchain](https://img.shields.io/badge/Follow-@RitOnchain-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/intent/follow?screen_name=RitOnchain) [![Star](https://img.shields.io/github/stars/RitOnchain/awesome-free-ai-apis?style=for-the-badge&logo=github&label=Star&color=D97757)](https://github.com/RitOnchain/awesome-free-ai-apis)

<sub>Made by [@RitOnchain](https://x.com/RitOnchain) · [hft.md](https://hft.md) · [quants.md](https://quants.md) · Last verified 2026-12-10 · Found a change? [Open an issue](https://github.com/RitOnchain/awesome-free-ai-apis/issues/new/choose)</sub>
