# Qwen (Alibaba) open-weight models and roadmap: state as of 5 December 2026

Source-quality legend used below: **[OFFICIAL]** = Qwen/Alibaba (HF model card, Alibaba Cloud press blog/docs, official X); **[HF]** = Hugging Face staff blog/evals; **[INDEP]** = independent evaluator (Artificial Analysis, Arena, Mercor, Plotly); **[SECONDARY]** = press/blogs; **[COMMUNITY]** = GitHub issues, HF discussions, user reports. Note: the qwen.ai blog pages (Qwen4-Max, Flash-Next) are JS-rendered and could not be read directly; official wording was taken from HF model cards and the Alibaba Cloud press blog instead.

## Q1. Which open-weight Qwen models exist as of 5 Dec 2026 (approx. 20B–400B, plus the relevant larger ones), what are their specs, and what is new from September to December 2026?

### Takeaway
Three Qwen generations matter for a local user. The newest is **Qwen4-35B-A3B** (open, Apache-2.0, released 4 Dec 2026, about 57B stored parameters including a 20B n-gram table). Next is the August 2026 **Qwen3.8** open trio: **Flash-Next** (125B + 51B n-gram + 4B MTP, 6B active, Qwen Community License), **27B dense** (Apache-2.0) and the **2.4T-A95B** "Max" weights (custom licence, not runnable locally). Behind those are the spring 2026 **Qwen3.5/3.6** open models (397B-A17B, 122B-A10B, 35B-A3B, 27B, Qwen3.6-35B-A3B, Qwen3.6-27B, Qwen3-Coder-Next 80B-A3B). Between September and December 2026 the only new open-weight Qwen release I found is Qwen4-35B-A3B (4 Dec). Everything else in that window (Qwen3.8-Max-0902, Max-Prime, Omni-Flash, Qwen4-Max) is API-only.

### Cited Findings

#### (a) Released open weights: Qwen4 generation
- **Qwen4-35B-A3B**, released **4 Dec 2026**: [OpenRouter](https://openrouter.ai/qwen/qwen4-35b-a3b); [HF blog, 4 Dec 2026](https://huggingface.co/blog/qwen4); [Neurohive](https://neurohive.io/en/news/qwen4-35b-a3b-open-model). Alibaba's Model Studio docs describe it as the open-source version of the flagship series, released in December 2026 (paraphrase) — [Alibaba Cloud Model Studio](https://www.alibabacloud.com/help/en/model-studio/qwen4-35b-a3b).
  - **Size [OFFICIAL]:** 35B total (main), 3B active, plus a 20B n-gram embedding and a 2B MTP. The Safetensors metadata lists 57B params. — [HF model card](https://huggingface.co/Qwen/Qwen4-35B-A3B)
    - **Discrepancy on active params:** the HF blog says "~35B main parameters and ~3.8B active parameters per token" plus "~20.5B Per-Layer N-gram Embedding (PLE) parameters", and the Hub listing shows "57B" — [HF blog](https://huggingface.co/blog/qwen4). The card and [Artificial Analysis](https://artificialanalysis.ai/models/qwen4-35b-a3b) both say 3B active.
  - **Architecture [OFFICIAL]:** 40 layers, hidden dimension 2048, vocabulary 248,320 (padded). Layout is 10 × (3 × (Gated DeltaNet → MoE) → 1 × (Qwen Sparse Attention → MoE)).
    - Gated DeltaNet: 32 V heads / 16 QK heads, head dimension 128.
    - QSA: 16 Q / 2 KV heads, head dimension 256, RoPE dimension 64. The indexer is MQA with 4 query heads and 1 key head; the budget is 512 blocks or 2,048 tokens.
    - MoE: 256 experts, 8 routed + 1 shared active, expert intermediate dimension 512.
    - N-gram (PLE) embedding: 10,000,000 bigrams/trigrams at layer 2.
    - Gated residual: 4 branches, bottleneck rank 256. MTP: 1 layer, trained with multi-step objectives.
    - Source: [HF model card](https://huggingface.co/Qwen/Qwen4-35B-A3B)
    - Additional detail: each token reads 16 rows of the PLE table, and each token starts as four copies of a 2,048-dim embedding (four residual streams) — [HF blog](https://huggingface.co/blog/qwen4)
  - **Context [OFFICIAL]:** 1,048,576 tokens native. Artificial Analysis lists a 984k context on the Alibaba API. — [HF model card](https://huggingface.co/Qwen/Qwen4-35B-A3B); [AA](https://artificialanalysis.ai/models/qwen4-35b-a3b)
  - **Modalities:** text, image and video in; text out. Video is sampled at 2 fps; the ViT uses 16×16 patches with 2×2 merge. — [HF blog](https://huggingface.co/blog/qwen4)
  - **Licence:** Apache-2.0 — [HF model card](https://huggingface.co/Qwen/Qwen4-35B-A3B)
  - **Reasoning control:** `reasoning_effort` = xhigh / high (default) / low / off; `enable_thinking=False` is the same as "off" — [HF model card](https://huggingface.co/Qwen/Qwen4-35B-A3B)
  - **Hosted price:** Qwen Cloud $0.06 in / $0.36 out per 1M tokens — [Neurohive](https://neurohive.io/en/news/qwen4-35b-a3b-open-model); [AA](https://artificialanalysis.ai/models/qwen4-35b-a3b). OpenRouter lists $0.04 / $0.30 — [OpenRouter](https://openrouter.ai/qwen/qwen4-35b-a3b)
  - **Pre-release leaks:** a Medium post (~30 Nov) called it a "checkpoint sighting" — [Medium](https://medium.com/data-science-in-your-pocket/qwen4-35b-a3b-leaked-f38b781c9c89). OrcaRouter reported its spec in a withdrawn AMD pull request — [OrcaRouter](https://www.orcarouter.ai/blog/qwen4-35b-a3b-leak)

#### (a) Released open weights: Qwen3.8 generation (August 2026)
- **Qwen3.8-Flash-Next** [OFFICIAL card]
  - **Licence:** qwen-community-1.0, not Apache.
  - **Size:** HF shows 180B BF16 = 125B language model + 51B n-gram embedding + 4B MTP; 6B active.
  - **Architecture:** 48 layers, hidden dimension 2560. Layout is 12 × (3 × (Gated DeltaNet → MoE) → 1 × (Qwen Sparse Attention → MoE)); the card says QSA replaces the earlier Gated Attention pairing.
    - Gated DeltaNet: 48 V / 16 QK heads.
    - QSA: 24 Q / 2 KV heads, head dimension 256; budget 512 blocks or 2,048 tokens.
    - MoE: 512 experts, 10 routed + 1 shared, expert intermediate dimension 640.
    - N-gram embedding: 20,000,000 bigram/trigram entries at layer 2.
    - Gated residual: 4 branches, rank 320. MTP: 1 layer.
  - **Context:** 262,144 native, up to 1,000,000 with YaRN (factor 4.0). The card warns that static YaRN can hurt short-text quality.
  - **Modalities:** text, image and video in.
  - **Reasoning:** `reasoning_effort` defaults to xhigh; medium and low also accepted.
  - Source: [HF model card](https://huggingface.co/Qwen/Qwen3.8-Flash-Next)
  - **Release date conflict:** 26 Aug 2026 per [Wikipedia](https://en.wikipedia.org/wiki/Qwen) (citing Reuters for the simultaneous API Qwen3.8-Flash); 24 Aug per [Codersera](https://codersera.com/blog/qwen-3-8-model-lineup-2026/); 28 Aug per [Yotta Labs](https://www.yottalabs.ai/post/qwen-4-27b-release-date-specs-hardware-what-is-known-2026).
  - **Training cost:** reportedly 1/9 of the predecessor's — [Wikipedia](https://en.wikipedia.org/wiki/Qwen) (Reuters-sourced per the page)
  - **Total-size accounting:** 176B excluding the MTP head per [InferenceX/SemiAnalysis](https://inferencex.semianalysis.com/model/qwen-3-8-flash-next); about 180B including MTP per [kingy.ai](https://kingy.ai/blog/qwen3-8-flash-next-hardware-requirements-vram-vllm/). The n-gram design is described as a revival of DeepSeek's "Engram" idea (Jan 2026 paper) — [pasqualepillitteri.it](https://pasqualepillitteri.it/en/news/12941/qwen3-8-flash-next-ngram-en)
  - **Technical report:** "On the Design of Qwen3.8-Next Architecture: Evaluation, Efficiency, and Training Stability" — [arXiv 2608.30320](https://arxiv.org/pdf/2608.30320)
  - **Positioning:** the HF Qwen4 blog says Qwen4-35B-A3B follows "the architectural preview in Qwen3.8-Flash-Next" — [HF blog](https://huggingface.co/blog/qwen4). Yotta Labs quotes it as "an experimental preview of the architecture that will underpin Qwen4" — [Yotta Labs](https://www.yottalabs.ai/post/qwen-4-27b-release-date-specs-hardware-what-is-known-2026)
- **Qwen3.8-27B**
  - **Official X post:** "A native multimodal dense model. With just 27B parameters, it outperforms Qwen3.7-Plus overall … 262K native context, easily extendable to 1M tokens" — [Qwen on X](https://x.com/Alibaba_Qwen/status/2088280182356611304)
  - **Licence:** Apache-2.0 — [Wikipedia](https://en.wikipedia.org/wiki/Qwen)
  - **Release date conflict:** 14 Aug 2026 per [Wikipedia](https://en.wikipedia.org/wiki/Qwen); 13–14 Aug per [Yotta Labs](https://www.yottalabs.ai/post/qwen-4-27b-release-date-specs-hardware-what-is-known-2026); 5 Aug per [Codersera](https://codersera.com/blog/qwen-3-8-model-lineup-2026/). An LLM-Stats post dated 12 Aug says the 27B weights were "not yet published", which supports 13–14 Aug — [LLM Stats](https://llm-stats.com/blog/research/qwen3-8-max-open-weights)
  - **Specs:** 64 layers, dense, text/image/video in — [Codersera](https://codersera.com/blog/qwen-3-8-model-lineup-2026/)
  - **Relation to the open Max:** it adds the image input and non-thinking mode that the 2.4T open release omits — [Wikipedia](https://en.wikipedia.org/wiki/Qwen)
- **Qwen3.8-2.4T-A95B** (open "Max" weights, 12 Aug 2026): covered in Q3. It is far too large for local use.

#### (a) Released open weights: earlier 2026 models still relevant
- **Qwen3.6-35B-A3B**
  - **Release:** 2 Apr 2026 per [NYU Shanghai RITS](https://rits.shanghai.nyu.edu/ai/qwen3-6-35b-a3b-alibaba-open-sources-a-frontier-class-agentic-coder/); "Apr 2026, Apache 2.0" per [Wikipedia](https://en.wikipedia.org/wiki/Qwen). The first open Qwen3.6 model.
  - **Specs:** 256 experts, 8 routed + 1 shared; 262,144 native context, about 1,010,000 extended.
  - **Vendor scores:** SWE-bench Verified 73.4, AIME26 92.7. The card compares it against Qwen3.5-27B and Gemma4-31B.
  - Source: [HF card (via search)](https://huggingface.co/Qwen/Qwen3.6-35B-A3B)
- **Qwen3.6-27B:** dense, open weights, released 22 Apr 2026 — [Epoch AI](https://epoch.ai/models/qwen3-6-27b); [NYU RITS](https://rits.shanghai.nyu.edu/ai/qwen3-6-27b-a-dense-27b-model-that-beats-a-397b-moe-on-coding). Apache-2.0 — [Unsloth GGUF card](https://huggingface.co/unsloth/Qwen3.6-27B-GGUF). An official FP8 variant also exists — [Alibaba Cloud blog](https://www.alibabacloud.com/blog/qwen-3-6-27b-flagship-level-coding-in-a-27b-dense-model_603063)
- **Qwen3.5-397B-A17B:** open weights, 16 Feb 2026 — [Wikipedia](https://en.wikipedia.org/wiki/Qwen)
- **Qwen3.5 "medium" series** (Qwen3.5-122B-A10B, Qwen3.5-35B-A3B, Qwen3.5-27B dense): released together on 24 Feb 2026 — [NYU RITS](https://rits.shanghai.nyu.edu/ai/qwen-3-5-medium-series-frontier-ai-that-fits-on-your-gpu/). Apache-2.0 on HF and ModelScope — [VentureBeat](https://venturebeat.com/technology/alibabas-new-open-source-qwen3-5-medium-models-offer-sonnet-4-5-performance). The 27B has 262,144 native context, extensible to about 1,010,000 — [HF card](https://huggingface.co/qwen/Qwen3.5-27B)
- **Qwen3-Coder-Next:** 2 Feb 2026 — [Wikipedia](https://en.wikipedia.org/wiki/Qwen)
  - **Specs:** 80B total, 3B active, built on Qwen3-Next-80B-A3B-Base (hybrid attention + MoE); 256K context; Apache-2.0; official GGUF and FP8 builds.
  - **Vendor claim:** over 70% on SWE-bench Verified.
  - Sources: [Gigazine](https://www.gigazine.net/gsc_news/en/20260204-alibaba-qwen3-coder-next); [arXiv 2603.00729](https://arxiv.org/abs/2603.00729); [official GGUF repo](https://huggingface.co/Qwen/Qwen3-Coder-Next-GGUF)
  - This is the most recent dedicated open **coder** model I found. There is no Qwen3.8-Coder or Qwen4-Coder.
- **No open Qwen3.7.** Qwen3.7-Max and Qwen3.7-Plus are proprietary — [VentureBeat](https://venturebeat.com/ai/alibabas-qwen3-7-plus-supports-text-video-and-imagery-inputs-at-low-cost-of-0-4-1-6-per-1m-token-but-its-proprietary/); [Tech Insider](https://tech-insider.org/qwen3-7-max-launch-2026/). Qwen3.7-Flash (27 Jul 2026) is listed as "Closed weights" — [Epoch AI](https://epoch.ai/models/qwen3-7-flash). The Flash-Next card's comparison table lists Qwen3.7-Plus as 397B total / 17B active — [HF Flash-Next card](https://huggingface.co/Qwen/Qwen3.8-Flash-Next)
- **VL and Omni:** since Qwen3.5 the main models are natively multimodal (image and video in), so there are no separate "-VL" open models in this period. The audio-capable Omni line is proprietary: Qwen3.5-Omni (Apr 2026) and Qwen3.8-Omni-Flash (18 Sep 2026) — [Wikipedia](https://en.wikipedia.org/wiki/Qwen). The last open Omni/VL releases listed are Qwen3-Omni and Qwen3-VL (Sep 2025) — [Wikipedia](https://en.wikipedia.org/wiki/Qwen)

#### API-only Qwen models (context, not open)
- **Qwen3.8 API models:**
  - Qwen3.8-Max (early Aug) and Qwen3.8-Max-0902 (2 Sep 2026).
  - Qwen3.8-Max-Prime (23 Sep 2026), a higher-throughput tier.
  - Qwen3.8-Flash (26 Aug), described as "Flash-Next plus production features".
  - Qwen3.8-Omni-Flash (21 Sep per Codersera; 18 Sep per Wikipedia) and Qwen3.8-Omni-Flash-Realtime.
  - Sources: [Codersera](https://codersera.com/blog/qwen-3-8-model-lineup-2026/); [Wikipedia](https://en.wikipedia.org/wiki/Qwen)
- **Qwen4-Max:** 16 Nov 2026, API-only (see Q3).

#### Timeline, September to December 2026 (open and closed)
- **2 Sep:** Qwen3.8-Max-0902 (API) — [Codersera](https://codersera.com/blog/qwen-3-8-model-lineup-2026/)
- **18 or 21 Sep:** Qwen3.8-Omni-Flash (API) — [Wikipedia](https://en.wikipedia.org/wiki/Qwen); [Codersera](https://codersera.com/blog/qwen-3-8-model-lineup-2026/)
- **22 Sep, Apsara:** Alibaba named four Qwen4 tiers (Max, Plus, Flash, 27B). Liu Dayiheng said Qwen4 is in training on a new-generation architecture — [Yotta Labs](https://www.yottalabs.ai/post/qwen-4-27b-release-date-specs-hardware-what-is-known-2026). Details in Q4.
- **23 Sep:** Qwen3.8-Max-Prime (API) — [Codersera](https://codersera.com/blog/qwen-3-8-model-lineup-2026/)
- **3 Oct (article date):** Strata, a third-party MIT-licensed local engine for Flash-Next — [aiidelist](https://aiidelist.com/blog/what-is-strata-qwen)
- **6 Nov:** official Qwen X teaser "The becoming begins." — [Yotta Labs](https://www.yottalabs.ai/post/qwen-4-max-vs-plus-vs-flash-vs-27b-tiers-2026)
- **7 Nov:** stealth model "Qoduck" appeared in Alibaba's Qoder IDE. It is speculated to be a Qwen4 preview; unconfirmed — [Yotta Labs](https://www.yottalabs.ai/post/qwen-4-max-vs-plus-vs-flash-vs-27b-tiers-2026)
- **11 Nov:** qwen4-max-preview opened (some secondary sources say 12 Nov) — [Yotta Labs](https://www.yottalabs.ai/post/qwen-4-max-vs-plus-vs-flash-vs-27b-tiers-2026)
- **16 Nov:** Qwen4-Max general availability (API-only), with the official statement that "open-weight, smaller-scale models from the Qwen4 series will soon be released" — [Alibaba Cloud press blog](https://www.alibabacloud.com/blog/alibaba-unveils-qwen4-max-new-ai-teammate-for-work-creativity-and-discovery_603783)
- **20 Nov:** Inkling 2 Mini from Thinking Machines (non-Qwen competitor; see Q5)
- **25 Nov:** Manifold market "open weights for a Qwen 4 model on HF by 25 Nov" resolved NO — [Manifold](https://manifold.markets/Terminator2/will-alibaba-publish-open-weights-f)
- **4 Dec:** Qwen4-35B-A3B open weights (Apache-2.0) — [HF blog](https://huggingface.co/blog/qwen4)

#### Local-running notes (GGUF sizes, engines)
- **Qwen4-35B-A3B checkpoints:** BF16, FP8, OMLX/MLX and GGUF. The official ggml-org GGUFs are Q4_K_M, Q6_K and Q8_0. With MTP speculative decoding (`--spec-draft-n-max 3`), llama.cpp gave a 22% generation speed-up on an Apple M5 at Q4 — [HF blog](https://huggingface.co/blog/qwen4)
- **Qwen4-35B-A3B file sizes and memory:**
  - GGUF Q4_K_M is 32.9 GB and Q8_0 is 49 GB.
  - Per Unsloth, it needs 21–25 GB at 4-bit and 41 GB at 8-bit, because the n-gram table does not need to be resident.
  - Neurohive's editors estimate about 36 GB for Q4_K_M with a 128K cache, and about 2.7 GB of KV cache at 128K.
  - Speed per Unsloth (4-bit): 175 tok/s on an RTX 5090 and 91 on an M5 Max; with MTP, 224 and 118.5.
  - Source: [Neurohive](https://neurohive.io/en/news/qwen4-35b-a3b-open-model)
- **Qwen4-35B-A3B engine support:**
  - The official card lists SGLang, vLLM, TokenSpeed and Transformers for serving, and llama.cpp, Ollama, Unsloth, mlx-vlm, LiteRT-LM, Docker Model Runner, LM Studio and Jan for local use — [HF model card](https://huggingface.co/Qwen/Qwen4-35B-A3B)
  - Listings exist for Ollama ([`qwen4:35b-a3b`](https://ollama.com/library/qwen4:35b-a3b)) and [LM Studio](https://lmstudio.ai/models/qwen/qwen4-35b-a3b).
  - I found no statement that Strata supports Qwen4 (the Strata article covers only Flash-Next) — [aiidelist](https://aiidelist.com/blog/what-is-strata-qwen)
- **Qwen3.8-27B:** Q4_K_M is about 18 GB and fits a 24 GB GPU; Ollama tags `qwen3.8:27b` and `qwen3.8:27b-mlx` (~18 GB) — [Codersera](https://codersera.com/blog/qwen-3-8-model-lineup-2026/)
- **Qwen3.8-Flash-Next on 64 GB RAM + 12–16 GB VRAM:** sources disagree.
  - **Workable only at very low bit-widths, with the n-gram table on SSD:**
    - Getoffgridai: 1-bit is 37.6 GB and 2-bit is 50.7 GB in memory, plus a 28.8 GB n-gram table on disk — [getoffgridai](https://getoffgridai.co/articles/how-to-run-qwen-3-8-flash-next-in-2026-64gb-mac-or-cloud/)
    - ComputingForGeeks calls 64 GB "the bare floor". Its 1-bit run fit only with mmap paging; IQ2_XS peaked at 62.6 GiB and Q2_K_XL at 68.5 GiB — [ComputingForGeeks](https://computingforgeeks.com/run-qwen3-8-flash-next-locally/)
  - **A poor fit:** ZimaSpace rates 16–24 GB GPU + 64 GB RAM poorly — [ZimaSpace](https://shop.zimaspace.com/blogs/tech-ai-hub/qwen3-8-flash-next-locally-ram-vram-nvme)
  - **User report:** about 18 tok/s with llama.cpp on a 5070 Ti + 64 GB RAM — [HF discussion #46](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/discussions/46)
  - **Windows RAM saturation:** reported with 64 GB, with `--no-mmap` suggested as a fix — [llama.cpp discussion #28588](https://github.com/ggml-org/llama.cpp/discussions/28588)
- **Strata (third-party, MIT, Windows/Linux)**
  - **Design:** the GPU holds attention, shared experts, the head, the KV cache and a cache of hot experts. RAM holds the remaining routed experts, computed on the CPU. The SSD holds the 28.8 GB n-gram table, memory-mapped.
  - **Recommended hardware:** 12 GB+ VRAM, 48–64 GB+ RAM, about 80 GB of disk (NVMe).
  - **Project-reported speeds** (RTX 5070 12 GB + Ryzen 5 7600 + 64 GB, short context): Q2_0 about 94 tok/s, IQ2_XS about 79, IQ3_XXS about 62, IQ3_S about 53; prefill above 1,000 tok/s.
  - **Quant sizes and quality** (task average; BF16 = 93.12):

    | Quant | Resident | Total download | Task average |
    |---|---|---|---|
    | Q2_0 | 37.6 GB | 66.4 GB | 89.07 |
    | IQ2_XS | 39.2 GB | 68.0 GB | 89.16 |
    | IQ3_XXS | 47.0 GB | 75.8 GB | 92.57 |
    | IQ3_S | 54.8 GB | 83.6 GB | 93.26 |

  - **Limitations:** single-user, not macOS-first, and sensitive to RAM, PCIe and SSD speed.
  - Source: [aiidelist, 3 Oct 2026](https://aiidelist.com/blog/what-is-strata-qwen)
  - **N-gram reads:** 16 rows (about 5 KiB) per token. A consumer Samsung 980 Pro came within ±1.6% of Optane on median decode — [Toolhalla](https://toolhalla.ai/blog/qwen3-8-ngram-nvme-vs-optane-rtx-5090)
  - **Versions:** v0.1.39 decodes faster with byte-identical output — [LinuxCompatible](https://www.linuxcompatible.org/story/strata-v0139-runs-125b-local-ai-faster-without-changing-one-byte/). Since v0.2.16 it runs its own kernels rather than llama.cpp/ggml — [atomic.chat](https://atomic.chat/blog/guides/strata-llm-inference-engine)

### Inferences
- The Qwen4 open line is the Flash-Next architecture (Gated DeltaNet + QSA + gated 4-branch residual + n-gram embedding + MTP), scaled down. The Qwen4 card cites a "Qwen3.8-Next" technical report from August 2026, and both models share the same layer pattern. Qwen4-35B-A3B differs by being native 1M context (no YaRN), using half the n-gram entries (10M vs 20M), and having half the experts (256 vs 512).
- **For a 64 GB RAM + 12 GB VRAM laptop:**
  - Qwen4-35B-A3B at Q4 (about 33–36 GB file, of which the n-gram table does not need to be in VRAM) is a comfortable fit with MoE/CPU offload in a recent llama.cpp.
  - Qwen3.8-27B dense at Q4 (about 18 GB) will spill out of 12 GB VRAM and run much slower.
  - Flash-Next is borderline: it needs a 2–3-bit quant plus the n-gram table on NVMe. Strata's reference machine (12 GB RTX 5070 + 64 GB) is in the same hardware class as the laptop, so its numbers are the most relevant ones, but laptop GPU and power limits will lower throughput.
- The Qwen3.5/3.6 open models (27B, 35B-A3B, 122B-A10B) remain usable baselines, but their Qwen3.8/Qwen4 successors exceed them on vendor numbers. The comparison is indirect: the vendor tables compare against Qwen3.7-Plus, not against Qwen3.5/3.6.

### Gaps
- I could not read official qwen.ai blog text (JS-rendered), including the Flash-Next and Qwen4 posts. Release-date conflicts for Flash-Next (24/26/28 Aug) and Qwen3.8-27B (5/13/14 Aug) remain unresolved.
- I did not review the Qwen Community License 1.0 terms for Flash-Next (commercial limits).
- I did not confirm whether Qwen3.8-27B uses the hybrid Gated DeltaNet/attention layout; Wikipedia says "architecture not stated".
- I found no laptop-class (12 GB VRAM) speed reports for Qwen4-35B-A3B.
- I found no evidence on whether Strata, Ollama or LM Studio builds can keep the Qwen4 n-gram table on disk or in RAM separately.
- No Qwen3.8/Qwen4 dedicated coder model and no open Omni model has been released in 2026, as far as I could find.

## Q2. Qwen4-35B-A3B: official benchmarks vs Qwen3.8-Flash-Next and Qwen3.8-27B, independent evaluations, known issues and early local reports

### Takeaway
Qwen positions Qwen4-35B-A3B as roughly equal to the much larger Flash-Next. It is better on agentic coding (DeepSWE 61.8 vs 58.7; NL2Repo 51.7 vs 48.1) and clearly better than Qwen3.8-27B. Artificial Analysis independently gives it **25** on the Intelligence Index v5.0.2, which is #1 of 17 open models of 4–40B. That compares with Flash-Next 28, Qwen3.8-27B 20, Inkling 2 Mini 20 and Qwen4-Max 43. It is far cheaper and faster than the 27B but very verbose. It trails Flash-Next on hard knowledge and science (HLE-Diamond 11.1% vs 16.3%; GPQA 86.9 vs 91.7). On day one, local use needs a very recent llama.cpp (the "unknown pre-tokenizer 'qwen4'" error affects older builds).

### Cited Findings

#### Official/vendor benchmark chart
The chart on the [HF card](https://huggingface.co/Qwen/Qwen4-35B-A3B) and [HF blog](https://huggingface.co/blog/qwen4) is an image. The numbers below were transcribed by [Neurohive](https://neurohive.io/en/news/qwen4-35b-a3b-open-model). Columns: Qwen4-35B-A3B / Qwen3.8-Flash-Next / Qwen3.8-27B / Inkling 2 Mini.

| Benchmark | Q4-35B-A3B | Flash-Next | 3.8-27B | Inkling 2 Mini | Measured by (per card footnotes / Neurohive) |
|---|---|---|---|---|---|
| DeepSWE v1.1 | 61.8 | 58.7 | 42.2 | 48.2 | Qwen |
| NL2Repo | 51.7 | 48.1 | 42.3 | 41.8 | not stated (Qwen) |
| Terminal-Bench 4.1 | 21.2 | 24.2 | 5.6 | 5.6 | Artificial Analysis |
| FrontierCode-AA 2.0 | 16.1 | 27.1 | 14.9 | 15.1 | Artificial Analysis |
| Work360 | 42.9 | 43.7 | 37.1 | 30.4 | Qwen in-house |
| APEX-Agents v1.1 | 59.0 | 61.0 | 47.5 | 50.9 | Mercor leaderboard |
| AA-Briefcase v1.1 (Elo) | 1486 | 1567 | 1391 | 1263 | Artificial Analysis |
| AutomationBench-AA | 57.9 | 55.9 | 48.2 | 41.8 | Artificial Analysis |
| HealthBench Professional | 47.4 | 34.8 | 29.8 | 45.7 | not stated |
| GPQA | 86.9 | 91.7 | 89.2 | 86.9 | not stated |
| ChartoGraphy | 27.8 | 24.6 | 27.8 | 22.1 | not stated (run with min_pixels 4096×32×32 per card) |
| VideoIndex | 52.9 | 51.4 | 51.9 | 44.0 | not stated |

- The card's footnotes attribute Terminal-Bench 4.1, FrontierCode-AA 2.0, AA-Briefcase and AutomationBench-AA to Artificial Analysis; APEX-Agents to the Mercor leaderboard; and Work360 to Qwen's internal benchmark — [HF model card](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- The HF blog says it is "comparable to the much larger Qwen 3.8 Flash Next, or even better in some tasks" — [HF blog](https://huggingface.co/blog/qwen4)
- Qwen says it beats Inkling 2 Mini and Qwen3.8-27B "in most benchmarks" — [emergent.sh](https://emergent.sh/news/alibaba-releases-open-weight-qwen4-35b-a3b-1m)
- **[HF] community evals** on the Hub (HF Jobs via Inference Providers): DeepSWE 61.8; GPQA Diamond 86.9; Terminal-Bench 4.1 21.2; "Physical engineering last exam" 24.8 (Codex harness) and 27.7 (Harbor terminus-2, 150-turn cap) — [HF model card](https://huggingface.co/Qwen/Qwen4-35B-A3B)

#### Reference: vendor numbers for Flash-Next vs Qwen3.8-27B
From the [Flash-Next HF card](https://huggingface.co/Qwen/Qwen3.8-Flash-Next) [OFFICIAL]. Columns: Flash-Next / 27B / Qwen3.7-Plus (397B-A17B) / DeepSeek-V4-Flash-0731 (284B-A13B) / Claude-Opus-4.6 (Max).
- **Coding and agentic:**
  - DeepSWE 1.1: 58.7 / 42.2 / 16.5 / 54.4 / –
  - SWE-bench Pro: 62.5 / 61.7 / 55.8 / 56.0 / 53.4
  - SWE-bench Multilingual: 81.0 / 73.8 / 75.8 / – / 77.5
  - NL2Repo: 48.1 / 42.3 / 41.1 / 54.2 / 47.6
  - Toolathlon Verified: 73.5 / 67.1 / 50.6 / 70.3 / –
  - LiveCodeBench v6: 91.9 / 90.3 / 89.6 / 90.6 / 88.8
- **Work and office:**
  - CoWorkBench: 73.9 / 70.7 / 65.1 / 45.1 / 68.2
  - JobBench: 55.7 / 33.4 / 27.6 / 41.3 / 36.6
- **Instruction following and knowledge:**
  - IFBench: 81.3 / 79.5 / 79.1 / 79.2 / 62.5
  - GPQA Diamond: 91.7 / 89.2 / 90.3 / 90.8 / 91.3
  - HLE: 35.9 / 30.8 / 34.7 / 33.8 / 40.0
- **Vision (Flash-Next / 27B):**
  - AndroidWorld: 84.5 / 81.9
  - RealWorldQA: 88.5 / 85.9
  - LVBench: 76.6 / 72.4
  - ERQA: 72.3 / 65.5
  - MathVision (with code interpreter): 95.7 / 94.6

#### Independent: Artificial Analysis (AA), Intelligence Index v5.0.2
- **Qwen4-35B-A3B (xhigh):**
  - Index score 25, rank #1 of 17 open-weights models of 4B–40B; the median for that class is 11.
  - Individual benchmarks: AA-Briefcase 1485; AutomationBench-AA 57.9%; Terminal-Bench 4.1 21.2%; FrontierCode-AA 2.0 16.1%; HLE-Diamond 11.1%; GDP.pdf 15.6%; CritPt v2 hard 13.5%; MLCR-AA 5.6%; MMMU-Pro 76%.
  - AA-Omniscience: accuracy 18.93%, non-hallucination rate 79.56%.
  - Speed: 225 tok/s output; time to first answer token 22.79 s (open-weights median 7.84 s); 15.2 min per index task.
  - Tokens: 175M output tokens to run the index (median 95.9M), verbosity rank #16 of 16.
  - Cost: $0.55 per task.
  - Source: [AA model page](https://artificialanalysis.ai/models/qwen4-35b-a3b)
  - Neurohive's snapshot has slightly different values (Briefcase 1486, 218 tok/s, 15.7 min), likely an earlier read — [Neurohive](https://neurohive.io/en/news/qwen4-35b-a3b-open-model)
- **AA comparison figures** (via [Neurohive](https://neurohive.io/en/news/qwen4-35b-a3b-open-model)):

  | Metric | Qwen4-35B-A3B | Flash-Next | Qwen3.8-27B |
  |---|---|---|---|
  | HLE-Diamond | 11.1% | 16.3% | 15.3% |
  | Non-hallucination rate | 79.6% | 53.2% | 71.4% |
  | Cost per task | $0.55 | $0.57 | $3.53 |
  | Time per task | 15.7 min | 29.1 min | 28.2 min |
  | API speed | 218 tok/s | 85 tok/s | 65 tok/s |

  - On AA-AgentPerf-Local, an agent session took 2.4 min on an RTX 5090, vs 4.4 min for Qwen3.8-27B.
  - For context, Kimi K3.1 Pro leads all open models at 47.
- **Flash-Next AA page:**
  - Index score 28, #13 of 36; "above average" among open models over 150B (median 24).
  - Individual benchmarks: GPQA Diamond 92.3%; HLE 38.0%; Terminal-Bench 2.1 86.1%; SciCode 50.6%; MMMU-Pro 79%.
  - Non-hallucination rate 53.23%.
  - 156M output tokens ("very verbose"); 87 tok/s; time to first answer token 65.04 s; $0.57 per task.
  - Source: [AA Flash-Next page](https://artificialanalysis.ai/models/qwen3-8-flash-next)

#### Other independent tests and Arena
- **Plotly data-analysis bench:** 34 of 43 (79%), at about $0.15 per run — [Plotly](https://plotly.com/blog/qwen4-35b-a3b-plotly-data-analytics-bench/)
- **LMArena:** I found no entry for Qwen4-35B-A3B. Arena results found for other Qwen models:
  - Qwen4-Max: #6 on Code Arena WebDev and Image-to-WebDev (see Q3).
  - Qwen3.8-27B reportedly "ranks first among open models in Arena's Image-to-WebDev test" (headline only; I could not open the article) — [RuntimeWire](https://runtimewire.com/article/alibaba-qwen3-8-27b-arena-image-to-webdev-qwen4-preview)
- **HF throughput (BF16, single H200):** vLLM about 330 tok/s for one request and about 2,660 tok/s across 64 concurrent requests; SGLang about 260 and 2,180 — [HF blog](https://huggingface.co/blog/qwen4)

#### Known issues
- **[OFFICIAL] card notes:**
  - A higher presence penalty can cause language mixing.
  - Lower reasoning effort can increase total latency and token use in multi-turn agentic tasks.
  - The Jinja chat template can produce different token IDs from the reference tokenizer, which needs `trust_remote_code` and `tiktoken`.
  - Default video preprocessing is conservative; raising `longest_edge` improves long-video performance.
  - Custom `fps` video sampling is supported only in vLLM.
  - Source: [HF model card](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- **[COMMUNITY] older llama.cpp builds fail to load:**
  - Older builds reject it with "unknown pre-tokenizer type 'qwen4'"; one older binary had only an experimental "qwen4exp" architecture — [llama-swap #1406](https://github.com/mostlygeek/llama-swap/issues/1406)
  - Upstream support arrived in llama.cpp PR #33626 — [aiagentskit](https://aiagentskit.com/blog/qwen4-35b-a3b-guide/). One project needed a pin bump to b12977 — [gglib #2338](https://github.com/mmogr/gglib/issues/2338). The same gglib issue says a bump alone still leaves the thinking levels, MTP head and 1M window unserved.
- **[COMMUNITY] integration bugs:**
  - Windows `llama-server` crashes silently on longer Chinese prompts (UD-Q3_K_XL); English prompts work — [llama.cpp #33789](https://github.com/ggml-org/llama.cpp/issues/33789)
  - DFlash draft conversion fails for Qwen4 targets — [llama.cpp #33728](https://github.com/ggml-org/llama.cpp/issues/33728)
  - Clients that send the Qwen3 "medium" effort level are rejected, because the Qwen4 template has no "medium" — [rs-gallium #373](https://github.com/fpt/rs-gallium/issues/373)
  - The MTP ships as a "sidecar GGUF" for speculative decoding — [nurl #2616](https://github.com/nurl-lang/nurl/issues/2616)
- **[COMMUNITY] early local reports:**
  - Unsloth's 4-bit GGUF is about 36 GB, larger than expected. Unsloth's Daniel Han replied: "It's engram, so technically you just need the non engram amount."
  - A user with an RTX 5070 Ti (about 13.8 GB free VRAM) first got the "qwen4" pre-tokenizer error, then ran it after building llama.cpp himself.
  - Unsloth staff advised updating Unsloth and llama.cpp.
  - Source: [Unsloth GGUF discussion #3](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF/discussions/3)
  - An abliterated (uncensored) 36 GB GGUF already exists — [llama.cpp discussion #33684](https://github.com/ggml-org/llama.cpp/discussions/33684)

### Inferences
- On agentic coding and office automation, Qwen4-35B-A3B roughly matches Flash-Next at about a third of the stored size and half the active parameters. On knowledge-heavy and science reasoning (GPQA, HLE, FrontierCode) Flash-Next is still clearly stronger. On a local machine that can run both, Flash-Next keeps an edge in "raw intelligence" (AA 28 vs 25), and Qwen4-35B-A3B wins on speed and hallucination rate.
- Its much higher non-hallucination rate (79.6% vs 53.2%) is a material practical advantage over Flash-Next for factual Q&A.
- Verbosity (175M tokens, #16 of 16) will make local runs slow in wall-clock terms despite the 3B active parameters. Using `reasoning_effort=low` or `off` is worth testing, though the card warns that lower effort can raise total latency in multi-turn agent tasks.
- Several of the "independent" numbers in Qwen's chart are AA-run benchmarks that Qwen cites. They match AA's own page (21.2, 16.1, 57.9), which adds credibility.

### Gaps
- The exact official chart values exist only as an image; the table above relies on Neurohive's transcription. The AA-run and HF-run rows match independent pages.
- There are no LMArena text or vision scores for Qwen4-35B-A3B yet (released one day before this snapshot).
- I retrieved no r/LocalLLaMA threads; community reports come from GitHub and HF discussions.
- I found no measured tok/s on a 12 GB-VRAM laptop or with partial CPU offload.

## Q3. Was Qwen3.8-Max released with open weights (size, comparison)? And what are the key facts on Qwen4-Max?

### Takeaway
Yes. Qwen3.8-Max was opened as **Qwen3.8-2.4T-A95B** on 12 Aug 2026: 2.4T total, about 95B active, text-only, thinking-only, 262K native context, under a custom licence with revenue thresholds. Wikipedia calls it the second most powerful open-weights LLM at that date, after Kimi K3. **Qwen4-Max** (GA 16 Nov 2026) is **API-only**: 2.4T total, 71B active, reportedly plus a 328B n-gram embedding, 1M context, native vision. It scores 43 on AA's Intelligence Index and debuted at #6 on Arena's WebDev boards.

### Cited Findings

#### Qwen3.8-Max (open weights as Qwen3.8-2.4T-A95B)
- **Timeline:**
  - 19 Jul 2026: preview, with an announced intent to release weights, reported by Bloomberg.
  - 3 Aug: cloud API.
  - 12 Aug: open weights as Qwen3.8-2.4T-A95B.
  - Source: [Wikipedia](https://en.wikipedia.org/wiki/Qwen)
  - 12 Aug is confirmed by [LLM Stats](https://llm-stats.com/blog/research/qwen3-8-max-open-weights); Codersera says 8 Aug — [Codersera](https://codersera.com/blog/qwen-3-8-model-lineup-2026/)
- **Specs:**
  - About 2.4T total, about 95B active; 512 experts (10 routed + 1 shared).
  - A Qwen3.5-family hybrid of Gated DeltaNet + MoE + Gated Attention, without QSA or n-gram embedding.
  - Open weights: 262,144 native context (about 1.01M extended), text-only, thinking required-on.
  - API: 1M context, text/image/video, optional thinking, built-in tools.
  - Distributed on HF and ModelScope; runs on vLLM, SGLang, TokenSpeed and Transformers.
  - Source: [LLM Stats](https://llm-stats.com/blog/research/qwen3-8-max-open-weights). Codersera gives 92 layers — [Codersera](https://codersera.com/blog/qwen-3-8-model-lineup-2026/)
- **Licence:** custom "Qwen3.8-Max License", not Apache.
  - Model-as-a-Service and AI-assistant businesses with more than $50M trailing-12-month revenue need a separate licence.
  - Products with more than 100M MAU or more than $20M monthly revenue must display the model name.
  - Internal use is exempt.
  - Source: [LLM Stats](https://llm-stats.com/blog/research/qwen3-8-max-open-weights); [Wikipedia](https://en.wikipedia.org/wiki/Qwen)
- **Vendor benchmarks, Qwen3.8-Max vs Qwen3.7-Max** (unverified by LLM Stats):
  - Terminal-Bench 2.1: 86.6 vs 74.5
  - SWE-bench Pro: 67.7 vs 60.6
  - PaperBench: 93.0 vs 64.8
  - CoWorkBench: 74.8 vs 64.6
  - IFBench: 82.8 vs 79.1
  - GPQA Diamond: 92.6 vs 92.4
  - MRCR v2 256K 8-needle: 92.9 vs 86.7
  - Source: [LLM Stats](https://llm-stats.com/blog/research/qwen3-8-max-open-weights)
- **Ranking:** "Second most powerful open-weights LLM … released by that date, after Kimi K3" — [Wikipedia](https://en.wikipedia.org/wiki/Qwen). Qwen3.8-Max (0902) is rated 1485 on the LMArena text board from about 41k votes (aggregator) — [LLM Stats LMArena](https://llm-stats.com/benchmarks/lmarena-text)
- **API price:** $2 in / $6 out per 1M tokens — [LLM Stats](https://llm-stats.com/blog/research/qwen3-8-max-open-weights)
- **Local use:** serving a 2.4T MoE is "not a laptop experiment" — [LLM Stats](https://llm-stats.com/blog/research/qwen3-8-max-open-weights)

#### Qwen4-Max (API-only)
- **Release and specs [OFFICIAL]:** GA on 16 Nov 2026 (Hangzhou dateline).
  - 2.4T total, 71B active per token, "about 25% fewer than Qwen3.8-Max at the same 2.4T scale".
  - Sparse MoE "with upgrades to attention, residual connections, and embeddings"; 1M context; native vision.
  - On QwenCloud Token Plan and API, QwenWork and QwenStudio.
  - Source: [Alibaba Cloud press blog](https://www.alibabacloud.com/blog/alibaba-unveils-qwen4-max-new-ai-teammate-for-work-creativity-and-discovery_603783)
- **N-gram embedding:** an additional 328B, per Alibaba's 17 Nov enterprise post as relayed by [Layer3Labs](https://www.layer3labs.io/guides/qwen-4-explained) and [Yotta Labs](https://www.yottalabs.ai/post/qwen-4-max-vs-plus-vs-flash-vs-27b-tiers-2026). The press blog itself does not mention n-gram parameters.
- **Architecture:** Gated DeltaNet, Qwen Sparse Attention, Gated Residual and N-gram embedding — [Layer3Labs](https://www.layer3labs.io/guides/qwen-4-explained)
- **Preview:** 11 Nov as `qwen4-max-preview`, retired after 25 Nov — [Yotta Labs](https://www.yottalabs.ai/post/qwen-4-max-vs-plus-vs-flash-vs-27b-tiers-2026); [Layer3Labs](https://www.layer3labs.io/guides/qwen-4-explained)
- **Price:**
  - $1.50 in / $4.50 out per 1M tokens (Singapore); $1.413 / $4.24 in other regions; cache hit $0.075.
  - Output limits: 131,072 tokens without thinking, 262,144 with thinking.
  - Source: [Layer3Labs](https://www.layer3labs.io/guides/qwen-4-explained); [Alibaba Cloud press blog](https://www.alibabacloud.com/blog/alibaba-unveils-qwen4-max-new-ai-teammate-for-work-creativity-and-discovery_603783)
- **Vendor claims:**
  - Beats Qwen3.8-Max on Work360 (52.69 vs 47.74 per Layer3Labs), with 35% fewer tokens at High effort and about 60% lower cost per task — [Alibaba Cloud press blog](https://www.alibabacloud.com/blog/alibaba-unveils-qwen4-max-new-ai-teammate-for-work-creativity-and-discovery_603783); [Layer3Labs](https://www.layer3labs.io/guides/qwen-4-explained)
  - Agents' Last Exam, Vals Index, JobBench and Chartography are cited without numbers — [Alibaba Cloud press blog](https://www.alibabacloud.com/blog/alibaba-unveils-qwen4-max-new-ai-teammate-for-work-creativity-and-discovery_603783)
- **[INDEP] results:**
  - AA Intelligence Index 43, the highest Alibaba model on AA — [AA](https://artificialanalysis.ai/models/qwen4-35b-a3b); [AA Flash-Next page](https://artificialanalysis.ai/models/qwen3-8-flash-next)
  - Arena (16 Nov, preliminary): #6 on Code Arena WebDev with 1,750 (+74 over Qwen3.8-Max-0902's 1,676), and #6 on Image-to-WebDev with 1,674 — [Digg summary of Arena announcement](https://digg.com/ai/cku9qn3q). Alibaba also cites "6th on Code Arena" — [Alibaba Cloud press blog](https://www.alibabacloud.com/blog/alibaba-unveils-qwen4-max-new-ai-teammate-for-work-creativity-and-discovery_603783)
- **Weights:** none released for Qwen4-Max — [Yotta Labs](https://www.yottalabs.ai/post/qwen-4-max-vs-plus-vs-flash-vs-27b-tiers-2026). Wikipedia's table lists its licence as "to be determined" — [Wikipedia](https://en.wikipedia.org/wiki/Qwen)

### Inferences
- Qwen3.8 set a precedent of opening a Max-class flagship about 9 days after the API launch (3 Aug → 12 Aug), under a restrictive licence. Qwen4-Max has not followed after 19 days (16 Nov → 5 Dec), and nothing official suggests it will.
- Qwen4-Max's 71B-active / 328B-n-gram design shows the n-gram-table approach scales from 20B (Qwen4-35B-A3B) through 51B (Flash-Next) to 328B (Max). Any future open Qwen4 mid-size model will likely carry such a table, so its file size will exceed what "A-xB" naming suggests.

### Gaps
- I could not read the qwen.ai Qwen4-Max launch post or the 17 Nov enterprise post directly; the 328B n-gram figure is second-hand.
- I found no LMArena text-board score for Qwen4-Max.
- I found no independent AA score for Qwen3.8-Max (2.4T) beyond the Wikipedia ranking statement.

## Q4. Which open Qwen4 models are announced or reported as upcoming (27B, Flash, Plus, coder, VL), with what sizes, dates and credibility? Is a ~100–200B open Qwen4 coming?

### Takeaway
Official: Alibaba (16 Nov) promised "open-weight, smaller-scale models from the Qwen4 series … soon". The Qwen4-35B-A3B card (4 Dec) says "the Qwen4 open model series is now on its way". So more open Qwen4 models are officially expected, but none has a name, size or date. At Apsara (22 Sep) Alibaba named four tiers: Max, Plus, Flash and 27B. Per secondary reports, the 27B was described as the open-weights tier for local deployment. **No source, official or credible, commits to an open ~100–200B Qwen4 (e.g., an open Qwen4-Flash).** That remains speculation based on the Qwen3.8-Flash-Next precedent. No Qwen4-Coder, VL or Omni has been announced.

### Cited Findings

#### (b) Officially announced
- **Alibaba press release, 16 Nov 2026 (verbatim):** "Open-weight, smaller-scale models from the Qwen4 series will soon be released to developers worldwide." No names, sizes or dates — [Alibaba Cloud press blog](https://www.alibabacloud.com/blog/alibaba-unveils-qwen4-max-new-ai-teammate-for-work-creativity-and-discovery_603783)
- **Qwen4-35B-A3B model card, 4 Dec:** "the Qwen4 open model series is now on its way". It refers to Qwen4-Max as the series flagship and names no further open models — [HF model card](https://huggingface.co/Qwen/Qwen4-35B-A3B). The HF blog makes no statement about upcoming Qwen4 models — [HF blog](https://huggingface.co/blog/qwen4)
- **Apsara, 22 Sep 2026** (some coverage says 23 Sep):
  - Alibaba showed four Qwen4 tiers, Max, Plus, Flash and a 27B, with no specs, licence or dates.
  - Qwen LLM lead **Liu Dayiheng** said Qwen4 is in training on a new-generation architecture and will be released "very soon", and that Qwen4.5 and Qwen5 would follow at 5–10 trillion parameters.
  - Source: [Yotta Labs (Nov 24)](https://www.yottalabs.ai/post/qwen-4-27b-release-date-specs-hardware-what-is-known-2026); [Yotta Labs tiers](https://www.yottalabs.ai/post/qwen-4-max-vs-plus-vs-flash-vs-27b-tiers-2026)
  - A headline from Pillitteri: "Alibaba unveils Qwen 4 and a 10 trillion parameter roadmap" — [pasqualepillitteri.it](https://pasqualepillitteri.it/en/news/17552/qwen-4-alibaba-apsara-en) (page returned 403; headline only)
  - Other coverage: [Versely](https://www.versely.studio/blog/qwen-4-announced-at-apsara-2026); [NewsZest: "4 Models Named, 0 Open Weights Confirmed"](https://www.newszest.in/2026/11/qwen4-4-models-named-0-open-weights.html)
- **Qwen4-27B:** described at Apsara as the open-weights tier for local deployment, per Yotta Labs' second-hand account. It is unknown whether it stays dense or adopts the sparse + n-gram design — [Yotta Labs tiers](https://www.yottalabs.ai/post/qwen-4-max-vs-plus-vs-flash-vs-27b-tiers-2026). It had no weights, model card or date at the Qwen4-Max launch — [BetterClaw](https://www.betterclaw.io/blog/qwen-4-vs-qwen-3-8)
- **Qwen4-Plus and Qwen4-Flash:** named on stage with no specs or open-weight commitment. Yotta Labs calls Max, Plus and Flash "API models" and notes that Plus has never shipped as open weights — [Yotta Labs](https://www.yottalabs.ai/post/qwen-4-27b-release-date-specs-hardware-what-is-known-2026); [Yotta Labs tiers](https://www.yottalabs.ai/post/qwen-4-max-vs-plus-vs-flash-vs-27b-tiers-2026)
- **Qwen4-Coder:** "Not announced"; nothing was shown at Apsara — [Yotta Labs tiers](https://www.yottalabs.ai/post/qwen-4-max-vs-plus-vs-flash-vs-27b-tiers-2026)

#### (c) Rumoured or reported (lower credibility)
- **"Qwen4 next week":** attendees at an Alibaba Cloud event in Amsterdam (29 Oct) reported an executive saying this; unconfirmed by Alibaba — [Yotta Labs](https://www.yottalabs.ai/post/qwen-4-27b-release-date-specs-hardware-what-is-known-2026)
  - In practice Max arrived on 16 Nov, about 2.5 weeks later.
  - A separate headline, "Alibaba Teases Qwen4 Lineup at Apsara, Due Next Week", proved too early — [emergent.sh](https://emergent.sh/news/alibaba-teases-qwen4-lineup-apsara-due-next)
- **Yotta Labs timing estimate:** based on the Qwen3.8 cadence (27B about 10 days after the flagship), Yotta Labs guessed Qwen4-27B weights "a week or two" after Max GA. This is explicitly an estimate, and as of 5 Dec the 27B has not appeared — [Yotta Labs](https://www.yottalabs.ai/post/qwen-4-27b-release-date-specs-hardware-what-is-known-2026)
- **Yotta Labs Qwen4-27B hardware projection** (assuming dense): about 54 GB BF16, about 27 GB FP8, about 16 GB at 4-bit — [Yotta Labs](https://www.yottalabs.ai/post/qwen-4-27b-release-date-specs-hardware-what-is-known-2026)
- **Qwen4-Flash shape:** Yotta Labs speculates it will resemble Flash-Next (125B total / 6B active / 262K) "with the experimental label removed". It labels this an inference, not a Qwen4 fact — [Yotta Labs tiers](https://www.yottalabs.ai/post/qwen-4-max-vs-plus-vs-flash-vs-27b-tiers-2026)
- **"Qoduck" stealth model** in the Qoder IDE (7 Nov): testers suspect a Qwen4 preview; Alibaba has not said what it is — [Yotta Labs tiers](https://www.yottalabs.ai/post/qwen-4-max-vs-plus-vs-flash-vs-27b-tiers-2026)
- **Prediction market:** Manifold's "Qwen 4 open weights on HF by 25 Nov" resolved NO — [Manifold](https://manifold.markets/Terminator2/will-alibaba-publish-open-weights-f)
- **The 35B-A3B leak track record:** the AMD-PR leak and the "checkpoint sighting" preceded the 4 Dec release and matched its name — [OrcaRouter](https://www.orcarouter.ai/blog/qwen4-35b-a3b-leak); [Medium](https://medium.com/data-science-in-your-pocket/qwen4-35b-a3b-leaked-f38b781c9c89)

### Inferences
- **Most likely next open Qwen4 model: the 27B.** It was named on stage at Apsara as the local/open tier, and the official "open model series is on its way" wording implies more than one open model. The Qwen3.x pattern of shipping 27B dense alongside 35B-A3B points the same way. I found no date.
- **A ~100–200B open Qwen4 ("Flash" class):** plausible given precedent. Qwen3.8-Flash-Next shipped open weights with a parallel API "Qwen3.8-Flash", and Qwen3.5 shipped 122B-A10B. But it is unannounced and unreported by any credible source, so treat it as speculation. If it comes, it would likely be under a non-Apache "community" licence, as Flash-Next was.
- Qwen4-Plus being opened is unlikely by precedent (Plus tiers have always been API-only).

### Gaps
- I found no primary transcript or video of the Apsara 2026 keynote; the tier list and the 27B "open-weights" description are second-hand (Yotta Labs and others).
- One search summary claimed that Hugging Face Transformers code references a "Qwen4-27B" as of 3 Dec. I could not trace this to a specific source or PR, so it is unverified.
- I found no official statement on Qwen4 VL, Omni or Coder variants, or on licences for future Qwen4 open models.

## Q5. How do these Qwen models compare on benchmarks with the best non-Qwen open models of similar size?

### Takeaway
The available comparisons are limited and mostly vendor-made. In the 20–40B class, Qwen4-35B-A3B leads all 17 open models of 4–40B on AA (25 vs a class median of 11). Its closest new rival, Thinking Machines' **Inkling 2 Mini** (26.4B / 3.4B active, Apache-2.0, 20 Nov 2026), scores 20, and Qwen's chart shows Qwen4 ahead on most tasks. In the 100–300B class, Qwen's card shows Flash-Next ahead of **DeepSeek-V4-Flash-0731** (284B / 13B active) on most agentic and coding benchmarks, though DeepSeek wins NL2Repo. AA places Flash-Next at 28, above the >150B open median of 24 but well below the top open model, Kimi K3.1 Pro (47).

### Cited Findings
- **Inkling 2 Mini (Thinking Machines Lab)**
  - Open weights, Apache-2.0; 26.4B total / 3.4B active; multimodal MoE (text + image in); up to 1M context — [LM Studio](https://lmstudio.ai/models/thinkingmachines/inkling-2-mini); [Thinking Machines model card](https://www.thinkingmachines.ai/model-card/inkling-2-mini/)
  - A "looped" design that reuses layers 6–17 across three passes, for 48 layer visits per token — [HF blog (raw)](https://raw.githubusercontent.com/huggingface/blog/main/inkling2mini.md)
  - Released 20–21 Nov 2026 — [letsdatascience](https://letsdatascience.com/news/thinking-machines-lab-releases-inkling-2-mini-an-open-weight-170080f4); [aiindigo](https://aiindigo.com/arena/event/thinkingmachines-thinking-machines-lab-opens-inkling-2-mini-weights-with-1m-token-context-20261121)
  - One Ollama listing gives 5.4B active, conflicting with the card's 3.4B.
- **Qwen4-35B-A3B vs Inkling 2 Mini** (vendor chart, via Neurohive):
  - DeepSWE: 61.8 vs 48.2
  - NL2Repo: 51.7 vs 41.8
  - Terminal-Bench 4.1 (AA): 21.2 vs 5.6
  - APEX-Agents (Mercor): 59.0 vs 50.9
  - AA-Briefcase: 1486 vs 1263
  - HealthBench Professional: 47.4 vs 45.7
  - GPQA: 86.9 vs 86.9
  - AA Intelligence Index: 25 vs 20
  - Source: [Neurohive](https://neurohive.io/en/news/qwen4-35b-a3b-open-model)
- **AA class standing:** Qwen4-35B-A3B is #1 of 17 open-weights models of 4B–40B, with a class median of 11 — [AA](https://artificialanalysis.ai/models/qwen4-35b-a3b). Kimi K3.1 Pro leads all open models at 47 — [Neurohive](https://neurohive.io/en/news/qwen4-35b-a3b-open-model)
- **Flash-Next vs DeepSeek-V4-Flash-0731** (284B total / 13B active) [vendor table]:

  | Benchmark | Flash-Next | DeepSeek-V4-Flash-0731 |
  |---|---|---|
  | DeepSWE 1.1 | 58.7 | 54.4 |
  | SWE-bench Pro | 62.5 | 56.0 |
  | NL2Repo | 48.1 | **54.2** |
  | CoWorkBench | 73.9 | 45.1 |
  | JobBench | 55.7 | 41.3 |
  | Toolathlon Verified | 73.5 | 70.3 |
  | IFBench | 81.3 | 79.2 |
  | GPQA Diamond | 91.7 | 90.8 |
  | HLE | 35.9 | 33.8 |
  | LiveCodeBench v6 | 91.9 | 90.6 |

  - Agents' Last Exam pass@1: 24.3 vs 25.2 (DeepSeek ahead).
  - Source: [HF Flash-Next card](https://huggingface.co/Qwen/Qwen3.8-Flash-Next)
- **Flash-Next on AA:** Intelligence Index 28, #13 of 36; "above average" vs the >150B open-weights median of 24 — [AA Flash-Next page](https://artificialanalysis.ai/models/qwen3-8-flash-next)
- **Qwen3.6-35B-A3B card** compares against Gemma4-31B, among others (self-reported). I did not retrieve the specific numbers — [HF card](https://huggingface.co/Qwen/Qwen3.6-35B-A3B)

### Inferences
- In the "fits on a 64 GB laptop" class (about 25–60B stored, 3–4B active), Qwen4-35B-A3B currently looks like the strongest open model on AA's composite. Inkling 2 Mini is smaller (26.4B stored; a search summary said about 20 GB in Ollama and "runs on any 32 GB Mac", but I could not attribute that to a specific page, possibly [this Ollama listing](https://essamamdani.com/ai-models/ollama-inkling-2-mini)) and may suit tighter memory budgets.
- In the about 100–300B sparse class, Flash-Next beats DeepSeek-V4-Flash on most of Qwen's own agentic and coding tables. These are vendor-chosen benchmarks, so other researchers' DeepSeek-side and independent numbers should be weighed against them.

### Gaps
- I did not obtain AA Intelligence Index scores for DeepSeek-V4-Flash, gpt-oss-120b, GLM, MiniMax, Nemotron or Mistral open models to rank Flash-Next precisely within the 100–300B class. AA's page shows a rank (#13 of 36) without the comparison pool.
- I did not find an independent head-to-head (AA or Arena) of Qwen4-35B-A3B vs Gemma-class or gpt-oss-class models with exact numbers.
- A claim that Inkling 2 Mini "matches Qwen3.8-27B (xhigh) on AA's index with ~2.8× less compute" appeared in search summaries without a traceable source.
