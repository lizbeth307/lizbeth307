# Non-Chinese open-weight LLMs vs the Qwen4 / Qwen3.8-Flash-Next / DeepSeek V4-Flash class (state as of 5 Dec 2026)

Reference class (supplied by the coordinator, not verified here): Qwen3.8-Flash-Next 125B-A6B MoE (Aug 2026), Qwen4-35B-A3B (Dec 2026), DeepSeek V4-Flash 284B-A13B.
Method note: most "facts" below were gathered on 5 Dec 2026 through web search plus page fetches that a small model summarised. Primary pages (vendor blogs, HF model cards) were fetched where possible; others are secondary and are flagged. Several sources disagree, and the conflicts are recorded inline.

---

## Q1. Which notable non-Chinese open-weight models (~20B–400B, plus larger comparators) were released in 2026, especially Sep–Dec? Specs and licenses

### Takeaway
2026 was a big year for non-Chinese open weights. The closest structural analogues to the reference class are:
- **125B-A6B class:** Mistral Small 4 (119B-A6B, Apache 2.0, Mar 2026), NVIDIA Nemotron 3 Super / 3.5 Super VL (120B-A12B), Poolside Laguna S 2.1 (118B-A8B), Sarvam 105B (106B-A10B, refreshed 22 Nov 2026), Mistral Medium 3.5 (128B; architecture not stated).
- **35B-A3B class:** Thinking Machines Inkling 2 Mini (26.4B looped MoE, 20 Nov 2026), Gemma 4 26B-A4B (Apr 2026), Nemotron 3.5 Lightning (30B-A3B, Aug 2026), Laguna XS 2.1 (33B-A3B), plus the dense Meta Muse Glimmer 30B (Aug 2026) and Gemma 4 31B.
- **284B-A13B class:** Inkling-Small (276B-A12B), Cohere Command A+ (218B-A25B, May 2026), Arcee Trinity Large (400B-A13B).

Sep–Dec 2026 was dominated by very large US releases:
- Reflection Beam 1.0 (501B-A23B, Oct 16)
- Meta Muse Spark Open (816B-A42B, Oct 15)
- Mistral Large 4 (~1T-A52B, Oct 29)
- Inkling 2 Small (594B-A17B, weights Nov 12)
- Amazon Ergo (1.1T-A55B, Dec 1)

The smaller releases in that window were Nemotron 3.5 Super VL / Bolt (Oct 15), Inkling 2 Mini (Nov 20) and Sarvam-105B-1711 (Nov 22). OpenAI released no new general open-weight model; gpt-oss-120b/20b from Aug 2025 remain its only ones.

### Cited Findings

#### Master table of 2026 releases (≥~20B total), chronological
| Date (2026) | Lab | Model | Total / active params | Arch | Context | Input modalities | License | Sources |
|---|---|---|---|---|---|---|---|---|
| 28 Jan (preview); 1 Apr (Thinking) | Arcee AI (US) | Trinity Large / Trinity-Large-Thinking | 400B / 13B (HF listings show 399B; pre-release press said 420B) | MoE, 17T pretraining tokens | not found | text | Apache 2.0 at launch; family later moved to OpenMDW 1.1, applied retroactively | [TechCrunch](https://www.techcrunch.com/2026/01/28/tiny-startup-arcee-ai-built-a-400b-open-source-llm-from-scratch-to-best-metas-llama/); [arXiv 2602.17004](https://arxiv.org/abs/2602.17004); [NYU RITS](https://rits.shanghai.nyu.edu/ai/arcee-ai-releases-trinity-large-thinking-a-400b-open-reasoning-agent); [layer3labs](https://www.layer3labs.io/open-weights/american-open-weight-ai-models) |
| 6 Mar per AA (Sarvam's own blog calls it "Feb") | Sarvam (India) | Sarvam 105B | 106B / 10.3B | MoE | 128K (AA) | text | Apache 2.0 | [Artificial Analysis](https://artificialanalysis.ai/models/sarvam-105b); [Sarvam blog](https://www.sarvam.ai/blogs/sarvam-105b-1711) |
| 11 Mar | NVIDIA | Nemotron 3 Super | 120B / 12B | hybrid Mamba-2 + Transformer + LatentMoE, MTP; 25T tokens seen | 1M native | text | NVIDIA Nemotron Open Model License (weights, data and recipes released) | [NVIDIA dev blog](https://developer.nvidia.com/blog/introducing-nemotron-3-super-an-open-hybrid-mamba-transformer-moe-for-agentic-reasoning/) |
| 16 Mar | Mistral AI | Mistral Small 4 (`Mistral-Small-4-119B-2603`) | 119B / 6B (8B incl. embeddings and output; others say 6.5B) | MoE, 128 experts, 4 active | 256K | text + image | Apache 2.0 | [Mistral](https://mistral.ai/news/mistral-small-4/); [Second Talent](https://www.secondtalent.com/resources/every-mistral-ai-model-explained-compared/) |
| ~2 Apr (trackers) | Google DeepMind | Gemma 4 31B | 30.7B | dense, 60 layers | 256K | text + image (+ video frames) | Apache 2.0 | [Gemma 4 model card](https://gemma.ai/models/gemma-4/model-card/); date: [nextaimodel](https://www.nextaimodel.com/lines/google-gemma) |
| ~2 Apr | Google DeepMind | Gemma 4 26B A4B | 25.2B / 3.8B | MoE, 128 experts, 8 active + 1 shared | 256K | text + image (+ video frames) | Apache 2.0 | [model card](https://gemma.ai/models/gemma-4/model-card/); [Google blog](https://blog.google/innovation-and-ai/technology/developers-tools/gemma-4/) |
| later (launch coverage listed only 4 sizes) | Google DeepMind | Gemma 4 12B "Unified" | 11.95B | dense, encoder-free | 256K | text + image + audio | Apache 2.0 | [model card](https://gemma.ai/models/gemma-4/model-card/); launch-era guide listing 4 sizes: [Codersera](https://codersera.com/blog/gemma-4-complete-guide-2026/) |
| article 30 Apr | Mistral AI | Mistral Medium 3.5 | 128B | not stated | 256K | not stated | open weights on HF, modified MIT; self-hostable on 4 GPUs | [heise](https://heise.de/-11278054) |
| 20 May | Cohere (Canada) | Command A+ (`command-a-plus-05-2026`) | 218B / 25B | MoE | 128K (On The Wire, Seminal) vs 192K (Pydantic registry) | text + image | Apache 2.0, described as Cohere's first fully Apache 2.0 model | [BusinessWire](https://www.businesswire.com/news/home/20260520121796/en/Cohere-Releases-Command-A-An-Open-Source-Enterprise-AI-Model-Built-for-Sovereign-Critical-Infrastructure); [Codersera](https://codersera.com/blog/cohere-command-a-plus-launch-guide-2026/); [On The Wire](https://onthewire.ai/article/open-weight-models-mid-2026-scoreboard); [Pydantic](https://pydantic.dev/models/list/command-a-plus/) |
| 4 Jun | NVIDIA | Nemotron 3 Ultra | 550B / 55B (HF blog: 561B; another guide: 500B / 50B) | hybrid MoE | not verified | text | OpenMDW 1.1 per Plotly; another source says NVIDIA Open Model License | [subagentic](https://subagentic.ai/howtos/nvidia-nemotron-3-ultra-open-weights-agent-model/); [Plotly](https://plotly.com/blog/best-us-open-weight-models-2026/); [HF blog](https://huggingface.co/blog/state-of-open-models-summer-2026) |
| Jul (family) | Poolside (US) | Laguna XS 2.1 | 33B / 3B | MoE | 262K | text | OpenMDW-1.1; ships BF16, FP8, NVFP4 and INT4 | [NVIDIA model card](https://build.nvidia.com/poolside/laguna-xs-2.1/modelcard); [Poolside](https://poolside.ai/blog/introducing-laguna-xs-2-1); [HF](https://huggingface.co/poolside/Laguna-XS-2.1); [Raschka](https://sebastianraschka.com/llm-architecture-gallery/models/laguna-xs-2-1/) |
| Jul (family) | Poolside | Laguna S 2.1 | 118B / ~8B | MoE | 1M | text (coding) | OpenMDW-1.1; GGUF and MLX conversions exist | [HF](https://huggingface.co/poolside/Laguna-S-2.1); [Raschka](https://sebastianraschka.com/llm-architecture-gallery/models/laguna-s-2-1/); [NYU RITS](https://rits.shanghai.nyu.edu/ai/poolside-releases-laguna-s-2-1-a-118b-open-weight-coding-model/) |
| 15 Jul | Thinking Machines Lab (US) | Inkling (first model) | 975B / 41B (HF blog: 952B) | MoE | not found | not found | Apache 2.0 | [Axios](https://axios.com/2026/07/15/mira-murati-thinking-machines-open-weight-model-inkling); [The Decoder](https://the-decoder.com/ex-openai-cto-muratis-thinking-machines-drops-inkling-a-975b-parameter-model-that-leads-us-labs-but-trails-china/); [Plotly](https://plotly.com/blog/best-us-open-weight-models-2026/) |
| date not found (second TML model) | Thinking Machines Lab | Inkling-Small | 276B / 12B | MoE | not found | not found | Apache 2.0 | [The Decoder](https://the-decoder.com/thinking-machines-bets-on-efficiency-over-size-with-its-second-model-inkling-small/); [llm-stats](https://llm-stats.com/blog/research/inkling-small-launch); [Plotly](https://plotly.com/blog/best-us-open-weight-models-2026/) |
| 24 Jul | Swiss AI (ETH, EPFL, CSCS) | Apertus 1.5 8B / 70B | 8B, 70B | dense (continued pretraining of 1.0) | 262,144 | text + image + audio (per one report) | 1.5 license not verified | [CSCS](https://www.cscs.ch/science/computer-science-hpc/2026/apertus-15-building-the-next-generation-of-open-ai-infrastructure); [tech-insider](https://tech-insider.org/apertus-1-5-swiss-ai-262k-context-2026/) |
| 31 Jul | LG AI Research (Korea) | K-EXAONE 2.0 (`K-EXAONE-2.0-750B-A37B`) | 750B / 37B | MoE, 256 routed + 1 shared, 8 active; upcycled from K-EXAONE 236B-A23B | 262,144 | text (10 languages) | Apache 2.0 (secondary reports) | [layer3labs](https://www.layer3labs.io/guides/k-exaone-2-0-explained); [genaidaily](https://genaidaily.com/lg-releases-750-billion-parameter-open-source-model-k-exaone-2-0/); [aicybr](https://aicybr.com/blog/k-exaone-2-0-750b-a37b-hardware-serving-guide) |
| 10 Aug | Meta | Muse Glimmer 30B (`meta-models/Muse-Glimmer-30B`) | 30B (2B vision encoder + 28B decoder) | dense, 52 layers, mixed sliding/full attention; distilled from Muse | 128K per secondary sources (one says 131K; the HF blog does not state it) | text + image + video (no audio) | Apache 2.0 | [HF blog](https://huggingface.co/blog/muse-glimmer); [Meta dev page](https://developer.meta.com/ai/models/muse-glimmer/); context: [Codersera](https://codersera.com/blog/muse-glimmer-complete-guide-2026/) |
| 11 Aug | NVIDIA | Nemotron 3.5 Lightning | 30B / 3B (another source: 31.6B / 3.6B) | hybrid Mamba-Transformer MoE | 1M | text | OpenMDW-1.1 | [logeshwaran guide](https://www.logeshwaran.org/2026/10/what-is-nvidia-nemotron-every-model.html); [sumus](https://sumus.im/blog/nemotron-3-5); [NVIDIA blog](https://blogs.nvidia.com/blog/nemotron-3-5-super-vl/) (confirms an August release) |
| 5 Oct announced; 16 Oct weights | Reflection AI (US) | Beam 1.0 | 501B / ~23B | sparse MoE | 1M | text (coding focus); Mirror CLI harness open-sourced | Apache 2.0 (vendor-stated); BF16, FP8, NVFP4 | [TechCrunch](https://techcrunch.com/2026/10/05/reflection-debuts-beam-a-open-weight-ai-model-to-rival-chinese-models-at-lower-compute-cost/); [Reflection](https://reflection.ai/blog/introducing-beam); [techjacksolutions](https://techjacksolutions.com/ai-brief/reflection-ai-beam-501b-weights-live-apache-download/) |
| 15 Oct | NVIDIA | Nemotron 3.5 Super VL | 120B / 12B | hybrid MoE; ~26T pretraining tokens, RL on ~3.8M samples | 1M | text + image + video | OpenMDW-1.1; base, post-trained and NVFP4 checkpoints | [NVIDIA blog](https://blogs.nvidia.com/blog/nemotron-3-5-super-vl/); [Unite.AI](https://www.unite.ai/nvidia-releases-open-nemotron-3-5-super-vl-and-bolt-edge-models/) |
| 15 Oct | NVIDIA | Nemotron 3.5 Bolt 74B-A9B 24GB | 74B / 9B | native 2-bit quantization to fit 24 GB | not stated | not stated | not stated | [NVIDIA blog](https://blogs.nvidia.com/blog/nemotron-3-5-super-vl/) |
| 15 Oct | Meta | Muse Spark Open | 816B / 42B | MoE | up to 1M | text, image, audio, video in; text out | Muse Model License (custom, not OSI): "Built with Muse Spark Open" notice required; large Model-as-a-Service businesses need a separate agreement | [MarkTechPost](https://www.marktechpost.com/2026/10/15/meta-muse-spark-open-816b-open-weight-model/); [HF blog](https://huggingface.co/blog/meta-muse-spark-open); [Digital Applied](https://www.digitalapplied.com/blog/meta-muse-spark-open-open-weights-licence-hardware) |
| 6 Oct preview; 29 Oct weights; 5 Nov GA | Mistral AI | Mistral Large 4 ("Le Chonk", `Mistral-Large-4-1T-A52B`) | ~1T / ~52B (from the repo name) | MoE, trained from scratch | 1M | text + image | Mistral Ecosystem Open-Weight license (modified MIT): businesses offering Model-as-a-Service must get a commercial license | [Mistral](https://mistral.ai/news/mistral-large-4-oss/); [Fortune](https://fortune.com/2026/10/29/mistral-releases-new-model-large-4-and-claims-top-open-model-for-agentic-coding-and-cyber-defense/); [Second Talent](https://www.secondtalent.com/resources/every-mistral-ai-model-explained-compared/) |
| 5 Nov launch (Tinker only); 12 Nov weights | Thinking Machines Lab | Inkling 2 Small | 594B / 17B | MoE | not found | text + image | Apache 2.0 in model-card metadata (one write-up notes the repo has no LICENSE file); NVFP4 needs ~500 GB GPU memory, MXFP8 ~800 GB | [letsdatascience](https://letsdatascience.com/news/thinking-machines-lab-releases-inkling-2-small-a-594b-moe-mo-2b2a96ce); [baillie.ai](https://baillie.ai/news/2026-11-13/thinking-machines-releases-inkling-2-smalls-weights-under-apache-2-0-as-promised); [byteiota](https://byteiota.com/inkling-2-small-open-weights/); [flowtivity](https://flowtivity.ai/blog/inkling-2-small-open-weights/) |
| 20 Nov | Thinking Machines Lab | Inkling 2 Mini | 26.4B; 3.4B active (5.4B weight activations per token counting loops; AA lists 5.4B) | looped MoE: 24 stored layers, middle two blocks run 3×, 48 layer applications; pruned 384→128 experts per layer; NVFP4 + MXFP8 | not stated | vision benchmarks reported, so image input implied | Apache 2.0 (Plotly; the TML page says only "open weights") | [Thinking Machines](https://thinkingmachines.ai/news/inkling-2-mini/); [AA](https://artificialanalysis.ai/models/inkling-2-mini); [Plotly](https://plotly.com/blog/best-us-open-weight-models-2026/) |
| 22 Nov | Sarvam | Sarvam-105B-1711 (updated checkpoint) | 106B / 10.3B | MoE | 128K (AA, original) vs ~160K (Memeburn) | text | NVFP4 weights (~65 GB) and BF16 weights open; license for 1711 not re-verified (original: Apache 2.0) | [Sarvam](https://www.sarvam.ai/blogs/sarvam-105b-1711); [dev.to](https://dev.to/kargatharaaakash/try-sarvam-105b-1711-today-the-api-call-the-vllm-command-and-the-scores-to-check-first-h7i); [Memeburn](https://memeburn.com/sarvams-105b-ai-model-claims-gemini-level-results-at-a-fraction-of-the-cost/) |
| late Nov / early Dec ("announced the week of" the Plotly update) | Ricursive Intelligence (US) | Ripple-65B Preview | 65B | dense, pretrained from scratch on 12T tokens; runs on a single DGX Spark (vendor) | not found | not found | Apache 2.0 | [Plotly](https://plotly.com/blog/best-us-open-weight-models-2026/) |
| 1 Dec (re:Invent) | Amazon / AWS | Ergo | 1.1T / 55B | MoE | 1M; 128K max output; June 2026 knowledge cutoff | text | Amazon Ergo Open-Weights License (custom); on Bedrock and HF; 4-bit checkpoint ~626 GB | [VentureBeat](https://venturebeat.com/ai/amazon-debuts-open-weights-ai-model-ergo-running-at-up-to-2-200-tokens-per-second-on-its-trainium-chips); [GeekWire](https://geekwire.com/2026/amazon-shifts-ai-strategy-with-new-open-weights-ergo-model-and-faster-trainium3sr-system); [Reuters (via Wikipedia)](https://www.reuters.com/business/retail-consumer/amazon-unveils-new-open-weight-ai-model-faster-chip-annual-conference-2026-12-01/); [Plotly](https://plotly.com/blog/best-us-open-weight-models-2026/) |

#### Per-lab notes (including "nothing new" findings)
- **OpenAI.** The only general-purpose open-weight models are still gpt-oss-120b (117B / 5.1B active MoE) and gpt-oss-20b, released 5 Aug 2025 under Apache 2.0. The only later additions are gpt-oss-safeguard classifiers (Oct 2025). Secondary sources from late 2026 found no successor, roadmap or cadence commitment. One page claiming a June 2026 gpt-oss-8b / 20b-a3b / 120b-a12b release contradicts every other source and is unreliable — [OpenAI](https://openai.com/index/introducing-gpt-oss/); [gladlabs](https://www.gladlabs.io/posts/more-than-a-year-after-gpt-oss-openai-has-no-succe-b4cb6894); [frankx](https://www.frankx.ai/blog/gpt-oss-analysis-2026); params: [Plotly](https://plotly.com/blog/best-us-open-weight-models-2026/).
- **Google.**
  - Gemma 4 has five sizes: E2B (2.3B effective, 5.1B with embeddings), E4B (4.5B effective, 8B), 12B Unified, 26B A4B and 31B. E2B and E4B have 128K context and audio input. The 262K vocabulary is shared, and the whole family is under Apache 2.0 — [model card](https://gemma.ai/models/gemma-4/model-card/).
  - The technical report is arXiv 2607.02770 — [arXiv](https://arxiv.org/html/2607.02770v1).
  - Other 2026 Gemma releases per trackers: DiffusionGemma 26B-A4B (10 Jun 2026) and CellGemma (1 Dec 2026). No Gemma 4.5 was found — [nextaimodel](https://www.nextaimodel.com/lines/google-gemma); [askthisguy](https://www.askthisguy.com/en/blog/gemma-5/).
- **Meta.**
  - The frontier model was taken closed. The Avocado project was reported as proprietary, with weights not downloadable — [eWeek](https://www.eweek.com/news/meta-new-avocado-model/); [krasa.ai](https://www.krasa.ai/news/meta-avocado-delay-llama-5-closed-source-pivot-2026).
  - Meta's most capable model, Muse Wonder, has no downloadable weights — [briefs.co](https://www.briefs.co/news/meta-shares-muse-spark-open-weights-keeps-top-tier-ai-under/).
  - Meta still shipped Muse Glimmer 30B (Apache 2.0) and Muse Spark Open (custom license). Some coverage names the open model "Muse Spark 1.2" and says it shares a base with Muse Spark 1.3 — [HF blog (Muse Spark Open)](https://huggingface.co/blog/meta-muse-spark-open). HF called Glimmer Meta "reviving its open-weight roots" — [HF blog](https://huggingface.co/blog/state-of-open-models-summer-2026).
  - No new Llama-branded model was found. Llama 4 (Apr 2025) is still the latest Llama — [Plotly](https://plotly.com/blog/best-us-open-weight-models-2026/).
- **Mistral AI.**
  - API lifecycle changes:
    - Mistral Large 3 (675B per [Wikipedia](https://en.wikipedia.org/wiki/Open_weights)) and Medium 3.5 were deprecated on the API on 31 Oct 2026, retiring 30 Apr 2027.
    - Devstral 2 and both Magistral models were retired 31 Jul 2026. Reasoning now lives in Small 4 and Large 4.
    - Ministral 3 (3B / 8B / 14B) is still offered: 256K context, text + vision, Apache 2.0.
    - Voxtral 3 speech models (preview since 20 Oct 2026) are API-only.
    - Source: [Second Talent, 12 Nov 2026](https://www.secondtalent.com/resources/every-mistral-ai-model-explained-compared/).
  - Medium 3.5 replaced Devstral 2 in the Vibe CLI and became the default model in Le Chat — [heise](https://heise.de/-11278054).
  - Clipstral, an open multimodal (text / image / video) embedding model under Apache 2.0, launched 30 Nov 2026. Its size is reported as 1.2B, 1.24B or 2B — [The Next Web](https://thenextweb.com/news/mistral-clipstral-multimodal-embedding).
- **NVIDIA.**
  - The Nemotron 3 white paper (Dec 2025) promised Super and Ultra "in the coming months" — [arXiv 2512.20856](https://arxiv.org/pdf/2512.20856).
  - Nemotron 3.5 Bolt E4B (4 GB) was scheduled for 23 Oct 2026 — [NVIDIA blog](https://blogs.nvidia.com/blog/nemotron-3-5-super-vl/).
  - A technical report for 3.5 Super and Lightning was posted on arXiv on 28 Oct 2026 — [techailatest](https://techailatest.news/open-source-ai/nvidia-nemotron-3-5-super-lightning-technical-report).
  - NVIDIA and AMD each published more than 200 new model repositories in 2026, the most of any organisation — [HF blog](https://huggingface.co/blog/state-of-open-models-summer-2026).
- **Microsoft.** No Phi-5 has been released. Pages giving "Phi-5" specs are pre-release or speculative. Per third-party trackers, the newest general Phi model is Phi-4-reasoning-vision-15B (4 Mar 2026), and Phi models are MIT-licensed — [artificialwatch](https://artificialwatch.com/model/phi-5); [frankx](https://www.frankx.ai/blog/phi-analysis-2026); [nhimg](https://nhimg.org/microsoft-mai-and-phi-llm-models-guide). Google, Microsoft and IBM Granite had essentially no 2026 downloads of models above 70B — [HF blog](https://huggingface.co/blog/state-of-open-models-summer-2026).
- **IBM.** The 2026 "Granite 5.0" releases are specialised models, not a general LLM:
  - Granite Speech 5.0 2B (about 20–22 Oct 2026)
  - Granite Speech 5.0 Turbo CTC (470M)
  - Granite Vision 5.0 4B (30 Nov 2026)
  - All are Apache 2.0, except one Turbo variant under CC-BY-NC-SA — [MarkTechPost](https://www.marktechpost.com/2026/10/22/ibm-granite-speech-5-0-2b-release/); [dailyaibrief](https://dailyaibrief.com/news/ibm-releases-granite-vision-5-0-document-analysis-hRuy7MkX).
- **Allen AI (Ai2).**
  - Olmo Hybrid 7B (Mar 2026) is a fully open attention + linear-recurrent family that matches Olmo 3 MMLU with 49% fewer tokens — [Ai2 newsletter](https://allenai.org/newsletters/2026-03-newsletter).
  - Olmo-core 3 (1 Oct 2026) is a training stack, not a model — [Unite.AI](https://www.unite.ai/ai2-releases-olmo-core-3-open-training-stack-for-trillion-parameter-moes/).
  - The latest 32B-class models are Olmo 3 (Nov 2025) and Olmo 3.1 (Dec 2025) — [Wikipedia](https://en.wikipedia.org/wiki/Allen_Institute_for_AI).
  - No Ai2 model larger than 32B shipped in 2026.
- **Cohere.** Command A+ (above) consolidates Command A, A Reasoning, A Vision and A Translate. It ships in BF16, FP8 and W4A4 and runs on 2×H100 or 1×B200 — [Codersera](https://codersera.com/blog/cohere-command-a-plus-launch-guide-2026/). No newer Cohere open model was found after May.
- **xAI (now referred to as "SpaceXAI" in some sources).** Grok 2.5 weights were published in Aug 2025 under a restrictive custom license. Grok 3 was promised as open "in about 6 months", but as of Nov 2026 the xai-org Hugging Face organisation still listed only Grok-1 and Grok-2 weights. Grok 3 onward, including Grok 4.7 (Sep 2026), has no public weights — [techbuzz](https://www.techbuzz.ai/articles/xai-open-sources-grok-2-5-weights-as-musk-promises-grok-3-next); [penchan](https://penchan.co/en/market/ai/spacex/grok-open-to-closed/); [innfactory](https://innfactory.ai/en/ai-models/xai-grok/).
- **LG.** See K-EXAONE 2.0 in the table. Hardware conflict: LG's low-precision recipes use one 8×H200 node, while another source says the example needs 16×H200. BF16 weights are about 1.5 TB — [aicybr](https://aicybr.com/blog/k-exaone-2-0-750b-a37b-hardware-serving-guide); [layer3labs](https://www.layer3labs.io/guides/k-exaone-2-0-explained).
- **Upstage.** Solar Open 100B (102B MoE) was released around 17 Dec 2025. The weights license is named "Upstage Solar License" on the current HF card, while older versions and aggregators call it "Solar-Apache License 2.0". The code is Apache 2.0 — [HF card](https://huggingface.co/upstage/Solar-Open-100B). No 2026 successor was found.
- **Sarvam.** Sarvam reports that the 1711 checkpoint raised the average of 8 conversational-agent benchmarks from 42.6 to 73.9 (vendor figure). The blended price is $0.15/M tokens, and the ~65 GB NVFP4 build fits on a single 96 GB GPU — [Sarvam](https://www.sarvam.ai/blogs/sarvam-105b-1711); [Memeburn](https://memeburn.com/sarvams-105b-ai-model-claims-gemini-level-results-at-a-fraction-of-the-cost/).
- **TII (UAE).** Only small models in 2026:
  - Falcon H1R 7B (5 Jan 2026): hybrid Transformer + Mamba2 reasoning model, 256K context
  - Falcon-H1 Arabic (Jan 2026)
  - Falcon-Emirati 7B (6–7 Oct 2026)
  - Falcon OCR 1.5 (11 Sep 2026)
  - Sources: [TII](https://www.tii.ae/news/tii-launches-falcon-reasoning-best-7b-ai-model-globally-also-outperforms-larger-models); [MarkTechPost](https://www.marktechpost.com/2026/01/07/tii-abu-dhabi-released-falcon-h1r-7b-a-new-reasoning-model-outperforming-others-in-math-and-coding-with-only-7b-params-with-256k-context-window/); [FourWeekMBA](https://fourweekmba.com/ai-tii-launches-1-6b-falcon-asr-for-arabic-and-emirati-speech/).
- **Swiss AI.** Apertus has passed 4M downloads, but it is criticised as weak on key tasks — [Liip PDF](https://www.liip.ch/media/pages/press/one-year-on-has-swiss-ai-model-apertus-lived-up-to-the-hype/721b9cecd1-1788349991/one-year-on-has-swiss-ai-model-apertus-lived-up-to-the-hype.pdf).
- **ServiceNow.** Apriel 2.0, multimodal and post-trained with NVIDIA, was announced on 28 Oct 2025 and was "expected to be in production by Q1 2026". No 2026 source confirming open Apriel 2.0 weights was found. Earlier Apriel models were MIT-licensed 15B models — [BusinessWire](https://www.businesswire.com/news/home/20251028739624/en).
- **Liquid AI.**
  - LFM3 (27 Oct 2026): six ~2B-class open models covering text, vision, audio, omni and decision. LFM3-1.7B has 256K context and uses the LFM Open License v1.0 — [Unite.AI](https://www.unite.ai/?p=509907); [Liquid](https://www.liquid.ai/blog/lfm3.md).
  - The largest Liquid MoE is LFM2-24B-A2B — [Liquid](https://liquid.ai/blog/lfm2-24b-a2b).
  - Liquid published about 100 new HF repositories in 2026 — [HF blog](https://huggingface.co/blog/state-of-open-models-summer-2026).
- **Provenance caveat.** HF's summer review says some US releases above 100B "are built on Chinese models or artifacts". It lists Inkling among those that build on or use artifacts from Chinese labs, whereas Nemotron 3 Ultra / Super and Trinity-Large are listed as original American models. For US large-model releases: 29% use Apache 2.0 or MIT, 41% use custom terms and 30% declare no license — [HF blog, 14 Aug 2026](https://huggingface.co/blog/state-of-open-models-summer-2026).
- **Late-2025 models still current.** Trinity Mini (26B-A3B, 1 Dec 2025, Apache) — [arXiv](https://arxiv.org/abs/2602.17004); [NYU RITS](https://rits.shanghai.nyu.edu/ai/arcee-ai-releases-trinity-large-thinking-a-400b-open-reasoning-agent).

### Inferences
- **125B-A6B class.** Mistral Small 4 (119B-A6B) is the closest Western match by shape and license. It is 5 months older than Qwen3.8-Flash-Next and is weak on the current AA index (see Q2). Nemotron 3 Super and 3.5 Super VL are the closest by size with stronger measured scores, but they activate 2× the parameters (12B).
- **35B-A3B class.** Inkling 2 Mini (Nov 2026) is the only Western model released close in time to Qwen4-35B-A3B that comes near it on independent indices. Gemma 4 26B-A4B, Nemotron 3.5 Lightning and Laguna XS 2.1 are structurally similar but score much lower on AA v5.
- **284B-A13B class.** There is no recent Western model of that exact shape. Inkling-Small (276B-A12B) and Trinity Large (400B-A13B) are nearest by shape. On capability, the Western models matching DeepSeek V4.1 Flash on AA are much larger: Inkling 2 Small (594B-A17B) and Ergo (1.1T-A55B).
- **Licensing drift.** Newcomers (Thinking Machines, Reflection, Meta's Glimmer) chose Apache 2.0, while Mistral's and Meta's flagships moved to custom "open-weight" licenses with Model-as-a-Service restrictions. Background knowledge, not re-verified this session: Mistral Large 3 (Dec 2025) was Apache 2.0, and Gemma 1–3 used the custom Gemma Terms of Use. If correct, Gemma moved to a more permissive license in 2026 while Mistral's flagship moved to a less permissive one.

### Gaps
- Exact Gemma 4 release date: "2 Apr 2026" comes only from trackers, not a Google page. The 12B Unified release date was not found.
- Mistral Medium 3.5: dense vs MoE, exact release date and modalities not found. The heise article is dated 30 Apr 2026.
- Nemotron 3 Ultra: size conflict (550B / 55B vs 561B vs 500B / 50B), license conflict, and context window not verified. Nemotron 3.5 Lightning: 30B-A3B vs 31.6B-A3.6B. Bolt 74B-A9B: architecture and license not stated in NVIDIA's blog.
- Inkling 2 Mini: active parameters (3.4B vs 5.4B) and context window not stated by TML. Inkling and Inkling-Small context and modalities not found. The Inkling-Small release date was not found.
- Apertus 1.5 and Sarvam-105B-1711 license texts not checked. K-EXAONE 2.0 Apache 2.0 claim comes only from secondary sources.
- Not researched or nothing found: Reka (no 2026 search done), AI21 Jamba 2026, Microsoft MAI open weights, a Granite 4.x LLM above 32B, an Upstage 2026 successor, other Korean consortium models (SKT, Naver, NC AI), Japanese models (PLaMo, LLM-jp, Sarashina, Rakuten), and an exact date for Ripple-65B.
- A Liquid "LFM2.5-24B-A2B" (Oct 2026) appears in a single unverified source.

---

## Q2. How do they compare with the Qwen/DeepSeek class — vendor claims vs independent measurements

### Takeaway
On the independent Artificial Analysis Intelligence Index (apparently v5.0, a recalibrated and much harder scale), the reference models score:
- Qwen3.8-Flash-Next: 28
- Qwen4-35B-A3B (Xhigh): 25
- DeepSeek V4.1 Flash (1017, Max): 32

Western models of the same size class mostly trail by a wide margin:
- Nemotron 3.5 Super VL: 14
- Nemotron 3.5 Lightning: 6
- Muse Glimmer: 6
- Command A+: 6
- Mistral Small 4: 4
- Gemma 4 26B / 31B: 4
- gpt-oss-120b: 4

Inkling 2 Mini (20) is the clear Western exception at ~3–5B active. Matching or beating DeepSeek V4.1 Flash takes Western models 2–4× larger: Inkling 2 Small at 31 and Amazon Ergo at 38. Mistral Large 4 (26) and Muse Spark Open (25) land around the Qwen level despite having ~1T / 816B parameters. On LMArena, aggregators show Chinese models (Kimi K3, GLM-5.3) leading the open-model rankings. On Plotly's agentic data-analysis benchmark, the best US open model (Ergo, 40/43) trails the best Chinese ones (42/43).

### Cited Findings

#### Independent: Artificial Analysis Intelligence Index (leaderboard fetched 5 Dec 2026; the page shows no index version or date) — [AA leaderboard](https://artificialanalysis.ai/leaderboards/models)
| Model (AA label) | Total / active | AA Intelligence Index |
|---|---|---|
| Kimi K3.1 Pro (CN, context) | — | 47 |
| Amazon Ergo | 1.1T / 55B | 38 |
| DeepSeek V4.1 Flash 1017 Max (CN reference) | — | 32 |
| Inkling 2 Small | 594B / 17B | 31 |
| Qwen3.8 Flash Next (CN reference) | 125B / 6B | 28 |
| GLM-5.3-Flash Max (CN, context) | — | 28 |
| Mistral Large 4 High | ~1T / 52B | 26 |
| Qwen4 35B A3B Xhigh (CN reference) | 35B / 3B | 25 |
| Muse Spark Open Xhigh | 816B / 42B | 25 |
| Inkling 2 Mini | 26.4B / 3.4B | 20 |
| Reflection Beam 1.0 | 501B / 23B | 18 |
| Nemotron 3.5 Super VL | 120B / 12B | 14 |
| Inkling Xhigh | 975B / 41B | 13 |
| Nemotron 3 Ultra 550B A55B Reasoning | 550B / 55B | 12 |
| K-EXAONE 2.0 | 750B / 37B | 8 |
| Nemotron 3.5 Lightning | 30B / 3B | 6 |
| Muse Glimmer High | 30B dense | 6 |
| Command A+ | 218B / 25B | 6 |
| Mistral Small 4 Reasoning | 119B / 6B | 4 |
| Gemma 4 31B Reasoning | 31B dense | 4 |
| Gemma 4 26B A4B Reasoning | 26B / 4B | 4 |
| gpt-oss-120b High | 117B / 5.1B | 4 |
- **Scale check.** Thinking Machines quotes "AA Index v5.0" values of 20.1 for Inkling 2 Mini (tied with Qwen3.8-27B) and 4.4 for Gemma 4 31B. These match the leaderboard values above, which suggests the leaderboard is on v5.0 — [Thinking Machines](https://thinkingmachines.ai/news/inkling-2-mini/). AA's model pages give Inkling 2 Mini 20 and Beam 1.0 18 — [AA Inkling 2 Mini](https://artificialanalysis.ai/models/inkling-2-mini); [AA Beam](https://artificialanalysis.ai/models/reflection-beam).
- **Missing from the fetched leaderboard:**
  - No index value: Nemotron 3 Super, Sarvam 105B, Trinity Large Thinking, Laguna, Olmo 3 (7B only), Apertus, gpt-oss-20b, Nemotron 3.5 Bolt.
  - Not listed: DeepSeek V4 Flash, apart from a "V4 Flash Vision Max" entry without an index.
  - Source: [AA leaderboard](https://artificialanalysis.ai/leaderboards/models).

#### Independent: Plotly DataAnalyticsBench
Setup: a private 43-question agentic data-analysis exam run through OpenRouter, one run per model; reruns moved scores by up to 3 points. Published 6 Nov 2026 and updated to 1 Dec — [Plotly](https://plotly.com/blog/best-us-open-weight-models-2026/).
- US open models:
  - Ergo 40
  - Inkling 2 Small 39
  - Muse Spark Open 38
  - Inkling 2 Mini 36
  - Beam 1.0 36
  - Ripple-65B Preview 35
  - Muse Glimmer 30B 35
  - Nemotron 3 Ultra 34
  - Nemotron 3.5 Super VL 30
  - Inkling-Small 30
  - Nemotron 3 Super 29
  - Inkling 29
  - gpt-oss-120b 27
  - Gemma 4 31B 26
  - Nemotron 3.5 Lightning 19
- Chinese comparators:
  - Kimi K3.1 Pro 42
  - Tencent Hy4 42 (the article's takeaways give "Hy4 flash" 39, an inconsistency)
  - MiniMax M3.1 Flash 41
  - GLM 5.3 Flash 38
  - Qwen 3.8 27B 38
  - Closed GPT-6.1 Sol: 43
- Cost and speed per run: gpt-oss-120b $0.22 at 9 s per question; Nemotron 3.5 Super VL $0.46 at 12 s; Inkling 2 Small $1.81 at 13 s; Ergo $4.21 at 31 s.

#### Independent: LMArena (via aggregators; lmarena.ai itself not accessed)
- As of about 1 Nov 2026, the top open-weight models on Arena text were Kimi K3 (~1,488), GLM-5.3 (~1,481) and GLM-5.3 Flash (~1,477), all Chinese. Kimi K3 reportedly took #1 on the Frontend Code arena at 1,679. Rank and Elo differ between aggregators — [techjacksolutions](https://techjacksolutions.com/ai-tools/rankings/top-open-weight-llms/); [swfte](https://www.swfte.com/lmarena).
- No aggregator reported a non-Chinese open model at the top of the open-model Arena rankings.

#### Vendor claims (company-reported)
- **Inkling 2 Mini vs Qwen3.8-27B** — [TML](https://thinkingmachines.ai/news/inkling-2-mini/):
  - SWE-bench Verified: 79.2 vs 77.8
  - SWE-bench Pro v2 (Hard): 77.9 vs 73.8
  - Terminal Bench v2.1: 71.6 vs 73.0
  - MCP Atlas: 82.7 vs 77.3
  - HLE-Diamond: 15.2 vs 15.3
  - AA-Omniscience non-hallucination: 63.4 vs 71.4
  - DeepSWE v1.1: 48.2 vs 42.2; on this benchmark Nemotron 3.5 Super VL scores 24.7 and Gemma 4 31B 0.3
  - Vals Index v2.2: 46.5 (Nemotron 3.5 Super VL 29.8)
  - TML claims it leads every open model under 100B total parameters on DeepSWE and Vals. The TML page contradicts itself on ComplexConstraints (prose vs table).
- **Muse Glimmer 30B vs Gemma 4 31B vs Qwen 3.6-27B** (Meta's table) — [HF blog](https://huggingface.co/blog/muse-glimmer):

  | Benchmark | Muse Glimmer 30B | Gemma 4 31B | Qwen 3.6-27B |
  |---|---|---|---|
  | MCP Atlas | 75.5 | 54.2 | 62.5 |
  | SWE-Bench Pro | 51.2 | 36.9 | 50.2 |
  | SWE-Bench Verified | 76.0 | 66.6 | 77.2 |
  | TerminalBench 2.1 | 51.7 | 43.4 | 60.7 |
  | OSWorld-Verified | 65.9 | 58.5 | 75.6 |
  | AIME 2026 | 94.7 | 89.2 | 94.1 |
  | GPQA Diamond | 83.5 | 85.7 | 84.2 |

  Meta compares against Qwen 3.6, not 3.8.
- **Gemma 4** (Google model card, instruction-tuned) — [model card](https://gemma.ai/models/gemma-4/model-card/):

  | Benchmark | 31B | 26B A4B | 12B |
  |---|---|---|---|
  | MMLU-Pro | 85.2 | 82.6 | 77.2 |
  | AIME 2026 (no tools) | 89.2 | 88.3 | — |
  | LiveCodeBench v6 | 80.0 | 77.1 | 72.0 |
  | GPQA Diamond | 84.3 | 82.3 | 78.8 |
  | Tau2 | 76.9 | 68.2 | — |
  | Codeforces Elo | 2150 | 1718 | — |
  | HLE (no tools) | 19.5 | 8.7 | — |
  | MRCR v2 8-needle 128K | 66.4 | 44.1 | — |
- **Mistral Small 4** — [Mistral](https://mistral.ai/news/mistral-small-4/):
  - Beats GPT-OSS 120B on LiveCodeBench with 20% less output.
  - AA LCR 0.72 using ~1.6K characters of output, which Mistral says is 3.5–4× less than Qwen models need for comparable scores.
  - 40% lower end-to-end latency and 3× throughput vs Small 3.
  - No absolute SWE-bench numbers.
- **Mistral Large 4** — [Mistral](https://mistral.ai/news/mistral-large-4-oss/):
  - 48% on the AA Coding Agent Index, tied with GLM-5.3 while using 47% fewer tokens
  - FrontierCode 2.0: 19.7%, leading open models
  - Terminal-Bench 4.0: 41%
  - BrowseComp: 84.5%
  - FinWorkBench: 73.3%, second to Kimi K3 among open models
  - AA Cyber Index: 51%
- **Nemotron 3 Super** — [NVIDIA](https://developer.nvidia.com/blog/introducing-nemotron-3-super-an-open-hybrid-mamba-transformer-moe-for-agentic-reasoning/):
  - PinchBench: 85.6%, "best open model in its class".
  - Compared with GPT-OSS-120B and Qwen3-122B only in a figure, with no numbers in the text.
  - Claims over 5× the throughput of the previous Super.
- **Nemotron 3.5 Super VL** claims accuracy comparable to NVIDIA's largest reasoning model at about 1/5 of the parameters, and 5× the throughput of the next-best model in its class on the AA index — [NVIDIA blog](https://blogs.nvidia.com/blog/nemotron-3-5-super-vl/).
- **Bolt 74B-A9B** claims #1 open model in its class on PinchBench and #2 on BrowseComp — [NVIDIA blog](https://blogs.nvidia.com/blog/nemotron-3-5-super-vl/).
- **Amazon Ergo** claims #1 among US open-weight models on all 7 coding benchmarks Amazon published. Its own model card shows DeepSWE 74.2 vs Kimi K3.1 Pro 77.9 — [TestingCatalog](https://testingcatalog.com/amazon-releases-ergo-open-weights-model-for-coding-agents); [Coincentral](https://coincentral.com/?p=218891).
- **Reflection Beam** claims to match GLM-5.2 on reasoning with 3–4× fewer reasoning tokens. Not independently verified; AA gives it 18 — [TechCrunch](https://techcrunch.com/2026/10/05/reflection-debuts-beam-a-open-weight-ai-model-to-rival-chinese-models-at-lower-compute-cost/); [AA](https://artificialanalysis.ai/models/reflection-beam).
- **Thinking Machines' first model** "leads US labs but trails China" (headline framing) — [The Decoder](https://the-decoder.com/ex-openai-cto-muratis-thinking-machines-drops-inkling-a-975b-parameter-model-that-leads-us-labs-but-trails-china/).
- **Command A+** is not the top open model on blended intelligence scores; its strengths are deployment-related — [Codersera](https://codersera.com/blog/cohere-command-a-plus-launch-guide-2026/); [On The Wire](https://onthewire.ai/article/open-weight-models-mid-2026-scoreboard).

### Inferences
- **Best Western picks per reference model:**
  - vs Qwen4-35B-A3B: Inkling 2 Mini. Independent results show a gap of ~5 AA points (20 vs 25) and near-parity on Plotly (36 vs 38 for Qwen 3.8 27B). Vendor coding numbers put it at parity or ahead of Qwen3.8-27B.
  - vs Qwen3.8-Flash-Next (125B-A6B): none at parity. The best in-class Western model on AA is Nemotron 3.5 Super VL (14 vs 28). Mistral Small 4 and gpt-oss-120b (both 4) are a generation behind.
  - vs DeepSeek V4(.1)-Flash: only Inkling 2 Small (31 vs 32) and Ergo (38). Both are far too large for local use.
- **Benchmark caveat.** Gemma 4, Mistral Small 4 and gpt-oss-120b are strong on classic academic benchmarks (Gemma 4 31B GPQA 84.3, AIME 89.2). They collapse on agentic-heavy suites (AA v5 ≈ 4; DeepSWE 0.3 for Gemma 4 31B per TML). The report should therefore separate "chat/reasoning quality" from "agentic coding quality".
- **Provenance.** If non-Chinese provenance matters, Inkling's lineage caveat in the HF review should be weighed. HF lists Nemotron 3 Super/Ultra, Trinity Large and Muse Glimmer as original American models.

### Gaps
- AA values come from one leaderboard fetch summarised by a model. There is no index version or date on the page, and per-model AA pages were not checked for most models.
- No AA values were found for Nemotron 3 Super, Sarvam 105B, Inkling-Small, Laguna S/XS 2.1, Trinity Large, Apertus 1.5 or Ripple-65B.
- The official SWE-bench leaderboard (swebench.com) and LMArena were not accessed directly. LMArena Elo values come from aggregators and conflict.
- No independent head-to-head of Mistral Small 4 vs Qwen3.8-Flash-Next on SWE-bench Verified was found.

---

## Q3. Officially announced / credibly reported upcoming open models, and policy shifts

### Takeaway
The only concrete, dated Western roadmap is NVIDIA's. Nemotron 4 was announced on 1 Dec 2026, with Nemotron 4 Super due in early 2027, and an 8B Nemotron 3.5 Decision model is due mid-December 2026. Ai2 (next Olmo will be MoE) and Swiss AI (Apertus 2.0, 2027) have stated plans without firm dates. There is still no official successor to gpt-oss, no announced Gemma 5, and xAI's Grok 3 and "0.5T" open-weight promises are unfulfilled.

Policy shifts in 2026:
- Meta closed its frontier model but re-opened smaller and older-generation weights (Glimmer, Spark Open).
- Amazon, Thinking Machines, Reflection and Poolside started releasing open weights.
- Cohere went fully Apache 2.0.
- Mistral's flagship moved to a custom license with a Model-as-a-Service restriction.
- NVIDIA and Arcee adopted OpenMDW-1.1.

### Cited Findings

#### (a) Released — see Q1. Key Sep–Dec 2026 drops
- Nemotron 3.5 Super VL and Bolt 74B-A9B (15 Oct); Bolt E4B (23 Oct)
- Muse Spark Open (15 Oct)
- Beam 1.0 (16 Oct)
- Mistral Large 4 (29 Oct)
- Inkling 2 Small (12 Nov)
- Inkling 2 Mini (20 Nov)
- Sarvam-105B-1711 (22 Nov)
- Clipstral (30 Nov)
- Granite Vision 5.0 (30 Nov)
- Amazon Ergo (1 Dec)
- Sources: see the Q1 table.

#### (b) Officially announced (not yet released)
- **NVIDIA Nemotron 4**, announced 1 Dec 2026 at GTC Washington DC:
  - Nemotron 4 Super first, in early 2027; Ultra and Lightning later.
  - New architecture aimed at long-running coding and knowledge-work agents.
  - Claimed up to 5× token throughput vs comparable models.
  - Sources: [SiliconANGLE](https://siliconangle.com/2026/12/01/nvidia-previews-new-nemotron-reasoning-decision-models/); [MLQ](https://mlq.ai/news/nvidia-previews-nemotron-4-open-models-with-super-due-in-early-2027/); [Decrypt](https://decrypt.co/384364/nvidia-frontier-ai-race-nemotron-4-open-models).
- **Nemotron 3.5 Decision** (8B), expected mid-December 2026 — [SiliconANGLE](https://siliconangle.com/2026/12/01/nvidia-previews-new-nemotron-reasoning-decision-models/).
- **NVIDIA open-model coalition.**
  - Members: Mistral AI, Perplexity, Cursor, LangChain, Black Forest Labs, Reflection AI, Sarvam and Thinking Machines Lab.
  - They co-develop open frontier models on DGX Cloud that feed into Nemotron 4.
  - The first project is a base model built with Mistral, which NVIDIA pledged to open-source.
  - Sources: [NVIDIA newsroom](https://nvidianews.nvidia.com/news/nvidia-open-models-advance-frontier-for-enterprises-and-industries); [The Decoder](https://the-decoder.com/nvidia-teams-up-with-ai-labs-and-cybersecurity-firms-to-build-its-next-generation-of-open-ai-models/).
- **Ai2.** The next-generation Olmo will use an MoE architecture and aims to be the most capable Olmo yet. No date given (Olmo-core 3 post, 1 Oct 2026) — [Unite.AI](https://www.unite.ai/ai2-releases-olmo-core-3-open-training-stack-for-trillion-parameter-moes/).
- **Swiss AI Apertus 2.0.** Announced 2 Oct 2026, training on the Alps supercomputer, targeted for 2027 — [Le Temps](https://www.letemps.ch/en/cyber/digital-sovereignty/from-giotto-to-apertus-switzerland-improves-its-artificial-intelligence-models-in-a-bid-to-join-the-global-race). PublicAI says "months, not years" — [PublicAI](https://publicai.co/stories/apertus-1-5).
- **Thinking Machines.** Says it will keep studying looping in agentic settings and that "larger-scale models may follow" (no specific model announced) — [TML](https://thinkingmachines.ai/news/inkling-2-mini/).
- **Mistral.** In July 2026 it confirmed a new open-weight model entering partner early access, which CEO Mensch described as "fat but sparse". This likely became Large 4 (not confirmed) — [Tech Times](https://www.techtimes.com/articles/319798/20260706/mistral-ai-targets-frontier-gap-open-weight-model-entering-july-early-access.htm). No 2027 Mistral roadmap (e.g., Medium 4 / Small 5) was found.

#### (c) Promised-but-unfulfilled / rumoured
- **xAI.** Musk said in Aug 2025 that Grok 3 would be open-sourced "in about 6 months". As of Nov 2026 there were no Grok 3 weights. His separate promise of a 500B "0.5T" open model by end-2026 had not been met as of an Oct 2026 check — [techbuzz](https://www.techbuzz.ai/articles/xai-open-sources-grok-2-5-weights-as-musk-promises-grok-3-next); [twoweeks.lol](https://twoweeks.lol/predictions/xai-open-source-0-5t-model-2026/); [penchan](https://penchan.co/en/market/ai/spacex/grok-open-to-closed/).
- **OpenAI.** No successor announced. "gpt-oss-2" rumours are pure speculation, with no model card, repository or statement, and no committed refresh cadence — [gladlabs](https://www.gladlabs.io/posts/more-than-a-year-after-gpt-oss-openai-has-no-succe-b4cb6894); [frankx](https://www.frankx.ai/blog/gpt-oss-analysis-2026).
- **Google Gemma 5.**
  - As of 2 Dec 2026, Google had announced no name, date or size — [askthisguy](https://www.askthisguy.com/en/blog/gemma-5/).
  - Newsference reports a social-media teaser of Gemma 5, unconfirmed by Google — [Newsference](https://newsference.com/c/google-teases-gemma-5-model-family).
  - Google DeepMind's Omar Sanseviero publicly asked developers what they want in "future Gemma models" — [iamag](https://iamag.it/en/news/gemma-next-models-google-deepmind-community).
- **Microsoft Phi-5.** Only speculative "pre-release spec" pages exist; no official release — [artificialwatch](https://artificialwatch.com/model/phi-5).
- **ServiceNow Apriel 2.0.** Announced Oct 2025 for production in Q1 2026; open-weight release unconfirmed — [BusinessWire](https://www.businesswire.com/news/home/20251028739624/en).
- **Meta.** Smaller open-weight Meta models were expected to continue "as marketing exercises" while the frontier stays closed (pre-release commentary) — [krasa.ai](https://www.krasa.ai/news/meta-avocado-delay-llama-5-closed-source-pivot-2026). No announced next open Meta model was found.

#### Policy shifts (2026)
- **US big labs.** OpenAI, Anthropic, Google DeepMind, SpaceXAI and Meta Superintelligence Labs "favor a proprietary software framework, especially for larger models", attributed partly to national policy — NYT, 4 Aug 2026, as cited in [Wikipedia](https://en.wikipedia.org/wiki/Open_weights). Microsoft runs a page titled "Open weights and American AI leadership" — [Microsoft](https://www.microsoft.com/en-us/corporate-responsibility/topics/open-weight/).
- **Meta.** Frontier (Avocado → Muse Spark / Muse Wonder) is closed — [eWeek](https://www.eweek.com/news/meta-new-avocado-model/); [briefs.co](https://www.briefs.co/news/meta-shares-muse-spark-open-weights-keeps-top-tier-ai-under/). Partial re-opening with Glimmer (Apache 2.0, 10 Aug) and Spark Open (custom license, 15 Oct) — [HF blog](https://huggingface.co/blog/muse-glimmer); [layer3labs](https://www.layer3labs.io/open-weights/american-open-weight-ai-models).
- **New US open-weight entrants in 2026:**
  - Amazon (Ergo, "shifts AI strategy") — [GeekWire](https://geekwire.com/2026/amazon-shifts-ai-strategy-with-new-open-weights-ergo-model-and-faster-trainium3sr-system)
  - Thinking Machines (first model Jul 2026), Poolside (Laguna, Jul 2026) and Arcee (Trinity Large) — [layer3labs](https://www.layer3labs.io/open-weights/american-open-weight-ai-models)
  - Reflection AI (Beam, Oct 2026), which had published no weights as of Aug 2026 — [TechCrunch](https://techcrunch.com/2026/10/05/reflection-debuts-beam-a-open-weight-ai-model-to-rival-chinese-models-at-lower-compute-cost/)
- **License changes:**
  - Cohere: first fully Apache 2.0 model (Command A+) — [On The Wire](https://onthewire.ai/article/open-weight-models-mid-2026-scoreboard)
  - Arcee: retroactive switch from Apache 2.0 to OpenMDW 1.1 — [layer3labs](https://www.layer3labs.io/open-weights/american-open-weight-ai-models)
  - NVIDIA: Nemotron 3 Super is under the NVIDIA Nemotron Open Model License, while the Nemotron 3.5 line is under OpenMDW-1.1 — [NVIDIA](https://developer.nvidia.com/blog/introducing-nemotron-3-super-an-open-hybrid-mamba-transformer-moe-for-agentic-reasoning/); [Plotly](https://plotly.com/blog/best-us-open-weight-models-2026/)
  - Mistral Large 4: Mistral Ecosystem Open-Weight license with a Model-as-a-Service clause — [Mistral](https://mistral.ai/news/mistral-large-4-oss/)
  - Gemma 4: Apache 2.0 — [model card](https://gemma.ai/models/gemma-4/model-card/)
- **NVIDIA advocacy.** In July 2026 NVIDIA published an open letter opposing premature restrictions on open-weight models — [layer3labs](https://www.layer3labs.io/open-weights/american-open-weight-ai-models).
- **xAI** drifted from open to closed — [penchan](https://penchan.co/en/market/ai/spacex/grok-open-to-closed/).

### Inferences
- **Next ~3 months.** The realistic near-term Western open releases are Nemotron 3.5 Decision 8B (Dec 2026) and Nemotron 4 Super (early 2027; size not announced, but "Super" has been ~120B in Nemotron 3 and 3.5). The NVIDIA–Mistral coalition base model and a possible Gemma 5 are less certain and undated.
- **Licensing trend.** The "open-weight but custom license with a Model-as-a-Service clause" pattern (Mistral Large 4, Muse Spark Open, Ergo) is spreading among flagship releases. Apache 2.0 survives mainly for models under ~600B and for newcomers.

### Gaps
- Nemotron 4 Super's size, license and exact date were not found.
- Reuters reportedly said in Aug 2026 that NVIDIA had a trillion-parameter model in development; this was relayed in Nemotron 4 coverage, and the original was not checked.
- Amazon's follow-up plans after Ergo were not verified.
- No information on a Meta Muse Glimmer successor, the next Reflection or Poolside models, or the Mistral 2027 roadmap.

---

## Q4. Which run on a laptop with 64 GB RAM + 12 GB VRAM (RTX 5070 Ti Laptop)? GGUF sizes, engine support, speeds

### Takeaway
Comfortable fits are the ~25–35B MoE models with ~3–4B active, which work with llama.cpp expert offloading:
- **Inkling 2 Mini:** the strongest; ~17 tok/s even on an 8 GB GPU + 16 GB RAM
- **Gemma 4 26B-A4B:** Q4 ~17 GB
- **Nemotron 3.5 Lightning:** Q4 ~19–25 GB
- **Laguna XS 2.1**
- **Trinity Mini**

Dense ~30B models (Muse Glimmer Q4_K_M 17.3 GB, Gemma 4 31B) also fit in RAM, but only partly in VRAM, so they will be noticeably slower. Among ~120B MoE models:
- **gpt-oss-120b** is proven on a 12 GB GPU + 64 GB RAM desktop (11→25 tok/s after tuning).
- **Mistral Small 4 (119B-A6.5B)** fits only at ≤IQ4_XS (58.1 GB) or 3-bit (42.8–54.8 GB); its Q4_K_M (73.8 GB) is too large. No measured 12 GB speeds exist.
- **Nemotron Super-class (12B active)** and **Laguna S 2.1** are tight.

Everything above ~130B total is out of reach: Command A+, Trinity Large, Beam, Inkling 2 Small, Muse Spark Open, Mistral Large 4, Ergo and Ultra.

### Cited Findings

#### ~25–35B MoE (best fit)
- **Inkling 2 Mini** (26.4B looped MoE):
  - ~20 GB total footprint, meant for consumer laptops and desktops.
  - Ollama support at launch on Macs with ≥32 GB RAM; demoed on a 48 GB MacBook Pro M5 Pro.
  - GGUF via Unsloth and llama.cpp. Engines: SGLang, vLLM, Ollama, Unsloth, NIM, Dynamo, llama.cpp (LM Studio not mentioned).
  - Source: [TML](https://thinkingmachines.ai/news/inkling-2-mini/).
  - Community speeds:
    - RTX 4060 8 GB + 16 GB DDR4: 17.11 tok/s decode, 101 tok/s prefill at 10K context (UD-Q3_K_XL) — [X post](https://x.com/analogalok/status/2124135141555720653)
    - RTX 4090: ~70 tok/s with a 4-bit GGUF — [Runpod](https://www.runpod.io/blog/inkling-2-mini-on-runpod)
    - RX 7900 XTX: 64.6 tok/s — [llamaperf](https://llamaperf.com/model/inkling-2-mini)
    - RTX Pro 6000: up to 125 tok/s claimed by Unsloth — [Unsloth on X](https://x.com/UnslothAI/status/2124898356770263382)
  - A guide says it runs "even on a 12 GB GPU, with one long-context catch" — [aliteq](https://aliteq.com/can-you-run-inkling-2-mini-locally).
  - The community speed thread is at [HF discussion](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF/discussions/7). Early posts warned that the GGUFs were not fully supported on mainline llama.cpp at first (relayed in search results; check the commit requirement).
- **Gemma 4 26B-A4B** (Unsloth GGUF sizes) — [Unsloth HF](https://huggingface.co/unsloth/gemma-4-26B-A4B-it-GGUF):

  | Quant | Size |
  |---|---|
  | UD-IQ2_XXS | 9.92 GB |
  | UD-Q3_K_XL | 12.9 GB |
  | UD-IQ4_XS | 13.6 GB |
  | MXFP4_MOE | 16.6 GB |
  | UD-Q4_K_M | 16.9 GB |
  | UD-Q5_K_M | 21.2 GB |
  | Q8_0 | 26.9 GB |
  | BF16 | 50.5 GB |

  - An MTP drafter is also offered (Q8_0, 462 MB).
  - Runs via llama.cpp (`llama serve -hf unsloth/gemma-4-26B-A4B-it-GGUF:UD-Q4_K_M`), Ollama (`hf.co/...`) and LM Studio (link).
  - 256K context. Unsloth says it "runs almost as fast as a 4B-parameter model". No measured speeds given.
- **Nemotron 3.5 Lightning 30B-A3B:**
  - bartowski Q4_K_M: 25.48 GB — [bartowski](https://huggingface.co/bartowski/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-GGUF)
  - ggml-org Q4_0: 18.9 GB; Q8_0: 33.6 GB — [ggml-org](https://huggingface.co/ggml-org/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-GGUF/tree/main)
  - NVFP4 GGUF: 18.5 GB — [tngtech](https://huggingface.co/tngtech/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4-GGUF)
  - The Ollama library tag q4_K_M is reported at ~25 GB (sizes conflict across uploaders).
- **Laguna XS 2.1** (33B-A3B) "is compact enough to run on a Mac with 36 GB of RAM". Ships an INT4 checkpoint — [HF](https://huggingface.co/poolside/Laguna-XS-2.1); [Poolside](https://poolside.ai/blog/introducing-laguna-xs-2-1).
- **Nemotron 3.5 Bolt 74B-A9B 24GB.** Native 2-bit, built to fit 24 GB for "RTX Spark" laptops. Runtimes: llama.cpp, Ollama, LM Studio, Unsloth and vLLM — [NVIDIA blog](https://blogs.nvidia.com/blog/nemotron-3-5-super-vl/).

#### Dense ~30B
- **Muse Glimmer 30B:**
  - GGUF: Q4_K_M 17.31 GB, Q4_0 16.27 GB — [bartowski](https://huggingface.co/bartowski/Muse-Glimmer-30B-GGUF). Meta also publishes calibrated GGUFs — [Meta GGUF repo](https://huggingface.co/meta-models/Muse-Glimmer-30B-GGUF).
  - Day-0 llama.cpp support, including DFlash speculative decoding; examples use Q4_K_M — [HF blog](https://huggingface.co/blog/muse-glimmer).
  - NVFP4 on DGX Spark (vLLM): 52.55 tok/s — [NVIDIA forum](https://forums.developer.nvidia.com/t/benchmark-inferact-muse-glimmer-30b-nvfp4-w4a4/380229).
  - DataCamp reported 83.94 tok/s on an unnamed GPU — [DataCamp](https://www.datacamp.com/nl/tutorial/how-to-run-muse-glimmer-30b-locally).
  - No measured 12 GB-GPU numbers were found.

#### ~105–120B MoE (tight)
- **gpt-oss-120b**, measured on a desktop RTX 4070 12 GB + 64 GB DDR5 — [carteakey](https://carteakey.dev/blog/local-inference/optimizing-gpt-oss-120b-local-inference/):
  - Generation went from 11 to 25 tok/s after tuning, with 420+ tok/s prompt processing at 32K context.
  - Best setting: `--n-cpu-moe 31`, i.e. 31 of 36 MoE layers' experts kept on CPU.
- Other gpt-oss-120b reports:
  - An RTX 3060 12 GB + 64 GB RAM loads it with a high `--n-cpu-moe`; setting N too high can push all experts into RAM and crash a 64 GB system — [specpicks](https://specpicks.com/reviews/gpt-oss-12gb-vram-community-consensus-2026).
  - On an RTX 3090, Ollama gave ~8.5 tok/s vs llama.cpp 29.4 tok/s with `--n-cpu-moe 24` — [gpuwerk](https://gpuwerk.com/blog/moe-cpu-offload-llama-cpp/).
  - The official llama.cpp gpt-oss guide — [llama.cpp discussion](https://github.com/ggml-org/llama.cpp/discussions/15396).
- **Mistral Small 4 119B** (Unsloth GGUF sizes) — [Unsloth HF](https://huggingface.co/unsloth/Mistral-Small-4-119B-2603-GGUF):

  | Quant | Size |
  |---|---|
  | UD-IQ1_M | 32.3 GB |
  | UD-Q2_K_XL | 40.2 GB |
  | UD-IQ3_XXS | 42.8 GB |
  | UD-Q3_K_XL | 54.8 GB |
  | UD-IQ4_XS | 58.1 GB |
  | MXFP4_MOE | 71.8 GB |
  | UD-Q4_K_M | 73.8 GB |
  | Q8_0 | 126 GB |
  | BF16 | 238 GB |

  - The page (as fetched 5 Dec 2026) marks llama.cpp support as "work in progress". It gives Ollama and LM Studio instructions and requires `--jinja`.
  - Mistral's own minimum for full-precision serving is 4× H100, 2× H200 or 1× DGX B200 — [Mistral](https://mistral.ai/news/mistral-small-4/).
  - Hardware guides estimate ~2–5 tok/s for 16 GB VRAM + 64 GB RAM at Q4_K_M ("marginal"). This is an estimate, not a measurement, and guides disagree (1–2 tok/s vs 14–20 tok/s) — [craftrigs](https://craftrigs.com/articles/73-mistral-small-4-local-setup-hardware-guide/); [runaihome](https://runaihome.com/blog/mistral-small-4-local-ai-hardware-guide-2026/).
- **Laguna S 2.1** (118B-A8B): GGUF and MLX conversions exist; BF16 is ~236 GB — [NYU RITS](https://rits.shanghai.nyu.edu/ai/poolside-releases-laguna-s-2-1-a-118b-open-weight-coding-model/); [HF](https://huggingface.co/poolside/Laguna-S-2.1).
- **Sarvam-105B-1711:** the NVFP4 build is ~65 GB, aimed at a single 96 GB GPU — [Sarvam](https://www.sarvam.ai/blogs/sarvam-105b-1711).

#### Not feasible locally (for reference)
- Command A+: needs 2×H100 or 1×B200 — [Codersera](https://codersera.com/blog/cohere-command-a-plus-launch-guide-2026/)
- Inkling 2 Small: NVFP4 needs ~500 GB of GPU memory — [byteiota](https://byteiota.com/inkling-2-small-open-weights/)
- Muse Spark Open: NVFP4 ~537 GB — [MarkTechPost](https://www.marktechpost.com/2026/10/15/meta-muse-spark-open-816b-open-weight-model/)
- Ergo: 4-bit ~626 GB — [Plotly](https://plotly.com/blog/best-us-open-weight-models-2026/)
- K-EXAONE 2.0: BF16 ~1.5 TB — [aicybr](https://aicybr.com/blog/k-exaone-2-0-750b-a37b-hardware-serving-guide)
- HF recommends that labs publish official GGUFs at release; Gemma had 20.8M GGUF downloads per month vs Llama's 7.5M — [HF blog](https://huggingface.co/blog/state-of-open-models-summer-2026)

### Inferences
These are my own estimates and should be presented as such.
- **Memory budget.** About 76 GB in total (64 + 12), minus roughly 6–10 GB for the OS and apps plus KV cache, leaves about 60–66 GB for weights.
  - Mistral Small 4 therefore needs UD-IQ4_XS (58.1 GB) or smaller, and is safer at UD-Q3_K_XL (54.8 GB) or IQ3_XXS (42.8 GB).
  - gpt-oss-120b (MXFP4; ~61–65 GB from background knowledge, not re-verified) is similarly tight but proven.
  - 120B-A12B Nemotron Super-class models at 3–4 bit (an estimated ~50–65 GB) should load. Because they activate ~2× the parameters of Mistral Small 4 / gpt-oss, expect roughly half the speed.
- **Expected speeds.** Decode speed with experts in system RAM is bounded by RAM bandwidth divided by the bytes of active expert weights read per token. By analogy with the measured gpt-oss-120b result (5.1B active, 11–25 tok/s on a 12 GB GPU + DDR5 desktop):
  - Mistral Small 4 (6.5B active): maybe ~8–20 tok/s at 3–4 bit
  - 12B-active models: ~4–10 tok/s
  - ~3–4B-active 26–35B MoE models: 15–40+ tok/s
  - dense 30B: ~5–10 tok/s at Q4 with ~2/3 of layers on GPU

  Laptop DDR5 and the laptop GPU's power limits may land below these desktop figures. Treat all of these as unmeasured estimates.
- **Recommended shortlist for this laptop:**
  1. Inkling 2 Mini, the best AA score among locally runnable Western models (20)
  2. Gemma 4 26B-A4B, fast, multimodal, Apache 2.0
  3. Nemotron 3.5 Lightning, 1M context with a hybrid-Mamba design that should keep KV cache small (inferred from the architecture, not measured)
  4. gpt-oss-120b, proven but older and AA 4
  5. Mistral Small 4 at 3-bit, Apache 2.0 with vision, but marginal quality on AA v5 and llama.cpp support still flagged "WIP"
  6. Muse Glimmer 30B, if a dense multimodal agent model is wanted, accepting slower speed
- **NVFP4 on this GPU.** Background knowledge, not re-verified: the RTX 5070 Ti Laptop is a Blackwell GPU with FP4 support. Several 2026 releases ship NVFP4 (Inkling 2 Mini, Nemotron 3.5, Muse Glimmer NVFP4, Sarvam), but 12 GB is too little to hold any of them entirely. GGUF with CPU expert offload in llama.cpp, or LM Studio/Ollama built on it, remains the practical path. Ollama may be markedly slower than tuned llama.cpp for MoE offload (gpuwerk data).

### Gaps
- No community speed reports were found for an RTX 5070 Ti Laptop (12 GB) specifically, or for any 12 GB GPU + 64 GB RAM running Mistral Small 4, Nemotron 3 Super / 3.5 Super VL, Laguna S 2.1, Sarvam 105B, Muse Glimmer or Gemma 4 31B.
- GGUF sizes not verified for: Gemma 4 31B, gpt-oss-120b, Nemotron 3 Super / 3.5 Super VL, Laguna XS / S 2.1, Inkling 2 Mini (per-quant), Trinity Mini, Bolt 74B-A9B (as GGUF), Sarvam-105B-1711 (as GGUF).
- Current mainline llama.cpp support status for Mistral Small 4 (flagged WIP) and for Inkling 2 Mini's looped architecture was not confirmed.
- Whether LM Studio supports Inkling 2 Mini, Muse Glimmer and Mistral Small 4 was not explicitly confirmed. Unsloth pages show LM Studio links for Gemma 4 and Mistral Small 4.
