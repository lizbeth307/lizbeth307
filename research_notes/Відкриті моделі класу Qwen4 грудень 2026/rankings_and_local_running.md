# Open-weight LLMs of the Qwen4 / Flash-Next / DeepSeek-Flash class: independent rankings and local running on 64 GB RAM + 12 GB VRAM (state as of 5 Dec 2026)

*Method note: all pages read on 5 Dec 2026. "Vendor-reported" = the model maker's own numbers (often relayed by a third party). "Estimate" = not measured. Several numbers come from pages read through an automated extractor or from search-result summaries; these are flagged "(snippet)". The official arena.ai leaderboard returned HTTP 403 and the Morph SWE-bench Pro page returned HTTP 429, so mirrors/aggregators were used there.*

## 1. Independent rankings: top open-weight models (late Nov / early Dec 2026), where Qwen3.8-Flash-Next, Qwen4-35B-A3B and DeepSeek V4/V4.1-Flash sit, and which closed models they match

### Takeaway
On Artificial Analysis (AA) Intelligence Index v5.0.2 (live leaderboard, early Dec 2026) the top open-weight model is Kimi K3.1 Pro at 47 (2.8T total / 104B active), far behind the closed frontier (Claude Fable 5.2 Max 65; GPT-6.2 Astra Max 62; Gemini 4 Neon Xhigh 62). The reader's class scores about 25–32: DeepSeek V4.1 Flash 1017 (Max) 32, Qwen3.8-Flash-Next 28, Qwen4-35B-A3B (Xhigh) 25. That puts it level with GPT-6 Luna Max (28) and Mistral Large 4 (26), below Grok 4.7 Xhigh (35) and Claude Haiku 5.5 Max (37), and at roughly half the frontier score. On the LMArena/Arena text board (December 2026 mirror) the best open models score 1459–1493. DeepSeek V4.1 Flash (1463) is within about 8 points of GPT-5.5 (1471) and Claude Sonnet 5.5 (1469). Epoch AI estimates that open-weight models lag the frontier by about 4 months (May 2026).

### Cited Findings

#### Artificial Analysis Intelligence Index (v5 / v5.0.2)
- AA announced Intelligence Index v5 on **27 Oct 2026**. New benchmarks: FrontierCode 2.0 and Terminal-Bench-Science. Upgraded: HLE-Diamond (replaces Humanity's Last Exam), AA-Omniscience v1.1 and CritPt v2. Retained: AA-Briefcase, AutomationBench-AA, GDP.pdf and Terminal-Bench 4.0. Removed: GDPval-AA v2.1, SciCode and **AA-LCR v1.1** (AA's long-context test). — [AA: Announcing Intelligence Index v5](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5)
- Scores at the v5 launch (27 Oct 2026): Claude Opus 5.5 (max) 58; GPT-6 Astra (max) 57; GPT-6.1 Sol (max) 55; Gemini 4 Argon (high) 50; Kimi K3.1 Pro 46 (marked "weights not yet released" at that time); Claude Haiku 5.5 (max) 36; **DeepSeek V4.1 Flash 1017 (max) 32 (open weights)**; GLM-5.3 (max) 32 (open weights). The article says the top five models are all from Anthropic and OpenAI. — [AA v5 article](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5)
- Live AA leaderboard (early Dec 2026; the page shows "Updated" with no date). Closed models: **Claude Fable 5.2 Max 65**; Claude Fable 5.2 Xhigh / High 62 / 62; **GPT-6.2 Astra Max 62**; **Gemini 4 Neon Xhigh 62**; Gemini 4 Carbon High 60; Claude Opus 5.5 Max 59; GPT-6.2 Sol Max 57; Claude Sonnet 5.5 Max 55; Gemini 4 Hydrogen Xhigh 54; GPT-6.1 Terra Max 51; Gemini 4 Argon High 51; **Claude Haiku 5.5 Max 37; Grok 4.7 Xhigh 35; GPT-6 Luna Max 28**; Gemini 3.5 Flash-Lite 12. — [AA LLM leaderboard](https://artificialanalysis.ai/leaderboards/models)
- Same leaderboard, other models: MiniMax-M4 47; Qwen4 Max 43; GLM-5.4 Max 42; **DeepSeek V4.1 Flash 1017 Max 32**; MiniMax-M3.1-Flash 29; **Qwen3.8-Flash-Next 28**; GLM-5.3-Flash Max 28; Mistral Large 4 High 26; **Qwen4 35B A3B Xhigh 25**; DeepSeek V4 Pro 0813 Max 23; Mistral Medium 3.5 5; Gemma 4 E4B Reasoning 5; gpt-oss-120b High 4; Gemma 4 31B Reasoning 4; Gemma 4 26B A4B Reasoning 4; Mistral Small 4 Reasoning 4. The page itself labels only Kimi K3.1 Pro (47), Amazon Ergo (38) and Tencent Hy4 (35) as open weights. Its FAQ says **52 of the 127 ranked models are open weights**. — [AA LLM leaderboard](https://artificialanalysis.ai/leaderboards/models)
- AA open-weights view (Index v5.0.2, as extracted; only 11 rows were visible):
  1. Kimi K3.1 Pro: 47 (2.8T/104B, 1M context)
  2. Amazon Ergo: 38 (1.1T/55B)
  3. Tencent Hy4: 35 (774B/50.2B)
  4. **DeepSeek V4.1 Flash 1017 (Max): 32 (552B/16B)**
  5. ERNIE 5.5 Flash Preview (Baidu): 31 (280B/14B)
  6. Inkling 2 Small (Thinking Machines): 31 (594B/17B)
  7. Mistral Large 4 (High): 26 (1.1T/52B)
  8. **Qwen4 35B A3B (Xhigh): 25 (35B/3B, 984k context)**
  9. K2 Horizon 375B A23B: 18
  10. Beam 1.0 (Reflection): 18 (501B/23B)
  11. Nemotron 3.5 Super VL: 14 (120B/12B)

  Qwen3.8-Flash-Next, MiniMax and GLM were not in the extracted rows, so the view was incomplete. — [AA open-source models page](https://artificialanalysis.ai/models/open-source)
- On AA v5.0.2, Qwen4-35B-A3B scores 25, against 28 for Flash-Next and 20 for Qwen3.8-27B (all at xhigh effort). It is **#1 among 17 open models with 4–40B parameters**. Other AA figures: HLE-Diamond 11.1%; AA-Omniscience non-hallucination rate 79.6%; 175M output tokens to run the index; $0.55 and 15.7 min per task; API output 218 tok/s. — [Neurohive, 4 Dec 2026](https://neurohive.io/en/news/qwen4-35b-a3b-open-model/)
- Akita's post (4 Dec 2026) quotes AA v5.0.2 as: Qwen4 35B A3B 25, Qwen3.8 27B 20, **Inkling 2 Mini 20**, Mistral Large 4 26, GPT-6 Luna 28, DeepSeek V4.1 Flash 32, **MiMo-V2.6-Pro 30**. — [AkitaOnRails, 4 Dec 2026](https://akitaonrails.com/en/2026/12/04/llm-open-source-benchmark-qwen-4-35b-the-new-champion/)
- **Older index versions (not comparable with v5):**
  - 30 Apr 2026: Kimi K2.6 54, MiMo V2.5 Pro 54 and DeepSeek V4 Pro (Max) 52, against GPT-5.5 (xhigh) 60, Gemini 3.1 Pro Preview 57 and Claude Opus 4.7 (max) 57. The open-to-closed gap was 6 points. — [AA: Recent open weights model launches (30 Apr 2026)](https://artificialanalysis.ai/articles/recent-open-weights-model-launches)
  - v4.1 (≈mid-2026): GLM-5.2 (51) led open weights, ahead of DeepSeek V4 Pro (max, 44) and MiniMax M3 (44). — [AA GLM-5.2 article](https://artificialanalysis.ai/articles/glm-5-2-is-the-new-leading-open-weights-model-on-the-artificial-analysis-intelligence-index) (snippet)
  - v4.3: GLM-5.3 Flash 42, Qwen3.8 2.4T A95B 40, DeepSeek V4 Pro 0813 (max) 36. — [AA v4.3](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v4-3) (snippet)
- Secondary report: AA's October 2026 index put the best open model 12 points behind the leader. — [Traictory, 16 Oct 2026](https://traictory.com/news/2026-10-16-open-weight-gap-seven-months)

#### LMArena (rebranded "Arena")
- LMArena was rebranded "Arena" on 28 Jan 2026. — [Wikipedia: Arena (AI platform)](https://en.wikipedia.org/wiki/Arena_(AI_platform)) (snippet). lmarena.ai/leaderboard/text now 301-redirects to arena.ai/leaderboard/text, which returned HTTP 403 to our fetcher.
- Metatext mirror of Arena text Elo ("Updated December 2026", no day given):
  - Top of the board: #1 Gemini 4 Carbon 1539; #2 Gemini 4 Argon 1528; #3 Gemini 4 Neon 1523; #4 Claude Opus 5.5 1514; #5 Claude Fable 5.1 1512.
  - Open-weight families: **#12 MiMo-V2.6-Pro 1493**; #16 Qwen3.8 Max 1485 (a closed "Max" tier); **#24 Kimi K3 1475; #25 GLM 5.3 1475; #27 GLM 5.3 Flash (TEE) 1472**; #29 GLM 5.2 1470; **#35 DeepSeek V4.1 Flash 1463**; #38 Kimi K3.1 Pro 1459; #44 DeepSeek V4 Pro 0423 1451; #59 Gemma 4 31B 1443; #68 Qwen3.8 27B 1438; #75 Gemma 4 26B A4B 1434; **#76 DeepSeek V4 Flash 0423 1432**; #84 MiniMax M3 1426; #107 Mistral Large 4 1414; #153 gpt-oss-120b 1365; #168 Inkling 2 Mini 1344.
  - Closed reference points: #28 GPT-5.5 1471; #30 Claude Sonnet 5.5 1469.
  - **Qwen4 and Qwen3.8-Flash-Next do not appear.** The mirror does not mark licences, and it shows no WebDev Arena scores.

  — [Metatext LMArena Elo, Dec 2026](https://metatext.io/benchmarks/lmarena-elo)
- The Sophon mirror ("updated 27d ago") has the same ordering on a different scale: gemini-4-carbon 1231, mimo-v2-6-pro 1193, qwen3-8-max 1187. Its own chart alt-text says 1539. This scale discrepancy is unexplained. — [Sophon Arena text](https://sophon.at/leaderboards/lmarena-text)
- LMArena Agent Index (2 Dec 2026): Kimi K3.1 Pro (max) is the top open entry at 1146.1, "well behind the leading proprietary entries". — [BenchLeader: LMArena Agent Index](https://www.benchleader.com/benchmarks/lmarena_agent_index) (snippet)

#### SWE-bench and other agentic leaderboards
- SWE-bench Verified, top open-weight results (aggregators disagree):
  - Beam 1.0 (Reflection AI) is the top open model at **81.6%** (#8 overall). — [llm-stats SWE-bench Verified](https://llm-stats.com/benchmarks/swe-bench-verified)
  - Ornith-1.5-397B at **86%** (unconfirmed elsewhere), Beam 80.9%, Inkling-Small 80.2%. — [ai-tldr open-source coding](https://ai-tldr.dev/models/best/open-source-coding/)
  - DeepSeek-V4-Pro-Max at **80.6%**, "top open-weights, tied with Gemini". The page is dated Nov 2026 but its table is labelled Sept 2026. — [Morph SWE-bench Pro page](https://www.morphllm.com/swe-bench-pro) (snippet; fetch blocked with 429)
- **DeepSeek V4 Flash 0731, vendor-reported:**
  - SWE-bench Verified 73.7 / 78.6 / 79.0 (non-think / high / max)
  - GPQA Diamond 71.2 / 87.4 / 88.1
  - Terminal-Bench 2.1: 82.7

  — [Morph: DeepSeek V4 Flash](https://www.morphllm.com/deepseek-v4-flash) (snippet)
- Akita's independent "benchmark-v4" (Rails sabotage gauntlet, from earlier posts):
  - GPT-6 Luna (Codex) 95.5
  - **DeepSeek V4.1 Flash 92.5**
  - Claude Sonnet 5: 91.0
  - GPT-6 Sol: 91.0
  - **Qwen3.8 Flash-Next 91.0** (RTX 5090 quant) / 92.5 (B300)
  - dense Qwen3.8-27B 80.5

  Qwen4 has not yet been run on v4. The author's projection of 92–95 is speculation. — [AkitaOnRails, 4 Dec 2026](https://akitaonrails.com/en/2026/12/04/llm-open-source-benchmark-qwen-4-35b-the-new-champion/)

#### Epoch AI
- Epoch (29 May 2026): "Since the start of the year, open-weight models have lagged the state of the art by four months." — [Epoch AI on X](https://x.com/EpochAIResearch/status/2060451576779886942?lang=en-GB)
- Further detail, reported second-hand:
  - The average gap is 8 ECI points.
  - On private benchmarks the gap is 8–10 months, against 4–6 months on public ones.
  - Epoch's earlier estimate was a 3-month gap (Jan 2023–Oct 2025).

  — [AlphaSignal](https://alphasignal.ai/news/epoch-finds-open-weight-ai-models-trail-closed-frontier-by-four-months)
- Epoch's Cyber ECI (16 Oct 2026) puts the best open-weight model 6–7 months behind the closed frontier. GLM-5.3 has the top open-weight Cyber ECI score, 160.10. — [The Superintelligence News](https://thesuperintelligencenews.com/articles/open-weight-ai-cyber-capability-gap-tracker-epoch-caisi-anthropic-glm-5-3); [Traictory](https://traictory.com/news/2026-10-16-open-weight-gap-seven-months)

#### LiveBench
- No November or December 2026 snapshot was found. The BenchLM mirror of the **25 Jun 2026** release has GLM-5.2 as the top open-weight row at 73.2%, followed by Inkling 71.7% and DeepSeek V4 Pro 71.6%. — [BenchLM LiveBench](https://www.benchlm.ai/benchmarks/liveBench)
- llmrun.dev category boards (undated):
  - GLM 5.2 is the top open model on LiveBench Coding (79.7).
  - Kimi K3 is the top open model on LiveBench 2026 Reasoning (90.7).

  — [llmrun LiveBench coding](https://llmrun.dev/benchmark/livebench-coding?show=all); [llmrun LiveBench2 reasoning](https://llmrun.dev/benchmark/livebench2-reasoning?show=all)

### Inferences
- On AA v5.0.2 the reader's class lines up with these closed models:
  - DeepSeek V4.1 Flash (32) sits between GPT-6 Luna Max (28) and Grok 4.7 Xhigh (35), and below Claude Haiku 5.5 Max (37).
  - Qwen3.8-Flash-Next (28) equals GPT-6 Luna Max (28).
  - Qwen4-35B-A3B (25) is about level with Mistral Large 4 High (26).
  - All three are about 30–40 points below the frontier (59–65). Under v5, open-versus-closed gaps look much larger than under v4.x (6 points in April 2026). This is partly an artefact of the harder v5 benchmark mix (HLE-Diamond, FrontierCode 2.0, Terminal-Bench 4.0).
- On human-preference Arena text the differences are compressed. DeepSeek V4.1 Flash (1463) is within about 6–8 Elo of GPT-5.5 and Claude Sonnet 5.5. In one practitioner's coding gauntlet, V4.1 Flash and Flash-Next are level with Claude Sonnet 5 and GPT-6 Sol. In practical coding this class therefore behaves like the previous generation's mid-tier closed models, not like the current frontier.
- Qwen4-35B-A3B was released on 4 Dec 2026, one day before this research. So far only AA and one practitioner (Akita) have evaluated it independently. It is not on Arena yet.
- Inside the open-weight world, the class is 15–22 AA points behind Kimi K3.1 Pro. The open leaders (Kimi K3.1 Pro 2.8T, Ergo 1.1T, Hy4 774B) are far beyond local hardware.

### Gaps
- Whether MiniMax-M4 (47) and GLM-5.4 (42) have downloadable weights could not be confirmed. AA's page does not label them open, and the open-weights view rows did not include them.
- No AA v5 score was found for the original DeepSeek V4 Flash (284B, 0731). Secondary sources quote older-index scores of "52" and "34", which cannot be compared with v5.
- The official arena.ai pages (text and WebDev) could not be read (403), so WebDev Arena standings are unknown. The Arena mirrors disagree on scale.
- The official swebench.com leaderboard was not read. The SWE-bench numbers above come from aggregators or vendors.
- No current LiveBench data was found, and no Epoch update after October 2026.

## 2. Area leaders in the 20B–300B class: coding agents, general reasoning, long context, vision, multilingual (Ukrainian/Russian)

### Takeaway
- **Coding agents:** Qwen4-35B-A3B leads repo-level coding (vendor-reported DeepSWE v1.1 61.8, NL2Repo 51.7, and a 99.9/100 practitioner score). The larger Qwen3.8-Flash-Next is still ahead on the hardest terminal and frontier-coding tests (Terminal Bench 4.1 24.2 vs 21.2; FrontierCode-AA 2.0 27.1 vs 16.1) and on AA-Briefcase.
- **General reasoning (AA index):** among models of at most about 300B total, ERNIE 5.5 Flash Preview (31) leads, then Flash-Next (28) and Qwen4-35B (25). DeepSeek V4.1 Flash (32) is now a 552B-backbone model, so it is outside the class.
- **Long context:** Qwen4 and DeepSeek V4/V4.1 Flash have native 1M windows. No independent long-context ranking exists for December 2026.
- **Vision:** Qwen4 leads its class on the vendor's video and chart tests.
- **Ukrainian/Russian:** no source measures these models.

### Cited Findings

#### Specs of the class
- **Qwen3.8-Flash-Next:**
  - 125B-parameter main model, 6B active per token
  - plus a 51B n-gram embedding system and a 4B MTP module
  - Transformers architecture name `qwen4_exp`, an "experimental preview" of the architecture behind Qwen4

  — [The Kaitchup review, 27 Aug 2026](https://kaitchup.substack.com/p/qwen38-flash-next-review-benchmarks)
  - Released 26 Aug 2026; API price $0.16 input / $0.47 output per million tokens. — [DataCamp](https://www.datacamp.com/blog/qwen3-8-flash-next) (snippet)
  - Sparse hybrid decoder with a 3:1 mix of Gated DeltaNet and Qwen Sparse Attention; 262,144 native context (1M with YaRN); Qwen Community License 1.0. — [Raschka architecture gallery](https://sebastianraschka.com/llm-architecture-gallery/models/qwen3-8-flash-next-125b-a6b/) (snippet)
- **Qwen4-35B-A3B** (published 4 Dec 2026, Apache 2.0):
  - 35B total / 3B active
  - 40 layers, in repeating blocks of three Gated DeltaNet layers and one QSA layer
  - 256 experts, 8 active plus 1 shared
  - about 20B n-gram table (10M bigrams and trigrams, in layer 2; each token reads 16 rows) and about 2B MTP
  - native 1M context; text, image and video input
  - effort levels xhigh / high / low / off

  — [Neurohive](https://neurohive.io/en/news/qwen4-35b-a3b-open-model/)
- **DeepSeek V4 Flash:** 284B total (291B on Hugging Face), 13B active. Preview released 22 Apr 2026, updated 31 Jul 2026 ("0731"). — [Aliteq, 5 Dec 2026](https://aliteq.com/how-to-run-deepseek-v4-flash-locally-hardware). 1M context; MIT licence (one source). — [Morph](https://www.morphllm.com/deepseek-v4-flash) (snippet)
- **DeepSeek V4.1 Flash is a much bigger model:**
  - 763B on Hugging Face (552B backbone plus a 196B Engram memory table)
  - 8B active during prefill, 16B during decode
  - released 10 Sep 2026; update "1017" on 17 Oct 2026

  — [Aliteq](https://aliteq.com/how-to-run-deepseek-v4-flash-locally-hardware). DeepSeek paper: "DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression". — [arXiv 2609.19969](https://arxiv.org/pdf/2609.19969)
- **Inkling 2 Mini** (Thinking Machines Lab): a 26.4B looped MoE with up to 1M context and text and image input. — [Strata release 0.2.19](https://github.com/Niko1221/Strata/releases). It scores 20 on AA v5.0.2. — [Akita](https://akitaonrails.com/en/2026/12/04/llm-open-source-benchmark-qwen-4-35b-the-new-champion/)

#### Coding agents
- Qwen's chart (vendor-reported). Columns: Qwen4-35B-A3B / Flash-Next / Qwen3.8-27B / Inkling 2 Mini.

  | Benchmark | Qwen4-35B-A3B | Flash-Next | Qwen3.8-27B | Inkling 2 Mini |
  |---|---|---|---|---|
  | DeepSWE v1.1 | **61.8** | 58.7 | 42.2 | 48.2 |
  | NL2Repo | **51.7** | 48.1 | 42.3 | 41.8 |
  | Terminal Bench 4.1 | 21.2 | **24.2** | 5.6 | 5.6 |
  | FrontierCode-AA 2.0 | 16.1 | **27.1** | 14.9 | 15.1 |
  | APEX Agents v1.1 | 59.0 | **61.0** | 47.5 | 50.9 |
  | AA-Briefcase v1.1 (Elo) | 1486 | **1567** | 1391 | 1263 |
  | AutomationBench-AA | **57.9** | 55.9 | 48.2 | 41.8 |
  | Work360 | 42.9 | **43.7** | 37.1 | 30.4 |

  — [Neurohive](https://neurohive.io/en/news/qwen4-35b-a3b-open-model/)
- Akita benchmark-v3: 18 adversarial multi-language tasks, hidden tests, RTX 5090, published 4 Dec 2026.

  | Model and quant | Mean score | Perfect tasks | Timeouts | Wall time | Output tokens |
  |---|---|---|---|---|---|
  | **Qwen4-35B-A3B UD-IQ4_NL** | **99.9** | 16/18 | 0 | 63.0 min | 747.1k |
  | **Looped Qwen3.8 IQ3_S (T=2, Strata)** | **99.3** | 15/18 | 0 | 56.1 min | 277.0k |
  | Stock Qwen3.8 IQ3_S (Basalt) | 98.4 | 15/18 | 2 | 76.3 min | 679.7k |
  | Inkling 2 Mini NVFP4-MX8 | 94.3 | 13/18 | 1 | 34.1 min | 771.5k |

  Hard canary, three runs each: Qwen4 100/100/100; stock Qwen3.8 100/96/100. The author says Qwen4 "dethroned" Qwen3.8 as his daily driver. — [AkitaOnRails](https://akitaonrails.com/en/2026/12/04/llm-open-source-benchmark-qwen-4-35b-the-new-champion/)
- A "Looped" Qwen3.8-Flash-Next adapter of about 268 MB exists on Hugging Face. — [alesha-pro/Looped-Qwen3.8-Flash-Next](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next) (snippet). Strata 0.2.26 ships an optional "Loop add-on". — [Strata releases](https://github.com/Niko1221/Strata/releases)

#### General reasoning
- AA v5.0.2 ranking for models of at most about 300B total: ERNIE 5.5 Flash Preview (280B/14B) 31 > Qwen3.8-Flash-Next 28 = GLM-5.3-Flash 28 > Qwen4-35B-A3B 25 > Qwen3.8-27B 20 = Inkling 2 Mini 20 > gpt-oss-120b 4, Gemma 4 31B 4. — [AA open-source](https://artificialanalysis.ai/models/open-source); [AA leaderboard](https://artificialanalysis.ai/leaderboards/models); [Akita](https://akitaonrails.com/en/2026/12/04/llm-open-source-benchmark-qwen-4-35b-the-new-champion/)
- GPQA, vendor-reported:
  - Flash-Next 91.7; Qwen3.8-27B 89.2; Qwen4-35B 86.9; Inkling 2 Mini 86.9. — [Neurohive](https://neurohive.io/en/news/qwen4-35b-a3b-open-model/)
  - DeepSeek V4 Flash 0731 (max) 88.1. — [Morph](https://www.morphllm.com/deepseek-v4-flash) (snippet)
- HealthBench Professional (vendor-reported): Qwen4 47.4 vs Flash-Next 34.8. — [Neurohive](https://neurohive.io/en/news/qwen4-35b-a3b-open-model/)

#### Long context
- Native context windows:
  - Qwen4-35B-A3B: 1M (AA lists 984k). — [Neurohive](https://neurohive.io/en/news/qwen4-35b-a3b-open-model/); [AA open-source](https://artificialanalysis.ai/models/open-source)
  - DeepSeek V4.1 Flash: 1M. — [AA open-source](https://artificialanalysis.ai/models/open-source)
  - Flash-Next: 262K native, 1M with YaRN. Unsloth says the agentic benchmarks used the 256K non-YaRN context. — [Unsloth docs](https://unsloth.ai/docs/models/qwen3.8-next)
- AA removed AA-LCR (its long-context reasoning test) in v5, so AA no longer gives an independent long-context number. — [AA v5](https://artificialanalysis.ai/articles/artificial-analysis-intelligence-index-v5)
- In Qwen4 "only 10 of its 40 layers keep a KV cache". One user reports 262K context on an RTX 3060 12 GB at the same speed at which Qwen3.6-35B-A3B managed 150K. — [X post @DogukanUrker](https://x.com/DogukanUrker/status/2128790762590531681) (snippet, unverified)
- Akita ran a quality check on Strix Halo up to 101k context. — [Akita](https://akitaonrails.com/en/2026/12/04/llm-open-source-benchmark-qwen-4-35b-the-new-champion/)

#### Vision / multimodal
- Vendor-reported scores, Qwen4-35B / Flash-Next / Qwen3.8-27B / Inkling 2 Mini:
  - VideoIndex: 52.9 / 51.4 / 51.9 / 44.0
  - Chartography: 27.8 / 24.6 / 27.8 / 22.1

  — [Neurohive](https://neurohive.io/en/news/qwen4-35b-a3b-open-model/)
- A Qwen4 vision projector ships as `mmproj-Qwen4-35B-A3B-BF16.gguf`. — [ngquocvinh GGUF](https://huggingface.co/ngquocvinh/Qwen4-35B-A3B-GGUF)
- Nemotron 3.5 Super VL (120B/12B) scores 14 on AA. — [AA open-source](https://artificialanalysis.ai/models/open-source)
- A "DeepSeek-V4-Flash-Vision-Exp" variant exists; ik_llama.cpp PR #2431 adds runtime support. — [ik_llama.cpp PR #2431](https://github.com/ikawrakow/ik_llama.cpp/pull/2431) (snippet)
- In the ro99/strata engine, GLM-5.3-Flash is listed as text-only and Gemma 4 31B accepts text and images. — [ro99/strata](https://github.com/ro99/strata)

#### Multilingual: Ukrainian and Russian
- UNLP 2026 gold-standard Ukrainian grammar benchmark (347 expert-written multiple-choice questions):
  - GPT-OSS-120B is strongest overall, above 54% in several settings.
  - Mistral-Medium-2508 scores 46.7–49.1%.
  - Most models stay below 43%.
  - Gemma 3 12B IT leads among multilingual models.

  — [UNLP 2026 paper](https://aclanthology.org/2026.unlp-1.12.pdf)
- Lapa LLM leaderboard for Ukrainian, announced about a year ago (≈Dec 2025): Lapa LLM, MamayLM and Gemma top the averages. — [dev.ua](https://dev.ua/en/news/liderbord-llm-iaki-shariat-ukrainsku-1766502718)
- UA-Legal-Bench evaluates 11 LLMs from 3B to 675B on Ukrainian legal reasoning. — [arXiv 2605.29170](https://arxiv.org/pdf/2605.29170)
- A Ukrainian legal-text leaderboard with self-reported entries lists Nemotron Super 3 (120B) first at 83.1. — [BenchmarkList](https://benchmarklist.com/benchmarks/ukrainian_legal_text_benchmark_edrsr_subset/)

### Inferences
- For local coding agents in this class, the choice is between Qwen4-35B-A3B and Flash-Next:
  - Qwen4-35B-A3B is the strongest per-parameter choice for SWE-style repo work.
  - Flash-Next (125B) still has more headroom on hard terminal and frontier coding, and on knowledge-heavy tasks (GPQA 91.7, AA-Briefcase).
  - Looped Flash-Next on Strata reached near-perfect practitioner scores while producing about 2.5× fewer output tokens than stock.
- DeepSeek's "Flash" line is no longer in the 300B class: V4.1 Flash is a 552B backbone plus a 196B Engram table. The 284B V4 Flash (0731) is the last DeepSeek model in the class.
- For Ukrainian there is no evidence about Qwen3.8, Qwen4 or DeepSeek V4. The only 2026 grammar benchmark suggests that even large open models score below 55%.

### Gaps
- No independent long-context leaderboard (MRCR, Fiction.LiveBench, RULER-type) for Nov/Dec 2026 was found for these models.
- No independent vision leaderboard (MMMU-type) for this class was found. The vision numbers above are vendor-reported.
- No Ukrainian or Russian evaluation of Qwen3.8-Flash-Next, Qwen4 or DeepSeek V4 was found. No Russian-language leaderboard was found at all.
- Sizes, licences and quality of GLM-5.3-Flash (AA 28), MiniMax-M3.1-Flash (AA 29), ERNIE 5.5 Flash Preview (31) and Tencent Hy4-Flash were not established. Their quants for local use were not checked.

## 3. Local inference engines (Dec 2026): Strata, llama.cpp, ik_llama.cpp, KTransformers, Ollama, LM Studio, vLLM/SGLang — which supports which model

### Takeaway
"Strata" refers to two unrelated projects. The reader's engine is almost certainly **Niko1221/Strata** (MIT, about 52k GitHub stars, v0.2.28 released 5 Dec 2026). It supports:
- Qwen3.8-Flash-Next with 1–3-bit ISTA-DASLab quants
- Qwen4-35B-A3B (from 0.2.26, 4 Dec 2026)
- Hy4-Flash, Inkling 2 Mini, Qwen3.6-35B-A3B and Ling-3.2-Air

It does **not** support DeepSeek V4 Flash.

Support in the other engines:
- **llama.cpp mainline:** Flash-Next (from late August 2026), Qwen4-35B-A3B (build b12973+), DeepSeek V4 Flash, and V4.1 Flash (merged 25 Oct 2026).
- **ik_llama.cpp:** PRs for Flash-Next and V4/V4.1 Flash.
- **KTransformers:** runs V4 Flash, but needs about 250 GB RAM.
- **Ollama:** no official Qwen4 or Flash-Next entry was found (Flash-Next only as a community upload), and V4.1 Flash is cloud-only.
- **LM Studio:** no evidence either way.
- **vLLM/SGLang:** support these models on large GPUs but lack a CPU-expert path for 12 GB cards.

### Cited Findings

#### Strata (Niko1221/Strata), the engine the reader uses
- **What it is:** a free MIT-licensed desktop and terminal app (`strata launch`) with OpenAI- and Anthropic-compatible APIs. It works with Claude Code, Codex CLI and OpenCode.
- **Repository stats:** 51.9k stars, 6.0k forks, 10,848 commits.
- **Windows:** installer `Strata-0.2.28-windows-x64-setup.exe`, plus a PowerShell install.
- **Minimum hardware:** "Every pack starts on a 6 GiB graphics card or a Mac with 16 GiB".
- **Supported GPUs and platforms:** RTX 20/30/40/50, Radeon RX 7700–7900 / RX 9060–9070 / AI PRO R9700, Intel Arc (Linux), Apple Silicon, Strix Halo, DGX Spark.
- **Models and packs:**
  - **Qwen4-35B-A3B:** Strata packs Compact 11.49 GB, Balanced 22.64 GB and Ultra 28.08 GB; Unsloth UD-Q4_K_XL, UD-IQ4_XS and UD-IQ3_XXS.
  - **Qwen3.8-Flash-Next:** ISTA-DASLab quants (recommended) Q2_0, IQ2_XS, IQ3_XXS and IQ3_S, plus a Coder IQ1_M; Unsloth UD-IQ4_XS to Q8_0; Gyro-S/M; Swift 1.5; NVFP4; OrcaRouter.
  - **Tencent Hy4-Flash:** SQ-64, SQ-96 and SQ-128 packs, named for their RAM requirement.
  - **Qwen3.6-35B-A3B** and **Ornith-1.5-35B-A3B**.
  - **Inkling 2 Mini.**
  - **DeepSeek V4 Flash is not listed.**

  — [GitHub Niko1221/Strata](https://github.com/Niko1221/Strata)
- **Release notes:**

  | Version | Date | Notable changes |
  |---|---|---|
  | **0.2.28** | 5 Dec | Download queue and resume; reuse of existing model files; Hugging Face or ModelScope source. Engine 0.1.75.1 reads long Qwen4 prompts 1.5–4× faster (RTX 5090, 16K prompt on Compact: 4.9 s → 1.9 s). |
  | **0.2.27** | 4 Dec | Qwen4 UD GGUF loads with image input; in-app Qwen4 installs including UD-IQ4_XS and UD-IQ3_XXS; fp16, fp8 and k8v8 cache types. |
  | **0.2.26** | 4 Dec | Qwen4-35B-A3B with its own engine `strata-q4-lite`. Context: `.strata` tiers up to 512K, Unsloth GGUF up to 1M. CUDA 12.9 and 13.0 including RTX 50 (Blackwell). Optional MTP draft file and Loop add-on. |
  | **0.2.25** | 3 Dec | Ling-3.2-Air (`strata-ling32`). |
  | **0.2.24** | 2 Dec | Hy4-Flash GGUF on NVIDIA (about 128 GB RAM for the full model). Inkling 2 Mini defaults to FP8 KV: on an RTX 5070, decode on a 4K document rises from 37.5 to 46.3 tok/s. RTX 50 users should update to driver 580 or newer for the CUDA 13 engine. |
  | **0.2.23** | 27 Nov | DFlash 2 drafter on by default; IQ3_S prompt reading about 2× faster; custom `.gguf` and `.strata` files; fixes a Windows crash on start with GGUF models. |
  | **0.2.22** | 25 Nov | Q2_0 Qwen setup with MTP on AVX-512 CPUs with CUDA, HIP or SYCL cards. |
  | **0.2.21** | 24 Nov | DSpark drafter for Unsloth GGUF. |
  | **0.2.21.1** | 24 Nov | Setup reserves card memory for the first 32K tokens only. At 128K on a 16 GB card, experts on the card rise from 3.9 to 9.1 GiB, and decode after a 100K-token document goes from 13 to 22 tok/s. |
  | **0.2.20** | 22 Nov | Shared 4-tier GPU/RAM/CPU/SSD MoE planner for Flash-Next, HY-4 Flash and Inkling 2 Mini; `--kv-offload auto`; DSpark fix giving 6.5 → 61.9 tok/s on 12 GB GPUs; fix for a Windows WDDM regression on a 16 GB RTX 4070 Ti SUPER (IQ3_XXS). |
  | **0.2.19** | 22 Nov | Inkling 2 Mini; SQ-10 fits fully on 12 GiB cards. |

  — [Strata releases](https://github.com/Niko1221/Strata/releases)
- Akita tested Strata v0.2.26 (`strata-q4-lite` 0.1.74) against llama.cpp. On the RTX 5090 and on Strix Halo, Strata trailed llama.cpp in prefill, decode and cache reuse for Qwen4. It is "expected to suit 12 to 24 GB cards through expert offloading". — [Akita](https://akitaonrails.com/en/2026/12/04/llm-open-source-benchmark-qwen-4-35b-the-new-champion/)

#### The other "Strata" (ro99/strata) and third-party sites
- ro99/strata is a separate Apache-2.0 C++20/CUDA engine (11 stars). It states "Four bits is the floor" for weights, caches, KV storage and drafts, so it has **no 2/3-bit support**. It supports Gemma 4 31B, DeepSeek-V4-Flash-0731, Laguna S 2.1, Inkling Small, GLM-5.2, GLM-5.3-Flash and Kimi-K3. Example decode: GLM-5.3-Flash MXFP4 at 3.88 tok/s. It does not mention Qwen3.8 or Qwen4. — [GitHub ro99/strata](https://github.com/ro99/strata)
- stratallm.org is a third-party site that says it is "Not affiliated with or endorsed by the Strata project". It also promotes RunPod referrals. Its speed claims for an RTX 4070 12 GB + 64 GB RAM conflict with each other (12–18, 21.4, 25–38 and 45–65 tok/s across tiers). — [stratallm.org](https://stratallm.org/)

#### Basalt and other niche engines
- **Basalt:** an MIT fork of Strata, described as "the fastest inference engine for Qwen3.8-Flash-Next on Blackwell". It uses `.basalt` files; Basalt 0.2.0+ requires format version 2. — [HF jesdga/Qwen3.8-Flash-Next-Basalt](https://huggingface.co/jesdga/Qwen3.8-Flash-Next-Basalt) (snippet). Akita used Basalt v0.5.7 and v0.6.2 for stock Qwen3.8 and Inkling 2 Mini; there is "no Qwen4 engine release yet". — [Akita](https://akitaonrails.com/en/2026/12/04/llm-open-source-benchmark-qwen-4-35b-the-new-champion/)
- **capy-flash** (community, NVFP4 and GSQ-RCO experts, not GGUF): on 2× RTX 5070 Ti 16 GB with 96 GB DDR5, the GSQ-RCO ~3-bit "64GB edition" decoded at 125 tok/s on one GPU (reasoning) and 233 on two. — [HF Flash-Next speed thread](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/discussions/3)
- **Magnitude** streams experts from SSD for DeepSeek V4.1 Flash. — [Aliteq](https://aliteq.com/how-to-run-deepseek-v4-flash-locally-hardware)
- **Unsloth Desktop** (macOS, Windows, Linux) runs Flash-Next with MTP on by default. — [Unsloth docs](https://unsloth.ai/docs/models/qwen3.8-next)

#### llama.cpp (mainline)
- **Qwen3.8-Flash-Next (`qwen4_exp`):** secondary guides say support merged about 27 Aug 2026 and that the n-gram table lookup runs on the host. — [DEV Community hands-on](https://dev.to/oooocean66/hands-on-qwen38-flash-next-and-a-glimpse-into-qwen4s-design-philosophy-llamacpp-support-2p2c); [aiengineeringfromscratch](https://aiengineeringfromscratch.com/guides/qwen3-8-flash-next) (snippets). Users ran PR #27742 at launch. — [HF speed thread](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/discussions/3)
- **Flash-Next options in Unsloth's docs:**
  - `--ple <engram file>` loads the n-gram ("Engram/PLE") table and needs build **b12233+**.
  - MTP: `-md <MTP gguf> --spec-type draft-mtp --spec-draft-n-max 5`. MTP gives 1.3–1.7× speed.
  - The PLE/n-gram layer can be offloaded to SSD via mmap.

  — [Unsloth docs](https://unsloth.ai/docs/models/qwen3.8-next)
  - Contradiction: an HF discussion argues that SSD offload of the hashed n-gram lookup is impractical. It points to a fork, strix-llama.cpp, that does put the table on disk. — [HF discussion #11](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/discussions/11) (snippet)
- **Qwen4-35B-A3B:** needs build **b12973+**. Examples use `-ngl 99 --cpu-moe`, with `-ngl`, `--n-cpu-moe` or `--cpu-moe` to adjust offload. — [ngquocvinh GGUF](https://huggingface.co/ngquocvinh/Qwen4-35B-A3B-GGUF). Neurohive reports day-one support in Transformers, llama.cpp, vLLM, SGLang and MLX. — [Neurohive](https://neurohive.io/en/news/qwen4-35b-a3b-open-model/)
- **DeepSeek:** V4 Flash 0731 has been tested on build b10273. — [ComputingForGeeks](https://computingforgeeks.com/run-deepseek-v4-flash-locally/). Mainline **V4.1 Flash support merged 25 Oct 2026 (PR #31086)**. — [Aliteq](https://aliteq.com/how-to-run-deepseek-v4-flash-locally-hardware)
- **MoE offload flags in community use:**
  - `--n-cpu-moe N` (`-ncmoe`) and `--cpu-moe`
  - `--fit on --fit-target 1024–1536` (automatic placement)
  - `-ot per_layer_token_embd=CPU`
  - n-gram speculative decoding `ngram-mod`
  - q8_0 or q4_0 KV

  Some community forks add `--moe-expert-cache`. — [HF speed thread](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/discussions/3); [llama.cpp discussion #28588](https://github.com/ggml-org/llama.cpp/discussions/28588)
- **Windows memory issue** ([discussion #28588](https://github.com/ggml-org/llama.cpp/discussions/28588), 8–9 Sep 2026):
  - Setup: Windows 11, 16 GB VRAM, 64 GB RAM, Flash-Next UD-Q4_K_XL, build b10850. The model consumed nearly all system RAM.
  - Suggestions: `--no-mmap` (to avoid Windows committing the file to virtual memory) and dropping `--no-repack` / `-ot per_layer_token_embd=CPU`.
  - The author's fix was moving to IQ2_M.

#### ik_llama.cpp
- The README lists Qwen-3.8-Flash-Next (PR 2365), DeepSeek-V4.1 (PR 2455, vision PR 2545) and DeepSeek-V4-Flash-Vision-Exp (PR 2431). — [ik_llama.cpp](https://github.com/ikawrakow/ik_llama.cpp) (snippet)
- A draft PR adds "Deepseek V4.1 Flash support (7–8 tok/sec on a single 3090)". — [ik_llama.cpp PR #2449](https://github.com/ikawrakow/ik_llama.cpp/pull/2449) (snippet)

#### KTransformers
- DeepSeek-V4-Flash (284B/13B) at **~28 tok/s** decode, verified 22 Jul 2026:
  - Hardware: 1× RTX 5090 + 2× Xeon Gold 6138, 256 GB DDR4-2400.
  - Setup: int4 ("AMXINT4") experts, top-6 routing reduced to top-4, upstream PR ktransformers#2088.
  - Memory: about 24 GB VRAM and about 138 GB CPU-resident experts. The author's hard minimum is about **250 GB system RAM**: "a 128 GB system cannot".
  - What did not work: 2-bit/ternary post-training quantization and fewer than 4 experts both "break coding". vLLM lacks a CPU-expert path on this hardware.

  — [Gist: DeepSeek-V4-Flash on KTransformers](https://gist.github.com/RockmSockmJesus/30a195ccd9b62e981ec2676a99a57b7e)

#### Ollama and LM Studio
- **Ollama library:** official `qwen3.6:35b-a3b` tags (Q4_K_M about 24 GB). No official `qwen4` entry appeared in search results on 5 Dec 2026. — [Ollama qwen3.6](https://ollama.com/library/qwen3.6:35b-a3b) (snippet)
- **Flash-Next on Ollama:** only a community upload, `frob/qwen3.8-flash-next:125b-a6b-q8_0`. — [Ollama frob/qwen3.8-flash-next](https://ollama.com/frob/qwen3.8-flash-next:125b-a6b-q8_0) (snippet)
- **DeepSeek V4.1 Flash on Ollama:** cloud tags only (`:cloud`, `:1017-cloud`), no local download. — [Aliteq](https://aliteq.com/how-to-run-deepseek-v4-flash-locally-hardware)
- **Ollama speculative decoding (unverified blog):** Ollama 0.34 reportedly turns speculative decoding on by default, with MTP on for Qwen 3.6, Qwen 3.8 and Gemma 4 26B. — [RunAIHome](https://runaihome.com/blog/ollama-034-speculative-decoding-default-home-lab-2026/) (snippet)
- **LM Studio:** no source on its support for Flash-Next, Qwen4 or DeepSeek V4 was found.

#### vLLM and SGLang
- Flash-Next FP8 on a vLLM nightly, 2× RTX PRO 5000 72 GB, 262k context: 102–105 tok/s decode. — [HF speed thread](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/discussions/3)
- SGLang with V4.1 Flash NVFP4 was tested by NVIDIA on 4× GB300, with the Engram tables in host memory. — [Aliteq](https://aliteq.com/how-to-run-deepseek-v4-flash-locally-hardware)

### Inferences
- The reader's 2–3-bit Flash-Next setup can only be Niko1221/Strata (or a fork such as Basalt), because ro99/strata refuses anything below 4-bit.
- Strata is the strongest option for models that exceed 12 GB VRAM. On 12 GB cards it roughly doubles to triples llama.cpp decode for Flash-Next (see Q4).
- For models that fit, llama.cpp is ahead of Strata. Akita measured this for Qwen4 on a 32 GB card.
- On Windows with partial offload, mmap behaviour and RAM commit are the main pitfalls. Strata's Windows fixes landed only on 22–27 Nov 2026, so staying on the newest release (0.2.28) matters.

### Gaps
- No LM Studio support information. Ollama's official status for Qwen4 is unclear because the model is only one day old.
- KTransformers support for Qwen3.8-Flash-Next and Qwen4 was not found.
- The merge status of the ik_llama.cpp PRs (2365, 2455, 2449) was not checked directly.
- Strata release notes before 0.2.19 were not read: when 256K context, int8 KV or k8v4 arrived for Flash-Next is not documented here.

## 4. What runs on 64 GB DDR5 + 12 GB VRAM (Ryzen 9 9955HX + RTX 5070 Ti Laptop), expected speeds, long-context effect, practical ceiling, and what 96 GB would unlock

### Takeaway
- **The ceiling at 64 + 12 GB** is Qwen3.8-Flash-Next (125B-A6B plus a 51B n-gram table) at 1–3 bits, with experts split across VRAM, RAM and NVMe. On 12 GB desktop cards with 64 GB RAM, Strata measures 36–66 tok/s decode, against about 18–22 tok/s on stock llama.cpp. The reader's 40–45 tok/s at 256K fits this range.
- **Qwen4-35B-A3B fits easily,** even at Q6_K/Q8_0 with offload, at about 44 tok/s at 262K on a 12 GB card (one unverified report). It now matches or beats Flash-Next on practical coding benchmarks.
- **DeepSeek V4 Flash (284B) does not fit:** its smallest GGUF is 82.5 GB. V4.1 Flash is far beyond reach.
- **A 96 GB upgrade** (AMD's official maximum) gives 108 GB combined. That opens V4 Flash at 1–2 bits, Flash-Next at 4 bits, and Strata's Hy4-Flash SQ-96 pack. DeepSeek V4.1 Flash stays out of reach except through slow SSD streaming.

### Cited Findings

#### Platform
- AMD's spec for the Ryzen 9 9955HX: maximum memory **96 GB**, DDR5, 2 channels, SO-DIMM. — [AMD product page](https://www.amd.com/en/products/processors/laptop/ryzen/9000-series/amd-ryzen-9-9955hx.html) (snippet). Third-party spec databases list DDR5-5600. — [LaptopMedia](https://laptopmedia.com/processor/amd-ryzen-9-9955hx/) (snippet)
- 128 GB is unofficial. One user reports 128 GB working on the related **9955HX3D** in an ASUS ROG Strix G16FR, with long POST times and BIOS issues. — [ASUS ROG forum](https://rog-forum.asus.com/t5/rog-strix-series/asus-rog-strix-g16fr-amd-9955hx3d-ram-upgrade-issue-96gb-128gb/td-p/1109089) (snippet)

#### File sizes: Qwen3.8-Flash-Next
- Unsloth GGUFs (GB):

  | Quant | Size (GB) |
  |---|---|
  | UD-IQ1_S | 72.5 |
  | UD-IQ1_M | 74.5 |
  | UD-Q2_K_XL | 78.9 |
  | UD-IQ3_XXS | 82.0 |
  | UD-Q3_K_XL | 90.0 |
  | UD-IQ4_XS | 93.7 |
  | UD-Q4_K_XL | 111.3 |
  | UD-Q5_K_XL | 158.3 |
  | UD-Q6_K_XL | 169.2 |
  | Q8_0 | 188.2 |

  — [Unsloth docs (Dynamic V3.1 update, 4 Nov 2026)](https://unsloth.ai/docs/models/qwen3.8-next)
- Engram (n-gram) tables, GB, with relative RMSE against BF16: BF16 102.4; Q8_0 54.4 (0.0053); Q5_1 38.4 (0.0376); IQ4_NL 28.8 (0.0757). — [Unsloth docs](https://unsloth.ai/docs/models/qwen3.8-next)
- Unsloth's memory requirements (RAM + VRAM), standard / with MTP:

  | Bits | Standard | With MTP |
  |---|---|---|
  | 1-bit | 32 GB | 76 GB |
  | 2-bit | 42 GB | 80 GB |
  | 3-bit | 50 GB | 91 GB |
  | 4-bit | 64 GB | 97–115 GB |
  | 5-bit | 80 GB | 164 GB |
  | 8-bit | 128 GB | 200 GB |
  | BF16 | 355 GB | 355 GB |

  The same page also says "at least 75 GB of RAM or unified memory", which is internally inconsistent with the table. — [Unsloth docs](https://unsloth.ai/docs/models/qwen3.8-next)
- Measured footprints on an RTX 4070 12 GB + 64 GB DDR5 machine: the Strata IQ3_XXS set is **75.8 GiB**, split across RAM, VRAM and NVMe; the llama.cpp "AD-4.27bpw" set is 88 GiB. — [carteakey.dev](https://carteakey.dev/blog/local-inference/qwen3-8-27b-vs-flash-next/)

#### File sizes: Qwen4-35B-A3B (56B on Hugging Face including the n-gram table and MTP)
- Community GGUF (ngquocvinh), with KL divergence against BF16 and top-1 token match:

  | Quant | Size (GB) | KLD | Top-1 |
  |---|---|---|---|
  | Q8_0 | 59.99 | 0.023 | 93.9% |
  | Q6_K | 51.31 | 0.030 | 92.9% |
  | Q5_K_S | 40.21 | 0.048 | 91.4% |
  | Q4_K_M | 36.08 | 0.089 | 87.8% |
  | IQ4_XS | 30.97 | 0.107 | 87.4% |
  | IQ3_XXS | 25.85 | 0.279 | 78.3% |
  | Q3_K_M | 28.93 | 0.584 | 71.8% |
  | IQ2_M | 23.85 | 0.478 | 71.9% |
  | Q2_K | 24.99 | 0.900 | 64.1% |

  The repo recommends Q5_K_S for high fidelity and IQ4_XS for compact use. **IQ-quants are much closer to BF16 than K-quants at 2–3 bits.** — [ngquocvinh/Qwen4-35B-A3B-GGUF](https://huggingface.co/ngquocvinh/Qwen4-35B-A3B-GGUF)
- Other size figures:
  - llama.cpp Q4_K_M is 32.9 GB and Q8_0 is 49 GB.
  - Unsloth gives about 21–25 GB at 4-bit, about 41 GB at 8-bit, and 72 GB at BF16 without the n-gram table (113.6 GB with it).
  - The editors estimate about 36 GB for Q4_K_M with a 128K cache.

  — [Neurohive](https://neurohive.io/en/news/qwen4-35b-a3b-open-model/)
- Strata tiers: Compact 11.49 GB, Balanced 22.64 GB (4.85 bpw), Ultra 28.08 GB. Unsloth UD-IQ4_NL is 33.1 GB (KLD 0.0474). Akita recommends **UD-IQ3_XXS for 16–18 GB GPUs**. — [Akita](https://akitaonrails.com/en/2026/12/04/llm-open-source-benchmark-qwen-4-35b-the-new-champion/)

#### File sizes: DeepSeek V4 Flash (0731) and V4.1 Flash
- **V4 Flash** Unsloth GGUFs:

  | Quant | Size |
  |---|---|
  | UD-IQ1_S | 82.5 GB |
  | UD-IQ2_M | 90.9 GB |
  | UD-Q2_K_XL | 96.8 GB |
  | UD-IQ3_XXS | 104 GB (97.05 GiB loaded) |
  | UD-IQ3_S | 116 GB |
  | UD-IQ4_XS | 137 GB |
  | UD-Q4_K_XL | 155 GB |
  | UD-Q8_K_XL | 162 GB |

  Memory guidance from the same page: about 96 GB for IQ1_S, 128 GB for 2/3-bit, 192 GB for 4/8-bit. Measured on CPU only (16 threads, Xeon 8488C), UD-IQ3_XXS gave 12.33 tok/s prefill and 5.61 tok/s decode, with a 104.4 GiB peak RSS. — [ComputingForGeeks (updated 5 Dec 2026)](https://computingforgeeks.com/run-deepseek-v4-flash-locally/)
- Unsloth recommends UD-IQ3_XXS (103 GB) and "at least 110 GB RAM". — [Unsloth DeepSeek-V4 docs](https://unsloth.ai/docs/models/deepseek-v4) (snippet). Unsloth's announcement: "lossless 4-bit on 168 GB RAM and 3-bit on 110 GB RAM… V4 Flash 0731 outperforms V4 Pro". — [Unsloth on X](https://x.com/UnslothAI/status/2083231049434435596) (snippet)
- **V4.1 Flash** Unsloth GGUFs:
  - 1-bit: IQ1_S 233.0 GB; IQ1_M 250.4 GB
  - 2-bit: IQ2_XXS 300.5 GB; Q2_K_XL 334.8 GB
  - 3-bit: IQ3_XXS 394.7 GB
  - 4-bit: Q4_K_XL 500.7 GB
  - official release: 510.3 GB

  Minimum RAM + VRAM with the Engram table on SSD: **122.4 GB (IQ1_S)**, 165.3 GB (IQ2_XXS), 233.5 GB (IQ3_XXS). Unsloth says 1-bit "can run on 64 GB of RAM, but more slowly". Magnitude's authors report about 10 tok/s on an RTX 5090 with 64 GB RAM and about 17 tok/s with 128 GB, using ISTA-DASLab 2-bit (author-reported). — [Aliteq](https://aliteq.com/how-to-run-deepseek-v4-flash-locally-hardware)

#### Measured speeds: Qwen3.8-Flash-Next on 12–16 GB VRAM with 64 GB RAM
- **carteakey.dev** (i5-12600K, **RTX 4070 12 GB, 64 GB DDR5**, SN770 NVMe; 31 Aug – 18 Oct 2026):

  | Setup | Prefill (tok/s) | Decode (tok/s) | Max context | Host RAM |
  |---|---|---|---|---|
  | Stock llama.cpp, AD-4.27bpw | about 200–385 | 20.5–22.1 (25.3–27.1 with MTP) | 96k (q8_0 KV) | about 50 GiB RSS |
  | **Strata, IQ3_XXS** | **1,138–2,013** | **53.2–65.8** (up to 74.8 with a Q8_0 PLE table) | 128k (k8v4 KV) | 48–52 GiB RSS |

  The author's rough quality index (an estimate, not measured): Flash-Next BF16 100, served quant about 90, Qwen3.8-27B BF16 about 87. — [carteakey.dev](https://carteakey.dev/blog/local-inference/qwen3-8-27b-vs-flash-next/)
- **dab56** (**RTX 3060 12 GB**, Ryzen 5 3600, **64 GB DDR4-2666**, ≈early Nov 2026, **256k context**):
  - **llama.cpp**, UD-Q2_K_XL, `-ncmoe 43–44`, PLE on CPU, q4_0 KV: prefill 135–215 tok/s on a 27K prompt; decode 17.6–18.3 tok/s, or about 40 with ngram-mod on code edits.
  - **Strata 0.2.13**, int8 KV: UD-Q2_K_XL with the DFlash2 drafter gave **1,072 prefill and 38.5–39.5 decode** on new text (61.4 on code). IQ3_S with MTP gave 741 prefill and **35.9–37.2 decode** (63.2–63.7 on code).

  — [HF Flash-Next speed thread](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/discussions/3)
- 16 GB cards with 64 GB RAM, all on llama.cpp:
  - RTX 5080 16 GB + 64 GB DDR5 (13 Sep), UD-IQ3_XXS at 32k context, PLE mmap'd from NVMe: about 24.7 tok/s decode, 27.5–29 with ngram-mod. The poster says loading PLE from NVMe made 64 GB workable.
  - RTX 5070 Ti 16 GB + 5060 Ti 16 GB + 64 GB, UD-IQ3_XXS: average 23.3 tok/s decode and 86.9 tok/s prefill.
  - RTX 5070 Ti 16 GB + **128 GB**, Q4_K_XL at 131k, `--n-cpu-moe 48`: 628 tok/s prefill, 14.9 tok/s decode.
  - **No laptop-GPU results were reported in the thread.**

  — [HF speed thread](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/discussions/3)
- Strata 0.2.20: the DSpark drafter fix took one 12 GB GPU (model not named) from 6.5 to 61.9 tok/s. — [Strata releases](https://github.com/Niko1221/Strata/releases)
- Strix Halo, Strata HIP, Flash-Next: Q2_0 at 55–65 tok/s decode and 371 tok/s prefill; IQ3_XXS 50–57 / 347; IQ3_S 47–51 / 338. UD-Q4_K_XL hung the machine. — [Akita](https://akitaonrails.com/en/2026/12/04/llm-open-source-benchmark-qwen-4-35b-the-new-champion/)

#### Measured speeds: Qwen4-35B-A3B
- RTX 3060 12 GB with only 16 GB RAM, Unsloth IQ4_XS, 262K context with vision: **about 44 tok/s decode and about 780 tok/s prefill** (social-media report, unverified). — [X @DogukanUrker](https://x.com/DogukanUrker/status/2128790762590531681) (snippet)
- llm-bench.io community runs: best 149.9 tok/s, average about 52; RTX 3080 Ti best 57.4. — [llm-bench.io](https://llm-bench.io/models/qwen4-35b-a3b) (snippet)
- RTX 5090, 32k prefill: llama.cpp UD-IQ4_NL decodes at 198–239 tok/s with 8,300 tok/s prefill; Strata Balanced 112–162 / 2,845. Strix Halo: llama.cpp ROCm with MTP 44.9–65.2 / 974; Strata 43.2–44.3 / 421. — [Akita](https://akitaonrails.com/en/2026/12/04/llm-open-source-benchmark-qwen-4-35b-the-new-champion/)
- Akita's hardware recommendation: "12 to 16 GB cards: llama.cpp with UD-IQ3_XXS for agents; Strata Balanced for models that exceed VRAM." — [Akita](https://akitaonrails.com/en/2026/12/04/llm-open-source-benchmark-qwen-4-35b-the-new-champion/)

#### Other models that fit at 64 + 12 GB
- **Inkling 2 Mini** (26.4B looped MoE, AA 20): Strata SQ-10 fits fully on 12 GiB cards. On an RTX 5070, decode on a 4K document is 46.3 tok/s with FP8 KV. — [Strata releases](https://github.com/Niko1221/Strata/releases)
- **Tencent Hy4-Flash:** Strata SQ-64 / SQ-96 / SQ-128 packs, named for their RAM requirement. The full GGUF needs about 128 GB RAM. An RTX 5090 + 128 GB DDR5 reached 128.25 tok/s on SQ-64. — [Strata README](https://github.com/Niko1221/Strata); [Strata releases](https://github.com/Niko1221/Strata/releases)

#### Effect of long context
- llama.cpp on Windows, 16 GB VRAM, 64 GB RAM, Flash-Next Q4_K_XL, `--n-cpu-moe 36`: **15.2 tok/s at 65K context vs 8.3 tok/s at 128K**. — [llama.cpp discussion #28588](https://github.com/ggml-org/llama.cpp/discussions/28588)
- More decode-versus-depth reports:
  - RTX 6000 PRO + 5090 setup: 60 tok/s at the start, about 30 after 128k.
  - 4× RTX 5090: 84 tok/s at 4.5K depth, 32.5 at 93K.
  - M1 Ultra: 39.5 → 31.6 (100K) → 28.2 (200K).
  - A forked llama.cpp with `--moe-expert-cache` (RTX 5090): 47 → 57 tok/s at 239K, against stock llama.cpp falling 32 → 12.

  — [HF speed thread](https://huggingface.co/unsloth/Qwen3.8-Flash-Next-GGUF/discussions/3)
- Strata 0.2.21.1: reserving card memory for only the first 32K tokens freed VRAM for experts (3.9 → 9.1 GiB at 128K on a 16 GB card). Decode after a 100K-token document rose from 13 to 22 tok/s. — [Strata releases](https://github.com/Niko1221/Strata/releases)
- Qwen4 keeps KV in only 10 of 40 layers, so 262K context runs at roughly the same speed as shorter contexts on a 12 GB card (unverified social-media report). — [X @DogukanUrker](https://x.com/DogukanUrker/status/2128790762590531681) (snippet)

### Inferences
*(the estimates here are the researcher's own and are labelled as such)*
- **The reader's numbers are typical.** 40–45 tok/s for Flash-Next at 2–3 bits and 256K on Strata sits between the RTX 3060 + DDR4 result (36–40 tok/s on new text at 256K) and the RTX 4070 + DDR5 result (53–66 tok/s at 128K).
  - Gains are more likely from Strata updates (DFlash2/DSpark drafters, the Loop add-on, the 32K-reservation planner) than from changing engine.
  - Code-editing workloads already show 60+ tok/s with drafting.
- **Memory bandwidth (estimate):** DDR5-5600 dual-channel gives a theoretical 89.6 GB/s (5600 MT/s × 8 B × 2 channels). That is about 1.6–2× the dab56 DDR4-2666 box. RAM-resident expert reads are the decode bottleneck under offload, which is why DDR5 machines report higher decode.
- **Practical ceiling at 64 + 12 GB = 76 GB:** the 125B-A6B Flash-Next at 1–3 bits, with the n-gram table mmap'd from NVMe. Strata's Hy4-Flash SQ-64 pack is a candidate peer, but its quality and size were not verified. Any 280B-class MoE (DeepSeek V4 Flash 82.5 GB+, ERNIE 5.5 Flash 280B) exceeds RAM + VRAM even at 1 bit.
- **Qwen4-35B-A3B is the most practical upgrade path at the current RAM size.**
  - It is AA-rated slightly below Flash-Next (25 vs 28) but slightly ahead in Akita's practical coding benchmark.
  - It can run at near-lossless Q6_K (51.3 GB) or Q8_0 (49–60 GB) with experts offloaded, or at IQ4_XS / UD-IQ3_XXS mostly on the GPU, at much higher prefill.
  - **Estimate:** about 40–60 tok/s decode on a 12 GB laptop GPU, based on 44–60 tok/s on desktop 12 GB cards. Laptop power limits may reduce this.
- **What 96 GB would unlock (96 + 12 = 108 GB combined; estimates):**
  - **DeepSeek V4 Flash 0731:** UD-IQ1_S (82.5 GB) comfortably and UD-IQ2_M (90.9 GB) tightly. UD-Q2_K_XL (96.8 GB) and IQ3_XXS (104 GB, Unsloth wants ≥110 GB) are borderline or too tight on Windows. Decode is unmeasured on such hardware; a rough upper bound is about 15–20 tok/s from about 4 GB of active weights per token over about 90 GB/s, with realistic results likely lower. KTransformers' tested path needs about 250 GB, so it is not an option.
  - **Flash-Next at 4 bits:** UD-IQ4_XS is 93.7 GB, and Unsloth's 4-bit standard requirement is 64 GB, or 97–115 GB with MTP.
  - **Strata's Hy4-Flash SQ-96 pack.**
  - **DeepSeek V4.1 Flash stays out of reach** (122.4 GB minimum at 1 bit), except via SSD-streaming engines (Magnitude about 10 tok/s at 64 GB, author-reported).
  - 128 GB is outside AMD's spec; one forum report covers a different chip (9955HX3D).

### Gaps
- No measurements were found on an **RTX 5070 Ti Laptop** or any 12 GB laptop GPU for these models. All 12 GB data is from desktop RTX 3060/4070 cards, and laptop power-limit effects are unquantified.
- No measured DeepSeek V4 Flash speeds on a 12–16 GB GPU with 96–128 GB RAM were found. The only figures are CPU-only (5.61 tok/s) and DGX Spark (about 19.1 tok/s, second-hand).
- How Unsloth's Flash-Next GGUF sizes break down between experts and the Engram shard is unclear, and the "75 GB minimum" conflicts with the 32–50 GB table.
- No measured file sizes were found for the ISTA-DASLab Q2_0, IQ2_XS, IQ3_XXS and IQ3_S Flash-Next quants used by Strata.
- Sizes and quality for Hy4-Flash, GLM-5.3-Flash, MiniMax-M3.1-Flash and ERNIE 5.5 Flash quants were not established.
- Quality loss of 2–3-bit Flash-Next against BF16 is not independently measured. The only figures are carteakey's rough estimate (about 90 vs 100) and anecdotes. One note.com post claims a 2-bit V4 Flash GGUF matched the cloud model on 16 questions, an anecdote only. — [note.com zephel01](https://note.com/zephel01/n/nfd4bc96cf483?hl=en) (snippet)
