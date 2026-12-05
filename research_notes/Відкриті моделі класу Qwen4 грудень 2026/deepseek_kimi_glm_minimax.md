# Open-weight models of DeepSeek, Moonshot AI (Kimi), Zhipu AI / Z.ai (GLM) and MiniMax — state as of 5 December 2026

Reference class for comparison (from the assignment): Qwen3.8-Flash-Next (125B total / 6B active, Aug 2026), Qwen4-35B-A3B (Dec 2026), DeepSeek V4-Flash (284B / 13B active, Apr 2026).
Conventions: "vendor" = number published by the model's own lab; "independent" = third party (Artificial Analysis, LMArena aggregators, community). Status labels: (a) RELEASED, (b) OFFICIALLY ANNOUNCED / PENDING, (c) RUMOURED / REPORTED. All dates 2026 unless stated. Many secondary sources in this space are SEO blogs; where a figure comes only from such a source it is marked "(secondary)".

## 1. DeepSeek: V4 / V4-Flash / V4.1-Flash / "1017" / R-series / distilled models / V5–R3

### Takeaway
DeepSeek's open models in the target class are V4-Flash (284B total / 13B active, MIT, launched 24 Apr; re-post-trained "0731" build on 31 Jul) and its successor line V4.1-Flash (10 Sep) → **V4.1-Flash-1017 (17 Oct 2026)** — the latter is what "deepseek 1017 flash" refers to. V4.1-Flash is "Flash" by active parameters and price (8B prefill / 16B decode active; $0.30/$1.20 per 1M tokens) but is far larger in total size (552B backbone + 196B "Engram" memory; ~763B in the HF file), natively multimodal, MIT. No R-series, V5 or R3 model has been released or officially announced; V5 exists only as press/analyst rumour.

### Cited Findings

#### (a) RELEASED — timeline from the official API changelog
- 2026-04-24: DeepSeek-V4 launch — `deepseek-v4-pro` and `deepseek-v4-flash` in the API (OpenAI ChatCompletions and Anthropic interfaces); legacy `deepseek-chat` / `deepseek-reasoner` discontinued on 2026-07-24, pointing until then to the non-thinking / thinking modes of `deepseek-v4-flash` — [DeepSeek API changelog](https://api-docs.deepseek.com/updates/)
- 2026-07-31: V4-Flash update ("0731") — "keeps the same model architecture and size as DeepSeek-V4-Flash-Preview, and was only re-post-trained"; official API in public beta; Responses API / Codex support. Vendor scores: Terminal Bench 2.1 82.7, NL2Repo 54.2, CyberGym 76.7, DeepSWE 54.4, Toolathlon-verified 70.3, Agents' Last Exam 25.2, AutomationBench (Public) 25.1, DSBench-Hard 59.6 — [DeepSeek API changelog](https://api-docs.deepseek.com/updates/)
- 0731 weights appeared on Hugging Face on 31 Jul 2026 under MIT (secondary) — [morphllm](https://www.morphllm.com/deepseek-v4-flash); [HF community blog](https://huggingface.co/blog/ResterChed/deepseek-v4-flash-official-release)
- 2026-08-13: V4-Pro GA update ("0813"); thinking effort low/high/max for both V4-Pro and V4-Flash; off-peak prices at half of peak from 16 Aug — [DeepSeek API changelog](https://api-docs.deepseek.com/updates/)
- 2026-08-21: `deepseek-v4-flash-vision-exp` (experimental vision, API); text ability "on par with the official DeepSeek-V4-Flash"; vendor: Terminal Bench 2.1 83.9, DeepSWE 59.3, NL2Repo 57.7, ZeroBench (Pass@5) 35.0; open-weight status not stated — [DeepSeek API changelog](https://api-docs.deepseek.com/updates/)
- 2026-09-10: DeepSeek-V4.1-Flash released, API name `deepseek-flash`: "the smallest model in our new architecture family, with native multimodal visual understanding". V4 Flash and V4 Flash Vision Exp "have been retired"; their aliases are temporarily routed to V4.1 Flash; prices reduced; V4-Pro API continues after 14 Sep with billing unchanged — [DeepSeek API changelog](https://api-docs.deepseek.com/updates/)
- 2026-10-17: DeepSeek-V4.1-Flash-1017, "an upgrade of V4.1 Flash", same name `deepseek-flash`; "The API calling method and pricing remain unchanged"; DeepSeek also opened its in-house search API (indexing "hundreds of billions of web pages") — [DeepSeek API changelog](https://api-docs.deepseek.com/updates/)
- 2026-11-13: no new model — a suite of application APIs for `deepseek-flash` (web search tool, deep-thinking search, file input, URL reading, safety parameter) plus standalone Search/Fetch, OCR, ASR and TTS APIs — [DeepSeek API changelog](https://api-docs.deepseek.com/updates/)

#### (a) V4-Flash (284B) — official model card facts
- Sizes: V4-Flash(-Base) 284B total / 13B activated; V4-Pro(-Base) 1.6T / 49B; all 1M context. Instruct weights are FP4 (MoE experts) + FP8 mixed; Base weights FP8 mixed. License MIT for repo and weights. HF metadata shows 291B — [HF deepseek-ai/DeepSeek-V4-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash)
- Architecture: hybrid Compressed Sparse Attention (CSA) + Heavily Compressed Attention (HCA); at 1M context V4-Pro needs ~27% of single-token FLOPs and 10% of KV cache vs V3.2; Manifold-Constrained Hyper-Connections (mHC); Muon optimizer; >32T pre-training tokens; modes Non-think / Think High / Think Max (≥384K context recommended for Max); no Jinja chat template (Python `encoding` folder) — [HF V4-Flash card](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash)
- Vendor (DeepSeek) instruct scores, V4-Flash Non-think / High / Max: MMLU-Pro 83.0/86.4/86.2; GPQA Diamond 71.2/87.4/88.1; HLE 8.1/29.4/34.8; LiveCodeBench 55.2/88.4/91.6; Codeforces –/2816/3052; SWE-bench Verified 73.7/78.6/79.0; SWE-bench Pro 49.1/52.3/52.6; SWE Multilingual 69.7/70.2/73.3; Terminal Bench 2.0 49.1/56.6/56.9; BrowseComp –/53.5/73.2; MRCR 1M 37.5/76.9/78.7; MCPAtlas 64.0/67.4/69.0; Toolathlon 40.7/43.5/47.8; GDPval-AA Elo (Max) 1395 — [HF V4-Flash card](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash)
- For context, V4-Pro Max (vendor): SWE Verified 80.6, SWE Pro 55.4, Terminal Bench 2.0 67.9, GPQA 90.1, HLE 37.7, Codeforces 3206. DeepSeek states V4-Flash-Max approaches Pro on reasoning with a larger thinking budget but trails on pure knowledge and the most complex agentic workflows — [HF V4-Flash card](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash)
- Base model (vendor): V4-Flash-Base MMLU-Pro 68.3 (V3.2-Base 65.5, V4-Pro-Base 73.5), HumanEval 69.5, LongBench-V2 44.7 — [HF V4-Flash card](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash)

#### (a) V4.1-Flash (10 Sep) — official model card facts
- Parameters: 552B backbone + 196B Engram conditional memory (accessed sparsely by token lookup) + a from-scratch DeepSeek-ViT vision encoder (size not given); HF file listing shows 763B. Activated: **8B per token in prefill, 16B in decode**. MoE: 1 shared + 384 routed experts per layer, 6 routed active — [HF deepseek-ai/DeepSeek-V4.1-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash)
- Architecture: 40-layer Causal Encoder-Decoder (20-layer causal encoder + 20-layer decoder; decoder's global KV projected from final encoder states); CSA2 (Full/Reindex/Reuse modes); Hierarchical Sparse Indexer; FP4 (E2M1) main KV cache ≈890 bytes/token (~1/4 of V4-Flash); "SWA Bounded Replay" cuts persistent KV to ~1/8 of V4-Flash; Single-Pass mHC; DSpark speculative decoding; 45T multimodal pre-training tokens from scratch, context extended to 1M at 34T tokens; reasoning effort adjustable 1–100; MIT — [HF V4.1-Flash card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash)
- Engram = conditional memory for n-grams up to four tokens — [Unsloth V4.1-Flash guide](https://unsloth.ai/docs/models/deepseek-v4.1-flash)
- Vendor scores at max effort, V4.1-Flash vs V4-Flash (DeepSeek's table): GPQA Diamond 90.9 vs 89.9; HLE 36.8 (39.1 text-only) vs 37.8 (text-only); Codeforces 3471 vs 3289; MathArena Apex 65.6 vs 58.6; Terminal-Bench 2.1 90.6 vs 82.7; Terminal-Bench 3.0 30.0 vs 7.6; DeepSWE v1.1 74.2 vs 54.4; NL2Repo 64.0 vs 54.2; CyberGym 88.1 vs 76.7; SEC-Bench Pro 62.8 vs 30.9; HLE w/ tools 63.9 vs 51.5; AutomationBench 54.8 vs 37.7; Agents' Last Exam 31.8 vs 25.2 — [HF V4.1-Flash card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash). (Minor inconsistency: the changelog lists NL2Repo-Bench 65.4 for V4.1-Flash — [changelog](https://api-docs.deepseek.com/updates/).)
- Same table, rivals (as reported by DeepSeek): Kimi "K3" GPQA 92.9, HLE 43.5, DeepSWE 67.5, Terminal-Bench 3.0 17.7; GLM-5.3 GPQA 88.1, DeepSWE 66.9, AutomationBench 48.8; Opus-5.0 DeepSWE 74.0; GPT-5.6 Sol DeepSWE 73.0. V4.1-Flash leads that table on Terminal-Bench 2.1, DeepSWE, CyberGym, AutomationBench and ALE; others lead many rows — [HF V4.1-Flash card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash)
- Base (vendor): V4.1-Flash-Base MMLU-Pro 74.1 (> V4-Pro-Base 73.5), HumanEval 79.4, GSM8K 93.0, DocVQA 95.6, SimpleQA-Verified 42.3 (V4-Pro-Base 55.2) — [HF V4.1-Flash card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash)
- Artificial Analysis model page: 552B total / 16B active; 216 tok/s output (Max), 209 tok/s (non-reasoning); time to first answer token 34.09 s (Max) / 0.79 s (non-reasoning); $0.30 input / $1.20 output per 1M, 98% cache discount, blended $0.18; released 10 Sep 2026; 1M context; MIT; page flags it as superseded by 1017 — [Artificial Analysis](https://artificialanalysis.ai/models/deepseek-v4-1-flash)

#### (a) V4.1-Flash-1017 — the "deepseek 1017 flash"
- HF card: "minor update" to V4.1-Flash improving reasoning, coding, agentic and visual benchmarks while reducing execution time and output length; MIT; safetensors total 763B; 1M context recommended, max tokens ≥256K, temperature 1.0 / top-p 1.0; 272 quantizations listed on the Hub — [HF deepseek-ai/DeepSeek-V4.1-Flash-1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017)
- Vendor scores (1017 / V4.1-Flash / K3 / GLM-5.3 / GPT-5.6 Sol / Opus 5): HLE w/o tools 42.6 (44.0 text-only) / 36.8 / 43.5 / 42.0 / 44.5 / 56.3; Terminal-Bench 4.0 (Claude Code harness) 42.3 / 31.2 / 12.6 / 37.9 / 39.9 / 51.8; DeepSWE v1.1 (Mini-SWE-V2 harness) 77.0 / 74.2 / 67.5 / 66.9 / 73.0 / 74.0; ProgramBench 29.1 / 20.3 / 17.5 / 19.0 / 23.0 / 37.0; NL2Repo 68.2 / 65.4 / 58.0 / 58.0 / 56.8 / 75.3; Automation-Bench v1.0.6 60.5 / 54.8 / 46.7 / 48.8 / 45.8 / 50.3; Agents' Last Exam 35.4 / 31.8 / 27.6 / 28.5 / 26.7 / 28.6; Apex Bench v1.1 72.1 / 64.6 / 47.8 / 56.6 / 54.3 / 65.8; BabyVision (w/ tools) 92.5 / 89.6 / 85.7 / – / 88.9 / 94.1 — [HF V4.1-Flash-1017 card](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017)
- Training: reinforcement learning with self-feedback (RLSF — model's own confidence/self-critique as reward). DeepSeek's cost chart: DeepSWE 77.0% at just under $0.20/task; "low" setting >72% at ~$0.10/task; predecessor 74.2% at ~$0.50; all from DeepSeek internal tests, no independent results at publication — [The Decoder, 17 Oct](https://the-decoder.com/deepseek-v4-1-flash-1017-beats-larger-rivals-in-agentic-tasks-while-once-again-massively-cutting-per-task-costs/)
- Parameter-count confusion across hosts: Baseten "552B backbone, 8B active in prefill / 16B in decode" — [Baseten](https://www.baseten.co/library/deepseek-v41-flash-1017/); llm-stats 763.2B — [llm-stats](https://llm-stats.com/models/deepseek-v4.1-flash-1017); NVIDIA NVFP4 checkpoint page 665B — [NVIDIA HF](https://huggingface.co/nvidia/DeepSeek-V4.1-Flash-1017-NVFP4); kingy.ai notes the 763B Hub figure uses a different counting scope than the backbone figure — [kingy.ai](https://kingy.ai/blog/deepseek-v4-1-flash-1017-specs-benchmarks-pricing/)
- Naming: Mistral's docs host it under the slug `deepseek-v4-flash-1017` titled "DeepSeek V4.1 Flash 1017" — [Mistral docs](https://docs.mistral.ai/models/deepseek-v4-flash-1017); also in Azure AI Foundry catalog — [Azure](https://ai.azure.com/catalog/models/DeepSeek-V4.1-Flash-1017)
- Adoption: Reuters reported 1017 was the most-used model on OpenRouter in the week after release (as relayed by Wikipedia) — [Wikipedia: DeepSeek](https://en.wikipedia.org/wiki/DeepSeek)

#### R-series and distilled models
- The `deepseek-reasoner` alias was discontinued on 2026-07-24 (served meanwhile by V4-Flash thinking mode); the 2026 changelog contains no R2/R3 or R-series entry — [DeepSeek API changelog](https://api-docs.deepseek.com/updates/)
- Neither the V4.1-Flash nor the 1017 model card mentions smaller or distilled variants or future releases — [HF V4.1-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash); [HF 1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017)

#### (b) OFFICIALLY ANNOUNCED
- Nothing model-related: the changelog's only forward-looking statement is continued V4-Pro service "with further notice should there be any changes" — [DeepSeek API changelog](https://api-docs.deepseek.com/updates/)

#### (c) RUMOURED / REPORTED (V5)
- As of 20 Aug 2026 no official V5 announcement, changelog entry, API string or tech report (note: deepseek.ai is not DeepSeek's official domain) — [deepseek.ai blog](https://deepseek.ai/blog/deepseek-v5-release-date-rumors)
- Bank of America outlook (relayed by 36Kr) expected V5 in H2 2026; a 3 Nov report says V5 would pre-train on Huawei Ascend chips (Ascend 950 named) — [cellcog.ai](https://cellcog.ai/blog/deepseek-v5-release-date/)
- Caiwen report: 2027 timeline, V5 training still "in the selection phase" — [Fello AI](https://felloai.com/deepseek-v5/)
- Unverified X thread: ~2T parameters, open weights — [promptblueprints](https://promptblueprints.tech/leaks/what-the-deepseek-v5-leak-actually-reports/)
- Policy risk: The Decoder links a report that China plans to tighten rules on publishing open-weight models, with ranking among the top-10 most capable models a deciding factor — [The Decoder](https://the-decoder.com/deepseek-v4-1-flash-1017-beats-larger-rivals-in-agentic-tasks-while-once-again-massively-cutting-per-task-costs/)

### Inferences
- "1017" follows DeepSeek's MMDD suffix convention (V4-Flash-0731, V4-Pro-0813, V4.1-Flash-1017). "deepseek 1017 flash" therefore = DeepSeek-V4.1-Flash-1017 (17 Oct 2026), NOT the 284B V4-Flash. Mistral's slug `deepseek-v4-flash-1017` drops the ".1", a likely source of confusion.
- The 8B-prefill / 16B-decode split plausibly reflects the causal encoder-decoder design (prompt tokens only traverse the 20-layer encoder; generated tokens traverse both halves); the card states the numbers but the fetched text does not spell out this mechanism.
- Size-class mapping: V4-Flash (284B/13B) is the DeepSeek model in the Qwen3.8-Flash-Next / V4-Flash class and stays downloadable (MIT) even though retired from the API on 10 Sep. V4.1-Flash(-1017) is Flash-class in active params, latency and price, but ~750B total — closer to GLM-5.x flagships in memory footprint.
- Hub parameter counters differ from vendor figures probably because FP4/FP8 packing and extra modules (ViT, Engram, MTP/draft heads) are counted differently.
- The R line appears folded into hybrid reasoning (thinking modes / effort 1–100) since V4; no separate reasoning model should be expected.

### Gaps
- Exact Hugging Face upload date of the V4.1-Flash (Sep) weights not confirmed; a two-day beta from 8 Sep under a temporary model ID appeared in secondary summaries but not in the changelog text fetched.
- DeepSeek-ViT encoder size and how 552B + 196B maps to the 763B Hub count are not explained in the fetched card.
- No Artificial Analysis score found for the original/0731 V4-Flash (284B) in the Dec 2026 leaderboard snapshot.
- No independent SWE-bench Verified/Pro measurements found for any V4/V4.1 model; all SWE numbers above are vendor-reported.
- Found no reporting at all on an "R3" model, and no 2026 small/distilled DeepSeek model.

## 2. Moonshot AI (Kimi): current open models, smaller models (30–300B), upcoming

### Takeaway
All of Moonshot's 2026 open-weight releases are trillion-scale flagships — K2.5 (1T/32B, Jan), K2.6 (Apr), K2.7 Code (Jun), K3 (2.8T, Jul) and K3.1 Pro (2.8T total / 104B active; API 23 Oct, weights ~4 Nov 2026) — under custom licences. Moonshot has released **no new model in the 30–300B range in 2026**; the only smaller Kimi open models remain Kimi-Linear-48B-A3B (Oct 2025, MIT) and Kimi-VL-A3B (16B / ~2.8B active). K2.8 Preview (11 Sep) is closed. Nothing official is announced as upcoming. Kimi K3.1 Pro is the top open-weights model on Artificial Analysis (47).

### Cited Findings

#### (a) RELEASED — open weights
- Kimi K2.5: Jan 2026, 1T total / 32B active; K2.6: Apr 2026 — [Wikipedia: Moonshot AI](https://en.wikipedia.org/wiki/Moonshot_AI)
- Release list: K2.7 Code 18 Jun; K3 16 Jul (hosted); K2.8 Preview 11 Sep; K3.1 Pro 23 Oct 2026 — [LLM Releases: Moonshot](https://www.llm-releases.com/labs/moonshot)
- K2.7 Code shipped open weights on Hugging Face under a Modified MIT licence (secondary) — [k3-kimi.com](https://k3-kimi.com/blog/kimi-k2-8-preview/); [ai-tldr](https://ai-tldr.dev/models/kimi-k2-8-preview/)
- Kimi K3: 2.8T parameters; weights published at moonshotai/Kimi-K3 on 27 Jul 2026 (one outlier says 26 Jul), ~11 days after the 16 Jul hosted launch (secondary) — [ai-tldr](https://ai-tldr.dev/releases/moonshot-kimi-k3-open-weights/); [devoriales](https://devoriales.com/kimi-k3-open-weights-what-moonshot-actually-shipped); official repo — [GitHub MoonshotAI/Kimi-K3](https://github.com/MoonshotAI/Kimi-K3)
- K3 download ~1.56 TB measured from released files (other write-ups say ~1.4 TB at MXFP4); Moonshot recommends 64+ accelerators (secondary) — [aireiter](https://aireiter.com/blog/kimi-k3-open-weights)
- K3 licence: custom "Kimi K3 License" (not MIT); permits use/modification/redistribution, but Model-as-a-Service providers above $20M annual revenue need a separate agreement (secondary) — [AY Automate](https://www.ayautomate.com/blog/kimi-k3-open-weight-release); [roo.beehiiv](https://roo.beehiiv.com/p/kimi-k3-open-weights-license-benchmarks)
- K3 shipped with a technical report and infrastructure projects (MoonEP, FlashKDA, AgentEnv); open-weight, not open-source (no training code/data) — [Geopolitechs](https://www.geopolitechs.org/p/moonshot-released-kimi-k3-model-weights)
- Kimi K3.1 Pro: 2.8T total / 104B active MoE, 1M context — [MarkTechPost, 23 Oct](https://www.marktechpost.com/2026/10/23/moonshot-ai-kimi-k3-1-pro-open-weight-model/) (headline; body returned 403); weights at moonshotai/Kimi-K3.1-Pro on 4 Nov (one source: 2 Nov), matching the 4 Nov target set at launch; text + image input; MXFP4; API `kimi-k3.1-pro`; "Kimi K3.1 Pro License" = modified MIT with a revenue condition for large hosted services and an attribution condition for very large products (secondary) — [ai-tldr](https://ai-tldr.dev/releases/moonshot-kimi-k3-1-pro-open-weights/); [morphllm](https://www.morphllm.com/kimi-k3-1)
- Rival-reported K3 scores (in DeepSeek's tables): GPQA 92.9, HLE 43.5, Terminal-Bench 2.1 88.3, Terminal-Bench 4.0 12.6, DeepSWE v1.1 67.5 — [HF V4.1-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash); [HF 1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017)
- Rival-reported K3.1 Pro scores (in MiniMax's M4 report): Terminal Bench 4.1 68.2 (M4 56.6), PMPP-Hard 86.9, GDPx v1.0 6.3 — [Digital Applied](https://www.digitalapplied.com/blog/minimax-m4-price-benchmarks-access-open-weights)
- Independent: Artificial Analysis Intelligence Index — Kimi K3.1 Pro 47, identified by AA's FAQ as the top open-weights model; $3.68 per index task; 39.2 min/task; 171 s to first answer token — [AA leaderboard](https://artificialanalysis.ai/leaderboards/models)
- LMArena (third-party aggregators only, conflicting): Kimi K3 the top open model on Text at 1488.1 (#16 overall) in one listing, 1474.8 (#23) in another; top open model on WebDev at 1654.4 — [Pydantic LMArena](https://pydantic.dev/models/benchmarks/lmarena/); [llmrun Text](https://llmrun.dev/benchmark/lmarena-text); [llmrun WebDev](https://llmrun.dev/benchmark/lmarena-webdev); [metatext](https://metatext.io/benchmarks/lmarena-elo)

#### Smaller Kimi models (30–300B question)
- Kimi Linear 48B-A3B (Oct 2025): 48B total / 3B active, Base + Instruct, MIT; hybrid Kimi Delta Attention + MLA at 3:1; vendor claims 75% less KV cache and up to 6x faster decoding at 1M context — [ai-tldr: Kimi Linear](https://ai-tldr.dev/models/kimi-linear-48b-a3b/)
- Kimi-VL-A3B: 16B total / ~2.8B active (Moonlight MoE decoder); no distilled or scaled-down K3 has been released (secondary guide) — [local-ai-zone Kimi guide](https://local-ai-zone.github.io/brands/kimi-ai-moonshot-frontier-guide-2026.html)
- AA leaderboard lists "Kimi Linear 48B A3B Instruct" but no index value was extracted — [AA leaderboard](https://artificialanalysis.ai/leaderboards/models)

#### (a′) RELEASED but closed
- Kimi K2.8 Preview (11 Sep): no published parameter count, no open weights; served in Kimi Code (`kimi-for-coding`), 1M context (secondary, sources conflict on general-API availability) — [ai-tldr](https://ai-tldr.dev/models/kimi-k2-8-preview/); [k3-kimi.com](https://k3-kimi.com/blog/kimi-k2-8-preview/)

#### (b) OFFICIALLY ANNOUNCED / (c) RUMOURED
- The only announced open-weight commitment found (K3.1 Pro weights by 4 Nov) has been fulfilled — [ai-tldr](https://ai-tldr.dev/releases/moonshot-kimi-k3-1-pro-open-weights/). No official or credible report of a K3.1 "Flash", K4, or a new small Kimi model was found in this pass.

### Inferences
- For the Qwen4-35B-A3B / Qwen3.8-Flash-Next class, Moonshot has no 2026 competitor; Kimi-Linear-48B-A3B is the only size-comparable open model (a late-2025 architecture-research release), and Moonshot's 2026 strategy is clearly flagship-only (2.8T).
- The "Pro" suffix on the first K3.1 model hints at other K3.1 tiers, but nothing is announced — treat any "K3.1 Flash" claim as speculation.
- Licensing has drifted from plain MIT (Kimi-Linear) to custom/modified-MIT licences with revenue thresholds ($20M for K3) and attribution clauses.
- FlashKDA in the K3 release suggests K3 uses Kimi Delta Attention from Kimi-Linear (not confirmed in fetched text).

### Gaps
- K3's active-parameter count was not confirmed (K3.1 Pro = 104B active).
- K2.7 Code size and K2.6 details not verified.
- No Moonshot-published benchmark table for K3.1 Pro was retrievable (MarkTechPost 403); no independent SWE-bench for K3/K3.1 Pro.
- Official lmarena.ai not accessed; LMArena figures are aggregator copies and disagree.

## 3. Zhipu AI / Z.ai (GLM): GLM-4.x / GLM-5.x, "Air"/"Flash" variants, GLM-V, upcoming

### Takeaway
Zhipu's in-class open model is **GLM-5.3-Flash** (26 Aug 2026; 320B total / 18B active; first natively multimodal GLM-5 model; 1M context; MIT) — a V4-Flash-size model, not a 100B one. There is **no GLM-5.x "Air"**: the ~106B / 12B Air is GLM-4.5-Air (Jul 2025); the small options are GLM-4.7-Flash (30B-A3B) and 2025's GLM-4.6V line. Flagships: GLM-5 (12 Feb, 744B/40B, MIT), 5.1 (7 Apr), 5.2 (16 Jun, MIT), 5.3 (18 Aug, custom non-MIT licence). **GLM-5.4** (23 Nov 2026, Loop Transformer, ~750B base) is live on coding plans but its weights are only promised "responsibly", with no date.

### Cited Findings

#### (a) RELEASED — open weights
- GLM-4.5: 355B total / 32B active; GLM-4.5-Air: 106B total / 12B active — [HF zai-org/GLM-4.5](https://huggingface.co/zai-org/GLM-4.5); [GitHub zai-org/GLM-4.5](https://github.com/zai-org/GLM-4.5); a timeline dates GLM-4.5-Air to 28 Jul 2025 — [systems-analysis.info](https://systems-analysis.info/eng/GLM_(Zhipu_AI))
- No Air variant of the 5.x series has ever been released (correction note about an erroneous "GLM 5.2 Air" listing) — [LLMCheck](http://llmcheck.net/blog/glm-5-2-air-on-mac/)
- Z.ai lineup (AI-generated guide that cites Z.ai/HF pages; warns it may contain errors): GLM-4.6 2025-09-30; GLM-4.7 2025-12-22; GLM-4.6V, GLM-4.6V-Flash (free), GLM-4.7-Flash (free) on the price list; GLM-5 2026-02-12, 744B/40B (card metadata 754B), 200K, MIT, $1/$3.2; GLM-5.1 2026-04-07; GLM-5.2 2026-06-16, 753B (metadata), 1M, MIT; GLM-5.3 2026-08-18, 753B (metadata), 1M, "glm-5.3" licence (not MIT); **GLM-5.3-Flash 2026-08-26, 320B/18B, 1M, video/image/text/file input, MIT, $0.15/$0.50**; GLM-5.3-FlashX (API, $0.37/$1.25) — [nhimg Z.ai guide](https://nhimg.org/zhipu-glm-z-ai-llm-models-guide)
- GLM-5.1 released with 744B open weights in April 2026 — [ML Hive](https://mlhive.com/2026/04/zhipu-ai-glm-5-1-744b-open-source-release); GLM-5 technical paper — [arXiv 2602.15763](https://arxiv.org/html/2602.15763v1)
- GLM-4.7-Flash: ~30B-A3B (31.2B in some listings); Unsloth GGUF Q4_K_M 18.3 GB, UD-IQ2_XXS 10.5 GB, Q6_K 24.7 GB; ~18 GB combined RAM+VRAM for 4-bit — [Unsloth GLM-4.7-Flash-GGUF](https://huggingface.co/unsloth/GLM-4.7-Flash-GGUF)

#### (a) GLM-5.3-Flash details
- Official card: "320B total parameters and just 18B active parameters" (Hub metadata 321B); "the first natively multimodal model in the GLM-5 series"; newly trained base; first GLM with hybrid sparse + linear attention; mHC; 30T-token multimodal pre-training; `reasoning_effort` low/high/max (default max); MIT; BF16/F8_E4M3 safetensors; serving via SGLang, vLLM, TokenSpeed, Transformers, KTransformers, Unsloth; "outperforms GLM-5.2 across benchmarks", "approaching Claude Opus 4.8 on coding and agentic benchmarks" (main chart is an image); community-reported Deep SWE 63.4 — [HF zai-org/GLM-5.3-Flash](https://huggingface.co/zai-org/GLM-5.3-Flash)
- Context 1,048,576 tokens; vendor claims 3.01x less attention compute and 4.44x smaller KV cache vs GLM-5.3; first tested anonymously as "Ox Alpha" on OpenRouter/OpenCode, most popular model of its week, >60T tokens served, all on Chinese chips; inference on >100,000 domestic chips (claim not independently verified); vendor DeepSWE v1.1 63.4 (GLM-5.2: 46.2) and AutomationBench v1.0.6 48.8 (GLM-5.2: 26.2) — [AI Intel Report, 27 Aug](https://aiintelreport.com/frontier-models/zhipuai-glm-5-3-flash-open-weight-release)
- SCMP: Zhipu shares jumped as the viral "Ox Alpha" was revealed as GLM-5.3-Flash on Chinese chips (headline; body 403) — [SCMP](https://www.scmp.com/tech/big-tech/article/3365433/zhipu-ai-shares-jump-viral-ox-alpha-model-revealed-glm-53-flash-chinese-chips)
- Independent: AA Intelligence Index **v4.1.1** = 57 ("on par with Claude Opus 4.8") per AI Intel Report — [AI Intel Report](https://aiintelreport.com/frontier-models/zhipuai-glm-5-3-flash-open-weight-release); current AA leaderboard (Dec 2026 snapshot) GLM-5.3-Flash Max = **28**, $0.58/task, 41.4 min/task (slowest of the Flash-tier models listed), 91.88 s to first answer token — [AA leaderboard](https://artificialanalysis.ai/leaderboards/models)
- LMArena (aggregator): GLM 5.3 (flagship) max 1474.6 on Text — [Pydantic LMArena](https://pydantic.dev/models/benchmarks/lmarena/)
- GGUF (third-party write-ups of Unsloth files): UD-IQ1_S ≈93.1 GB (70.9% top-1 agreement; needs 128 GB), UD-IQ3_XXS ≈120.4 GB, UD-IQ4_XS 157 GB (192 GB machine), UD-Q4_K_XL ≈199.7 GB, Q8_0 ≈341 GB; one article said stock llama.cpp support PR was not yet merged — [ModemGuides](https://www.modemguides.com/blogs/ai-infrastructure/run-glm-5-3-flash-locally-hardware-reality-check); [OpenClawDC](https://openclawdc.com/blog/can-i-run-glm-5-3-flash-locally/); [localmodel.run](https://localmodel.run/model/glm-5.3-flash)

#### (a′) RELEASED but not open: GLM-5.4
- Launched evening of 23 Nov 2026 to all GLM Coding Plan users and on ZCode, Trae, WorkBuddy, Qoder; first flagship on a Loop Transformer (a 28-layer block run twice, ~750B base); general API "after a safety assessment"; weights "will be open-sourced responsibly" with no date or licence — [KuCoin News](https://www.kucoin.com/news/flash/zhipu-launches-glm-5-4-for-all-glm-coding-plan-users-with-loop-transformer-architecture); [Newzino](https://newzino.com/story/ai-model-releases)
- Adds image input — [WinBuzzer, 23 Nov](https://winbuzzer.com/2026/11/23/zhipus-glm-5-4-adds-image-input-for-coding-xcxwbn/); 70–80 tok/s at peak hours — [BigGo Finance](https://finance.biggo.com/news/d1a6121e-0a9f-40bc-a236-7f2e950665c8); "no weights or benchmarks" at launch — [daily.dev](https://daily.dev/posts/glm-5-4-is-out-for-testing-on-zhipu-s-coding-plans-but-there-are-no-weights-or-benchmarks-wvpb4i8ej)
- No GLM-5.4 repo on Z.ai's HF org (newest: GLM-5.3, GLM-5.3-Flash); Z.ai has opened every previous GLM-5.x flagship a few weeks after API — GLM-5.3 after 14 days (secondary) — [CheapestInference](https://cheapestinference.com/blog/glm-5-4/)
- AA leaderboard: GLM-5.4 Max = 42; $5.08/task; 14.1 min/task — [AA leaderboard](https://artificialanalysis.ai/leaderboards/models)
- Conflicting claim (likely unreliable): GLM-5.4 is a 1.4T open-weight model already on HF — [PromptZone](https://www.promptzone.com/wayan_bui/glm-54-a-14t-open-weight-contender-for-long-context-tasks-c4a)

#### (b) OFFICIALLY ANNOUNCED
- GLM-5.4 open weights ("responsibly", undated) and general API after safety assessment — [KuCoin News](https://www.kucoin.com/news/flash/zhipu-launches-glm-5-4-for-all-glm-coding-plan-users-with-loop-transformer-architecture)
- Zhipu "positioned to continue expanding" the 5.3-Flash series with more multimodal variants (no named models) — [AI Intel Report](https://aiintelreport.com/frontier-models/zhipuai-glm-5-3-flash-open-weight-release)

#### (c) RUMOURED
- No credible report of a GLM-5.x Air, a GLM-5.4-Flash, or GLM-6 found in this pass.

### Inferences
- Size-class mapping: GLM-5.3-Flash (320B/18B) ≈ DeepSeek V4-Flash class (284B/13B), clearly heavier than Qwen3.8-Flash-Next (125B/6B); on the Dec AA snapshot it ties Qwen3.8-Flash-Next (28 each) and trails DeepSeek V4.1-Flash-1017 (32). GLM-4.5-Air / GLM-4.6V (106B/12B) are the closest GLM models in size to Qwen3.8-Flash-Next, and GLM-4.7-Flash (30B-A3B) to Qwen4-35B-A3B — but all are 2025-era generations.
- AA's 57 (v4.1.1, Aug) vs 28 (Dec snapshot) indicates AA re-based its index between versions; numbers from different index versions must not be compared.
- Given the ~14-day API→weights precedent, GLM-5.4 weights would have been expected around early-to-mid December; the "responsibly / after safety assessment" wording and China's reported open-weight tightening make the timing uncertain. GLM-5.3's move off MIT suggests a GLM-5.4 licence may also be custom.

### Gaps
- GLM-4.6V / GLM-4.6V-Flash parameter counts and GLM-4.7-Flash exact release date were not verified in this pass.
- The full GLM-5.3-Flash vendor benchmark table (image on HF) was not extracted; possible mix-up: AutomationBench 48.8 is attributed to GLM-5.3-Flash by AI Intel Report but to GLM-5.3 (flagship) in DeepSeek's tables.
- No independent SWE-bench numbers; no GLM-5.4 parameter count from an official source.

## 4. MiniMax: M2 / M2.x / M3 / M3.1 Flash / M4 — sizes, dates, benchmarks, upcoming

### Takeaway
MiniMax's open line: M2.x (229–230B total / 10B active, modified MIT; M2 Oct 2025 → M2.5 12 Feb → M2.7 18 Mar 2026), then M3 (1 Jun 2026, ~428B / 23B, 1M context, native image+video) and **M3.1 Flash (API 19 Oct, weights 23 Oct 2026; same 428B / 23B; MiniMax Community License with $20M revenue line; $0.15/$0.60)**. **M4** (2.74T / 66B) launched via API on 3 Dec 2026; weights promised "within the next few weeks". No smaller M3/M4 variant exists; only the M2.x family is anywhere near laptop size.

### Cited Findings

#### (a) RELEASED — open weights
- Lineage: MiniMax-M2 Oct 2025, 230B/10B, 204,800 context, modified MIT; M2.1 ~Dec 2025; M2.5 (+ M2.5-Lightning) 12 Feb 2026; M2.7 18 Mar 2026 (weights on HF in Apr 2026); M3 1 Jun 2026, ~428B/23B, 1M, "minimax-community" licence; M3.1-Flash-Preview 27 Sep 2026 — closed, no weights; M2.1/M2.5/M2.7/M3 base price $0.30 in / $1.20 out — [Presenc lineage](https://presenc.ai/research/minimax-model-lineage-2026)
- M2.7 Unsloth GGUF page: 229B params, `modified-mit` — [Unsloth MiniMax-M2.7-GGUF](https://huggingface.co/unsloth/MiniMax-M2.7-GGUF)
- M3 official launch 1 Jun 2026 — [MiniMax blog](https://www.minimax.io/blog/minimax-m3); "MSA architecture", 1M context, native multimodality, agentic coding — [MarkTechPost, 1 Jun](https://www.marktechpost.com/2026/06/01/minimax-releases-minimax-m3-with-msa-architecture-supporting-1m-token-context-native-multimodality-and-agentic-coding/); 428B total / ~23B active (secondary) — [morphllm](https://www.morphllm.com/minimax-m3); weights promised within 10 days, on HF by ~11 Jun (secondary) — [Codersera](https://codersera.com/blog/minimax-m3-developer-guide/); launch benchmarks flagged as unverified pending weights — [TechTimes](https://www.techtimes.com/articles/317532/20260601/minimax-m3-open-weight-coding-model-frontier-claims-unverified-benchmarks.htm)
- M3.1 Flash, official: "MiniMax M3.1 Flash weights are now public. 428B parameters total, 23B activated per token … 76.2 on BankerToolBench, 73.7% on DeepSWE v1.1, 61.7 on OSWorld V2, 29.6 on Agents' Last Exam" — [MiniMax on X](https://x.com/MiniMax_AI/status/2113436864904610008); teased earlier as "Space Bunny" — [AGTP on X](https://x.com/AGTPinsights/status/2113516927901642849); [AICoder](https://aicoder.com/news/news-20261019-minimax-m3-1-flash-official-launch-space-bunny)
- M3.1 Flash details: API 19 Oct, weights 23 Oct 2026 at MiniMaxAI/MiniMax-M3.1-Flash (also ModelScope); 1M context; text/image/video in, text out; ~252 GB checkpoint; sparse attention now in every layer (replacing M3's first three full-attention layers), quantization-aware training, DSpark speculative-decoding draft head; reasoning levels low→max; serving via SGLang, vLLM, TokenSpeed (Transformers/KTransformers/Unsloth in progress); $0.15 in / $0.60 out / $0.015 cached; vendor claims 70% lower aggregate agent-task cost vs M3 — [AICybr](https://aicybr.com/blog/minimax-m31-flash-open-weights-428b-license-local-deployment)
- Native MXFP8 + NVFP4 formats; Hub counter shows ~220B (vs 428B stated) (secondary) — [DataStudios](https://www.datastudios.org/post/minimax-m3-1-flash-open-weights-428b-moe-1m-context); [OrcaRouter](https://www.orcarouter.ai/blog/minimax-m3-1-flash-open-weights)
- M3.1 Flash licence (MiniMax Community License): custom, not Apache/MIT; commercial use requires a prominent "Built with MiniMax M3.1-Flash" notice; products >$20M annual revenue need prior written authorization; ≤$20M a one-time notice; military use prohibited — [AICybr](https://aicybr.com/blog/minimax-m31-flash-open-weights-428b-license-local-deployment)
- M3.1 Flash vendor benchmarks: Automation-Bench v1.0.6 62.8; BankerToolBench 76.2; DeepSWE v1.1 73.7; OSWorld 2.0 61.7; Agents' Last Exam 29.6; CyberGym 82.2; Terminal Bench 4.0 38.1 (vs DeepSeek V4.1-Flash-1017 77.0 DeepSWE / 42.3 TB4.0) — [AICybr](https://aicybr.com/blog/minimax-m31-flash-open-weights-428b-license-local-deployment)
- Independent: AA leaderboard (Dec snapshot) MiniMax-M3.1-Flash = **29**, $0.49/task, 18.6 min/task — [AA leaderboard](https://artificialanalysis.ai/leaderboards/models); AICybr instead cites AA index 42, ~$0.22/task, and a 93% AA-Omniscience hallucination rate (share of non-correct answers that were wrong rather than abstentions) — [AICybr](https://aicybr.com/blog/minimax-m31-flash-open-weights-428b-license-local-deployment)
- LMArena (aggregators): MiniMax M3 1426.2 (#70 overall) / 1440.5 on Text — [metatext](https://metatext.io/benchmarks/lmarena-elo); [llmrun Text](https://llmrun.dev/benchmark/lmarena-text)

#### (a′) RELEASED, API-only
- M3.1-Flash-Preview (27 Sep, MiniMax Code / Token Plan; no weights) — [Presenc lineage](https://presenc.ai/research/minimax-model-lineage-2026)
- M4 (3 Dec 2026): 2.74T total / 66B active; 68 layers, all MSA2 sparse attention; 1M context; native text/image/video; $0.80 in / $3.10 out / $0.05 cached; on OpenRouter reasoning is mandatory, default effort max — [Digital Applied](https://www.digitalapplied.com/blog/minimax-m4-price-benchmarks-access-open-weights); 384 routed experts per MoE layer (secondary) — [University 365](https://www.university-365.com/post/minimax-m4-a-2-74t-open-weight-flagship-whose-weights-have-not-shipped)
- M4 vendor claims: highest among compared open-weight models (K3.1 Pro, V4.1-Flash-1017, GLM-5.3) on 27 of 30 benchmarks; trails K3.1 Pro on Terminal Bench 4.1 (56.6 vs 68.2); behind every scored closed model on 9 of 11 agentic-coding rows (e.g., SWE-Marathon v1.2 44.0 vs 73.3 for Claude Fable 5.2); Frontier Finance 64.1; some rows evaluated internally / different harnesses; no independent results cited at publication — [Digital Applied](https://www.digitalapplied.com/blog/minimax-m4-price-benchmarks-access-open-weights)

#### (b) OFFICIALLY ANNOUNCED / PENDING
- M4 weights: "within the next few weeks", after internal and third-party safety evaluations; GitHub README: "We will release the weights soon."; no HF repo and no licence file as of 4 Dec — [Digital Applied](https://www.digitalapplied.com/blog/minimax-m4-price-benchmarks-access-open-weights); [University 365](https://www.university-365.com/post/minimax-m4-a-2-74t-open-weight-flagship-whose-weights-have-not-shipped)
- A restricted "Cyber edition" of M4 for compliant security-research institutions; no smaller M4 (Flash/Lite) announced — [Digital Applied](https://www.digitalapplied.com/blog/minimax-m4-price-benchmarks-access-open-weights); [i10x](https://i10x.ai/news/minimax-m4-price-benchmarks-open-weights-cyber-edition)
- Full (non-Flash) M3.1: no date, API ID or weights announced; no M3 Pro — [Presenc lineage](https://presenc.ai/research/minimax-model-lineage-2026)

#### (c) RUMOURED
- No credible reports of a new small (≤150B) MiniMax model found.

### Inferences
- "Flash" at MiniMax denotes price/efficiency, not size: M3.1 Flash has the same 428B/23B as M3. On the Dec AA snapshot it scores 29 — level with Qwen3.8-Flash-Next (28) and GLM-5.3-Flash (28), below DeepSeek V4.1-Flash-1017 (32) — and is the cheapest per task of that group ($0.49).
- The ~220B Hub counter is consistent with FP4 packing (two 4-bit weights per stored byte), not a smaller model.
- MiniMax M2.7 (229B/10B, Mar 2026) is the MiniMax model closest to the V4-Flash size class and to Qwen3.8-Flash-Next in active params; it is the only MiniMax model with laptop-relevant GGUF sizes (Section 6).
- Licence trend: modified MIT (M2.x) → MiniMax Community License with attribution and a $20M threshold (M3/M3.1 Flash); M4's licence is unknown.

### Gaps
- Exact M3 weight-release date (≈11 Jun) and M2.5 parameter count not verified from official pages.
- No AA index value extracted for M4 (it appears on the AA leaderboard) or for M2.7 in the Dec snapshot.
- No GGUF/quantized sizes found for M3 or M3.1 Flash; no independent SWE-bench numbers.

## 5. Vendor claims vs independent measurements (cross-lab view)

### Takeaway
On the Artificial Analysis leaderboard as fetched on 5 Dec 2026 (top overall: Claude Fable 5.2 Max = 65), the open "Flash-tier" models cluster at 28–32: DeepSeek V4.1-Flash-1017 Max 32 > MiniMax-M3.1-Flash 29 > GLM-5.3-Flash Max 28 = Qwen3.8-Flash-Next 28 > Qwen4-35B-A3B Xhigh 25; flagships Kimi K3.1 Pro 47 (top open-weights) and GLM-5.4 Max 42 (not yet open). Vendor tables in late 2026 have moved to DeepSWE v1.1, Terminal-Bench 4.x, AutomationBench, Agents' Last Exam; SWE-bench Verified appears mainly in April-era cards. LMArena data were only available via aggregators.

### Cited Findings
- AA leaderboard snapshot (index / cost per task / time per task / time to first answer token): DeepSeek V4.1 Flash 1017 Max 32 / $0.60 / 13.7 min / 42.38 s; DeepSeek V4 Pro 0813 Max 23 / $1.77 / 20.9 min / 63.04 s; Kimi K3.1 Pro 47 / $3.68 / 39.2 min / 171.15 s; GLM-5.3-Flash Max 28 / $0.58 / 41.4 min / 91.88 s; GLM-5.4 Max 42 / $5.08 / 14.1 min / 32.29 s; MiniMax-M3.1-Flash 29 / $0.49 / 18.6 min / 60.91 s; Qwen3.8-Flash-Next 28 / $0.57 / 28.5 min / 65.04 s; Qwen4 35B A3B Xhigh 25 / $0.55 / 15.2 min / 22.79 s; top overall Claude Fable 5.2 (Max) 65 — [AA leaderboard](https://artificialanalysis.ai/leaderboards/models)
- AA speed for V4.1-Flash: 216 tok/s (Max) and 209 tok/s (non-reasoning) — [AA model page](https://artificialanalysis.ai/models/deepseek-v4-1-flash)
- Older-index AA figures quoted in press: GLM-5.3-Flash 57 on "v4.1.1" — [AI Intel Report](https://aiintelreport.com/frontier-models/zhipuai-glm-5-3-flash-open-weight-release); MiniMax M3.1 Flash 42 — [AICybr](https://aicybr.com/blog/minimax-m31-flash-open-weights-428b-license-local-deployment); these conflict with the current leaderboard (28 and 29) — [AA leaderboard](https://artificialanalysis.ai/leaderboards/models)
- Vendor DeepSWE v1.1 (each lab's own claim unless noted): DeepSeek V4.1-Flash-1017 77.0; V4.1-Flash 74.2; MiniMax M3.1 Flash 73.7; Kimi K3 67.5 and GLM-5.3 66.9 (both as reported by DeepSeek); GLM-5.3-Flash 63.4 (Zhipu); V4-Flash-0731 54.4 — [HF 1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017); [MiniMax on X](https://x.com/MiniMax_AI/status/2113436864904610008); [AI Intel Report](https://aiintelreport.com/frontier-models/zhipuai-glm-5-3-flash-open-weight-release); [DeepSeek changelog](https://api-docs.deepseek.com/updates/)
- Vendor Terminal-Bench 4.0: V4.1-Flash-1017 42.3; MiniMax M3.1 Flash 38.1; GLM-5.3 37.9 and K3 12.6 (as reported by DeepSeek) — [HF 1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017); [AICybr](https://aicybr.com/blog/minimax-m31-flash-open-weights-428b-license-local-deployment)
- Vendor SWE-bench (April cards): V4-Flash Max SWE Verified 79.0 / SWE Pro 52.6; V4-Pro Max 80.6 / 55.4; K2.6 Thinking SWE Verified 80.2 / SWE Pro 58.6 and GLM-5.1 SWE Pro 58.4 (as reported by DeepSeek) — [HF V4-Flash](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash)
- LMArena via aggregators (conflicting): Kimi K3 1488.1 or 1474.8; GLM 5.3 max 1474.6; DeepSeek V4.1 Flash 1474.5 (6th of 39 open models in one listing) or 1463; MiniMax M3 1426.2 or 1440.5 — [Pydantic LMArena](https://pydantic.dev/models/benchmarks/lmarena/); [metatext](https://metatext.io/benchmarks/lmarena-elo); [llmrun Text](https://llmrun.dev/benchmark/lmarena-text); [TechJack top open-weight](https://techjacksolutions.com/ai-tools/rankings/top-open-weight-llms/)

### Inferences
- Comparable-capability ranking in the reference class (Dec AA snapshot): DeepSeek V4.1-Flash-1017 is the strongest and fastest-per-task Flash-tier open model; MiniMax M3.1 Flash and GLM-5.3-Flash are level with Qwen3.8-Flash-Next; all three beat Qwen4-35B-A3B (25) but at 10–20x its total parameter count.
- V4 Pro 0813 (23) scoring below every Flash model shows how fast the index moves; prefer same-snapshot comparisons and treat press-quoted AA numbers as version-dependent.
- Vendor tables are mutually cross-referenced (DeepSeek reports K3/GLM-5.3; MiniMax reports K3.1 Pro/V4.1-Flash-1017), but harnesses differ (e.g., DeepSeek uses Claude Code for TB 4.0 and Mini-SWE-V2 for DeepSWE), so cross-lab vendor numbers are only indicative.

### Gaps
- No independent SWE-bench Verified/Pro leaderboard entries found for any of these models; AA Coding/Agentic sub-indices not extracted.
- AA values were extracted from a dynamic page by an automated summarizer; re-check before publication. AA score for M4, the original V4-Flash and Kimi Linear not obtained.
- Official lmarena.ai not accessed.

## 6. Laptop feasibility: 64 GB RAM + 12 GB VRAM (≈76 GB combined)

### Takeaway
None of the September–December 2026 releases from these labs (V4.1-Flash-1017, GLM-5.3-Flash, M3.1 Flash, K3.1 Pro, M4, GLM-5.4) fits in 64 GB RAM + 12 GB VRAM. Realistic options: GLM-4.7-Flash (30B-A3B; 18.3 GB at Q4_K_M) comfortably; GLM-4.5-Air / 4.6V (106B-A12B) at ~3–4-bit (estimate); MiniMax M2.7 (229B-A10B) only at 1–2-bit (60.7–65.4 GB, very tight); DeepSeek V4-Flash (284B-A13B) only via a community 1.71-bit build (56.56 GiB, self-reported 9–10 tok/s decode CPU-only) — Unsloth's smallest V4-Flash quant (83 GB) does not fit.

### Cited Findings
- DeepSeek V4-Flash 0731, Unsloth Dynamic quants (size / top-1 agreement): UD-Q8_K_XL 162 GB "fully lossless (MXFP4 + BF16)"; UD-Q4_K_XL 155 GB / 96%; UD-Q3_K_XL 129 GB / 87%; UD-IQ3_S 117 GB / 83%; UD-Q2_K_XL 97 GB / 79%; UD-IQ1_S 83 GB / 73% — [Daniel Han (Unsloth) on X](https://x.com/danielhanchen/status/2083337492653396223)
- llama-modchip: V4-Flash 284B squeezed to a 56.56 GiB GGUF at 1.71 bits/weight; on a 16-core Ryzen 9 9955HX with 64 GB DDR5, no GPU: 43.16–44.36 tok/s prefill, 9.06–9.95 tok/s decode, ~11.5–14.7 tok/s with its n-gram drafter (author-reported; baseline decode figures differ between README and model card) — [CuriousLM](https://curiouslm.com/blog/llama-modchip-deepseek-v4-flash-64gb-cpu); [WindowsForum](https://windowsforum.com/news/llama-modchip-claims-deepseek-v4-flash-284b-runs-on-64gb-ram-without-a-gpu.451409/); [OpenClawDC](https://openclawdc.com/blog/can-i-run-deepseek-v4-flash-on-64gb-ram/)
- Another CPU-only project ("colibri") reported only 0.93–1.24 tok/s for V4-Flash; a CUDA GGUF (sokann) showed ~13.6 tok/s decode in one run (secondary search summaries) — [OpenClawDC](https://openclawdc.com/blog/can-i-run-deepseek-v4-flash-on-64gb-ram/); [sokann GGUF](https://huggingface.co/sokann/DeepSeek-V4-Flash-GGUF)
- DeepSeek V4.1-Flash(-1017) Unsloth GGUFs (total / Engram table / other weights): UD-IQ1_S 233.0 / 110.6 / 122.4 GB; UD-IQ1_M 250.4; UD-IQ2_XXS 300.5; UD-Q2_K_XL 334.8; UD-IQ3_XXS 394.7; UD-Q4_K_XL 500.7; UD-Q8_K_XL 508.4 GB. Recommended RAM+VRAM with Engram on SSD: 1-bit 128–145 GB, 2-bit 176–205 GB, 4-bit 305 GB; Unsloth says it runs on "128GB+ RAM setups or 64GB RAM (slower)" by keeping the Engram table on SSD (mmap, lazy loading); no tok/s figures given — [Unsloth V4.1-Flash guide](https://unsloth.ai/docs/models/deepseek-v4.1-flash); [Unsloth 1017 GGUF repo](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1017-GGUF/tree/main/UD-Q2_K_XL)
- MiniMax M2.7 (229B) Unsloth GGUFs: UD-IQ1_M 60.7 GB; UD-IQ2_XXS 65.4; UD-IQ2_M 70.1; UD-Q2_K_XL 75.3; UD-IQ3_XXS 80.1; UD-IQ3_S 83.6; UD-Q3_K_XL 102; UD-IQ4_XS 108; MXFP4_MOE 136; UD-Q4_K_XL 141; Q8_0 243; BF16 457 GB — [Unsloth MiniMax-M2.7-GGUF](https://huggingface.co/unsloth/MiniMax-M2.7-GGUF)
- GLM-5.3-Flash smallest GGUF UD-IQ1_S ≈93.1 GB (needs ~128 GB); Q4-class ≈200 GB — [ModemGuides](https://www.modemguides.com/blogs/ai-infrastructure/run-glm-5-3-flash-locally-hardware-reality-check); [OpenClawDC](https://openclawdc.com/blog/can-i-run-glm-5-3-flash-locally/)
- MiniMax M3.1 Flash: ~252 GB native checkpoint; a nominal 256 GB setup "leaves little headroom"; no GGUF sizes listed — [AICybr](https://aicybr.com/blog/minimax-m31-flash-open-weights-428b-license-local-deployment)
- GLM-4.7-Flash (30B-A3B): UD-IQ2_XXS 10.5 GB, Q4_K_M 18.3 GB, Q6_K 24.7 GB; ~18 GB RAM+VRAM for 4-bit — [Unsloth GLM-4.7-Flash-GGUF](https://huggingface.co/unsloth/GLM-4.7-Flash-GGUF)
- Kimi K3: ~1.4–1.56 TB weights — [aireiter](https://aireiter.com/blog/kimi-k3-open-weights)

### Inferences
- Memory budget assumption: 64 GB RAM + 12 GB VRAM ≈ 76 GB, of which ~60–68 GB is realistically usable for weights after OS, KV cache and compute buffers (assumption, not measured). MoE models would run with attention/shared layers and KV cache on the 12 GB GPU and routed experts in system RAM (standard llama.cpp expert-offload practice).
- Rule-of-thumb weight size ≈ total params × bits ÷ 8 (dynamic quants run ~10–20% above this because some tensors stay at higher precision):

| Model (total / active) | ~2-bit | ~3-bit | ~4-bit | Real GGUF data point | Verdict for 64 GB + 12 GB |
|---|---|---|---|---|---|
| GLM-4.7-Flash (30B / 3B) | 7.5 GB | 11 GB | 15 GB | Q4_K_M 18.3 GB | Comfortable, even Q6/Q8 |
| Kimi-Linear (48B / 3B) | 12 GB | 18 GB | 24 GB | none found | Fits (llama.cpp support unverified) |
| GLM-4.5-Air / 4.6V (106B / 12B) | 26.5 GB | 40 GB | 53 GB | none collected | Fits at 3–4-bit (estimate) |
| MiniMax M2.x (229B / 10B) | 57 GB | 86 GB | 115 GB | IQ1_M 60.7, IQ2_XXS 65.4 GB | Only 1–2-bit; very tight |
| DeepSeek V4-Flash (284B / 13B) | 71 GB | 106.5 GB | 142 GB | modchip 1.71-bit 56.56 GiB; Unsloth min 83 GB | Only exotic ~1.7-bit build |
| GLM-5.3-Flash (320B / 18B) | 80 GB | 120 GB | 160 GB | min 93.1 GB | No |
| MiniMax M3 / M3.1 Flash (428B / 23B) | 107 GB | 160.5 GB | 214 GB | native ~252 GB | No |
| DeepSeek V4.1-Flash(-1017) (552B + 196B Engram / 8–16B) | ~187 GB | ~280 GB | ~374 GB | min 233 GB (122.4 GB non-Engram) | No (SSD-streaming only, very slow) |
| GLM-5.x flagships (~744–753B) | ~188 GB | ~282 GB | ~377 GB | — | No |
| Kimi K3 / K3.1 Pro (2.8T), MiniMax M4 (2.74T) | ~700 GB | — | — | K3 ~1.4–1.56 TB | No |

- Speed expectation (estimate): CPU-RAM-bound decode ≈ memory bandwidth ÷ bytes of active weights per token. With ~80–100 GB/s laptop DDR5 and ~2.5–3 GB read per token (13B active at ~1.7 bpw, or 10B at ~2.2 bpw), the theoretical ceiling is ~30 tok/s, and the measured ~9–10 tok/s for V4-Flash fits typical ~30% efficiency; MiniMax M2.7 at 1–2-bit should land in a similar single-digit-to-low-teens range. A 3B-active model (GLM-4.7-Flash, Kimi-Linear) should be several times faster.
- Quality caution: at the 1–2-bit levels required to fit 229–284B models, Unsloth's own top-1 agreement figures for V4-Flash drop to 73–79% (vs 96% at 4-bit), so the practical choice on this laptop is a trade-off between a heavily quantized V4-Flash/M2.7 and a lightly quantized ~30–110B model (Qwen4-35B-A3B and Qwen3.8-Flash-Next are covered by other notes).

### Gaps
- No community tok/s reports found for MiniMax M2.7 or GLM-4.5-Air on a 12 GB-VRAM laptop; no real GGUF sizes collected for GLM-4.5-Air/4.6V or Kimi-Linear in this pass.
- llama-modchip results are self-reported by the author and not independently reproduced; output-quality impact of its 1.71-bit build is unmeasured.
- Unsloth's "64GB RAM (slower)" claim for V4.1-Flash has no published speed figures.
