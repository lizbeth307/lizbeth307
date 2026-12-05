# Open-weight LLMs from other Chinese labs (not Qwen, DeepSeek, Kimi, GLM or MiniMax), as of 5 Dec 2026

Scope reminder: the reference class is Qwen3.8-Flash-Next (125B-A6B), Qwen4-35B-A3B (Dec 2026) and DeepSeek V4-Flash (284B-A13B).

Source-quality note: most 2026 coverage is on aggregator or SEO sites. Primary or near-primary pages I opened directly:
- HF card inclusionAI/Ling-3.0-flash
- Shanghai AI Lab news page
- The Register (4 Dec 2026)

The following were seen only as search snippets:
- X posts by StepFun, Artificial Analysis, Meituan LongCat and KwaiKAT
- Tencent's Hy4 and Hy4-preview HF cards
- openPangu README

Everything else is secondary, and these notes mark it as such where it matters. The notes are in English; the final report will be in Ukrainian.

---

## KQ1. Which of these labs released notable open-weight models in the ~20B–400B range in 2026 (especially Sep–Dec 2026)? Specs

### Takeaway
Six labs released models in or near the reference size class in 2026: Tencent, Baidu, Xiaomi, StepFun, Ant/inclusionAI and RedNote. Huawei, Meituan, Shanghai AI Lab and Kuaishou add smaller or derivative models.

New in Sep–Dec 2026 and directly comparable:
- Ant's **Ling-3.2-air** (124B-A5.5B, multimodal, MIT, 23 Nov). It is a near-exact size twin of Qwen3.8-Flash-Next.
- Tencent's **Hy4 flash** (224B-A12B incl. 64B "Engram" params, 1M context, 18 Nov). Custom licence.
- Baidu's **ERNIE 5.5 Flash** (280B-A14B; Base released ~5 Nov, Apache-2.0 Preview on 23 Nov).
- Xiaomi's **MiMo-V2.6-Flash** (309B-A15B, omni-modal, MIT, 22 Sep; new MOPD checkpoint 23 Nov).

The 35B-A3B class has no native general-purpose peer among these labs. The only entries are Qwen fine-tunes or specialists: KAT-Coder-V2.5-Dev and Intern-S2-Preview.

### Cited Findings

#### Quick map, ordered by size (status: R = released open weights)

| Model (lab) | Open-weight date | Total / active | Context | Input modalities | Licence | Source |
|---|---|---|---|---|---|---|
| KAT-Coder-V2.5-Dev (Kuaishou) | 23 Jul 2026 (R) | 35B / 3B (Qwen3.6-35B-A3B base) | n/a | text only | Apache 2.0 | [HF](https://huggingface.co/Kwaipilot/KAT-Coder-V2.5-Dev), [KwaiKAT X](https://x.com/KwaiAICoder/status/2080277845700698166) |
| Intern-S2-Preview (Shanghai AI Lab) | 15 May 2026 (R) | 35B (active not stated) | n/a | science, multimodal family | n/a | [SHLab](https://www.shlab.org.cn/news/5444267) |
| LongCat-Flash-Lite (Meituan) | early 2026 (R) | 68.5B / ~2.9–4.5B (>30B in N-gram embeddings) | 256K (YaRN) | text | MIT (aggregator) | [HF GGUF card](https://huggingface.co/InquiringMinds-AI/LongCat-Flash-Lite-GGUF), [AIbase](https://news.aibase.com/news/25351), [llm-stats](https://llm-stats.com/models/longcat-flash-lite) |
| openPangu-2.0-Flash (Huawei) | ~30 Jun 2026 (R) | 92B / 6B | 512K | text | n/a | [HF README](https://huggingface.co/openpangu/openPangu-2.0-Flash/blob/main/README_EN.md), [Startup Fortune](https://startupfortune.com/huawei-open-sources-a-505-billion-parameter-ai-model-built-without-nvidia-chips/) |
| Ling-3.0-flash (Ant/inclusionAI) | 4 Aug 2026 (R) | 124B / 5.1B | 256K (YaRN) | text | MIT | [HF card](https://huggingface.co/inclusionAI/Ling-3.0-flash), [Opper dates](https://opper.ai/model-releases/inclusionai) |
| **Ling-3.2-air** (Ant/inclusionAI) | **23 Nov 2026 (R)** | **124B / 5.5B** | 262,144 | text + image + video | MIT | [AI Weekly](https://aiweekly.co/alerts/inclusionai-drops-ling-32-air-124b-moe-at-55b-active), [ai-tldr](https://ai-tldr.dev/models/ling-3-2-air/) |
| Step 3.7 Flash (StepFun) | 29 May 2026 (R) | 198B (196B LM + 1.8B vision) / ~11B | 256K | text + image + video | Apache 2.0 | [MarkTechPost](https://www.marktechpost.com/2026/05/29/stepfun-releases-step-3-7-flash-a-198b-moe-vision-language-model-for-coding-agents-and-search-workflows/), [AA on X](https://x.com/ArtificialAnlys/status/2062381047212638697), [ai-tldr](https://ai-tldr.dev/releases/stepfun-step-3-7-flash/) |
| **Hy4 flash** (Tencent) | **18 Nov 2026 (R)** | **224B (incl. 64B Engram) / 12B** | up to 1M | multimodal | Tencent Hy License | [AIbase](https://news.aibase.com/news/32380), [AI Compass](https://ashutoshai.com/ai-compass/2026/11/18/tencent-hy4-flash-open-weight-models/) |
| **ERNIE-5.5-Flash-Base / Preview** (Baidu) | Base ~5 Nov; **Preview 23 Nov 2026 (R)** | 280B / 14B (HF UI shows 286B/300B) | 1,048,576 | n/a | Base: custom ERNIE licence; Preview: Apache 2.0 | [ultrathink](https://ultrathink.ai/news/baidu-ernie-5-5-flash-preview-apache-2-0), [llms.blog](https://www.llms.blog/posts/ernie-5-5-flash-base-open-weights-license) |
| dots3-note preview (RedNote) | 14 Aug 2026 (R) | 280B / 16B | 512K | text + image + video + audio | Apache 2.0 | [AI Bacon](https://aibacon.net/posts/dots3-note-preview-xiaohongshu-280b-apache-2-imo-sibling-open-weights.html) |
| Hy3 (Tencent) | preview 23 Apr; final 6 Jul 2026 (R) | 295B / 21B | 256K | text | Apache 2.0 (final) | [NYU Shanghai RITS](https://rits.shanghai.nyu.edu/ai/tencent-releases-hy3-295b-open-moe-model-under-apache-2-0/), [Tencent Cloud](https://www.tencentcloud.com/techpedia/144775) |
| **MiMo-V2.6-Flash** (Xiaomi) | **22 Sep 2026 (R)**; MOPD ckpt 23 Nov | 309B / 15B | 1M | text + image + video + audio | MIT | [MerginIT](https://merginit.com/blog/25092026-xiaomi-mimo-v2-6-pro-flash), [OpenRouter](https://openrouter.ai/xiaomi/mimo-v2.6-flash-mopd) |
| Intern-S2 (Shanghai AI Lab) | 13 Sep 2026 (R) | "397B" (ModelScope lists 403.42B) | n/a | science, multimodal | Apache 2.0 | [ModelScope](https://modelscope.ai/models/Shanghai_AI_Laboratory/Intern-S2-397B), [Baidu Baike](https://baike.baidu.com/en/item/Intern-S2/5946499) |
| openPangu-2.0-Pro (Huawei) | ~Jul–Aug 2026 (R) | 505B / 18B | 512K | text | n/a | [OSFY](https://www.opensourceforu.com/2026/08/huawei-open-sources-505b-openpangu-ai-drops-weights-and-code/), [Sandbase](https://blog.sandbase.ai/huawei-openpangu-505b-open-source-2026/) |
| Ling-3.1-flash (Ant) | 13–14 Oct 2026 (R; Opper says 22 Oct) | 560B / 25B | 1M | text | MIT | [Superpower Daily](https://superpowerdaily.com/posts/inclusionai-publishes-ling-3-1-flash-weights-under-the-mit-license), [ai-tldr](https://ai-tldr.dev/models/ling-3-1-flash/) |
| Step 5 Preview (StepFun) | announced 20 Sep; weights 15 Oct 2026 (R) | 600B / 27B | 1M | text + vision | StepFun Model License 1.0 (disputed) | [StepFun X](https://x.com/StepFun_ai/status/2110717330657616092), [CellCog](https://cellcog.ai/blog/step-5-preview/) |
| Hy4 (Tencent) | preview 28 Aug (Apache 2.0); full weights 20 Nov 2026 | 770B / 49B | 1M | text + vision (full) | Tencent Hy License (full) | [HF Hy4-preview](https://huggingface.co/tencent/Hy4-preview), [N Globe](https://nglobenews.com/en/article/china-tencent-hy4-open-weights-2026-11-20) |
| MiMo-V2.6-Pro (Xiaomi) | 22 Sep 2026 (R) | 1.02T / 42B | 1M | omni | MIT | [MerginIT](https://merginit.com/blog/25092026-xiaomi-mimo-v2-6-pro-flash) |
| LongCat-2.0 / 2.5 (Meituan) | 2.0: Jun 30–early Jul; 2.5: ~15 Nov 2026 (R) | 1.6T / ~48B (2.5) | 1M | 2.5: text + image + video | MIT | [Meituan X](https://x.com/Meituan_LongCat/status/2073768940078317713), [af.net/The Decoder](https://af.net/realtime/meituan-releases-open-weight-1-6t-moe-model-longcat-2-5/) |

#### StepFun
- **Step 3.7 Flash** (open weights since 29 May 2026; OpenRouter listed it on 28 May):
  - Sources give 198B total (196B language backbone + 1.8B Perception Encoder vision tower) and about 11B active; [DigitalApplied](https://www.digitalapplied.com/blog/stepfun-step-3-7-flash-196b-moe-agentic-vision-release) uses 196B. Context is 256K, inputs are image and video, and it is the first multimodal model in the Flash line. Formats are BF16, FP8, NVFP4 and GGUF, under Apache 2.0 — [ai-tldr](https://ai-tldr.dev/releases/stepfun-step-3-7-flash/), [Gradually.ai](https://www.gradually.ai/en/ai-models/step-3.7-flash/), [MarkTechPost](https://www.marktechpost.com/2026/05/29/stepfun-releases-step-3-7-flash-a-198b-moe-vision-language-model-for-coding-agents-and-search-workflows/)
  - Artificial Analysis calls it "a significant upgrade on Step 3.5 Flash". It is served at over 400 output tok/s — [Artificial Analysis on X](https://x.com/ArtificialAnlys/status/2062381047212638697)
- **Step 3.5 Flash** (predecessor): official `Step-3.5-Flash-GGUF-Q4_K_S` and `Step-3.5-Flash-Int4` repos exist on HF — [HF](https://huggingface.co/stepfun-ai/Step-3.5-Flash-GGUF-Q4_K_S), [HF Int4 README](https://huggingface.co/stepfun-ai/Step-3.5-Flash-Int4/blob/main/README.md). I did not verify its specs or date (see Gaps).
- **Step 5 Preview:**
  - Announced 20 Sep 2026 as a 600B-total / 27B-active MoE with 1M context, API-only at launch — [MarkTechPost 20 Sep](https://www.marktechpost.com/2026/09/20/stepfun-launches-step-5-preview/)
  - Open weights since 15 Oct 2026. StepFun: "BF16 and FP8 weights are live on Hugging Face and ModelScope… Sparse MoE: 600B total, 27B active… 1M-token context… Native text and vision input… Built for long-horizon agentic work" — [StepFun on X](https://x.com/StepFun_ai/status/2110717330657616092), [MarkTechPost 16 Oct](https://www.marktechpost.com/2026/10/16/stepfun-releases-step-5-preview-open-weights-600b-moe-27b-active-1m-context/)
  - By 01:31 UTC on 15 Oct there were three stepfun-ai repos: FP8 (gated), BF16 and NVFP4. Most sources name the StepFun Model License 1.0 — [CellCog](https://cellcog.ai/blog/step-5-preview/). The community GGUF page instead lists a "StepFun Community License" — [SHSLab GGUF](https://huggingface.co/SHSLab/Step-5-Preview-GGUF)

#### Xiaomi (MiMo)
- **MiMo-V2.6-Flash and MiMo-V2.6-Pro**, released and open-sourced on 22 Sep 2026 under MIT — [MerginIT](https://merginit.com/blog/25092026-xiaomi-mimo-v2-6-pro-flash):
  - Flash: 309B / 15B, 256 routed experts with 8 active per token.
  - Attention is hybrid sliding-window and global. Flash has 48 layers (39 sliding-window, 9 global, about 4:1) with 128-token local windows and asymmetric K/V head dimensions (192/128).
  - Pro: 1.02T / 42B, 384 experts, 70 layers (60 sliding-window, 10 global).
  - Both have 1M context and take text, image, video and audio as input.
  - HF repos: `XiaomiMiMo/MiMo-V2.6-Flash-RL` and `XiaomiMiMo/MiMo-V2.6-Pro-RL`.
- **MiMo-V2.6-Flash-MOPD** (23 Nov 2026): an updated Flash checkpoint that adds multi-teacher on-policy distillation on top of the RL checkpoint. It reduces repeated tool calls in agentic workflows — [OpenRouter](https://openrouter.ai/xiaomi/mimo-v2.6-flash-mopd)
- **Predecessors:**
  - MiMo-V2-Flash was 309B / 15B with 256K context — [HF](https://huggingface.co/XiaomiMiMo/MiMo-V2-Flash)
  - A MiMo-V2.5 series was open-sourced at an unverified date. Per search snippets, its API models were retired on 21 Oct 2026 — [Xiaomi MiMo news](https://mimo.mi.com/docs/en-US/news/latest/v2.5-open-sourced) (I could not open the page; the news index returned 404)

#### Ant Group / inclusionAI (Ling, Ring)
- **Ling-3.0-flash** (4 Aug 2026 per [Opper](https://opper.ai/model-releases/inclusionai)) — from the [HF model card](https://huggingface.co/inclusionAI/Ling-3.0-flash):
  - 124B total / 5.1B active; safetensors metadata says 127B.
  - Hybrid-linear MoE: 35 Kimi Delta Attention (KDA) layers and 7 Gated MLA layers (5:1), 2 dense layers, 512 routed experts plus 1 shared, 8 active. Trained with MTP.
  - Context: training ran 8K → 32K → 256K, and the SGLang recipe uses 262,144 with YaRN. Opper lists 131K, which conflicts.
  - Text only, MIT licence.
  - The card says it is "~12.4% of the size" of Ring-2.6-1T and "matches or outperforms" it.
- **Ling-3.0 family** ([Opper](https://opper.ai/model-releases/inclusionai)):
  - Ling 3.0 Tiny (6 Aug)
  - Ling-3.0-flash-VL (10 Sep, 131K)
  - Ling-3.0-flash-Fin (11 Sep, finance)
- **Ling-3.1-flash:** a preview was announced on 30 Sep. MIT weights followed: the repo was created on 13 Oct and its files were finished on 14 Oct — [Superpower Daily](https://superpowerdaily.com/posts/inclusionai-publishes-ling-3-1-flash-weights-under-the-mit-license), [postcutoff](https://postcutoff.com/e/2026-10-14-ling-3-1-flash-open-weights/)
  - 560B / 25B with 1M context. The `-base` checkpoint and an upgraded `-1019` checkpoint are also out — [ai-tldr](https://ai-tldr.dev/models/ling-3-1-flash/), [AI Weekly](https://aiweekly.co/alerts/ants-inclusionai-ships-ling-31-flash-with-560b-parameters)
- **Ling-3.2-air** (23 Nov 2026, MIT, on HF and ModelScope):
  - 124B / 5.5B; the HF sidebar shows 128B — [AI Weekly](https://aiweekly.co/alerts/inclusionai-drops-ling-32-air-124b-moe-at-55b-active)
  - Same hybrid-linear design as Ling-3.0-flash: 35 KDA and 7 Gated MLA layers, 512 experts, top-8 plus a shared expert. The KV cache therefore comes from only 7 of 42 layers — [DEV](https://dev.to/ai_maya_063fc568e157562fd/ling-32-air-124b-parameters-55b-active-and-a-kv-cache-that-comes-from-only-7-of-42-layers-4bha)
  - 262,144 context; takes image and video input — [ai-tldr](https://ai-tldr.dev/models/ling-3-2-air/), [KBlip](https://kblip.com/releases/ant-group-open-sources-ling-3-2-air-a-124b-moe-model-with-DEGYjOR)
  - Hosted on OpenRouter — [OpenRouter](https://openrouter.ai/inclusionai/ling-3.2-air)
- **Earlier 2026 (1T class, out of range):**
  - Ling-2.5-1T and Ring-2.5-1T (Feb 2026) — [BusinessWire](https://www.businesswire.com/news/home/20260215551663/en/Ant-Group-Releases-Ling-2.5-1T-and-Ring-2.5-1T-Evolving-Its-Open-Source-AI-Model-Family)
  - Ling-2.6-flash (21 Apr), Ling-2.6-1T (23 Apr), Ring-2.6-1T (8 May) — [Opper](https://opper.ai/model-releases/inclusionai). Ring-2.6-1T is MIT with 128K context, extendable to 256K — [HF](https://huggingface.co/inclusionAI/Ring-2.6-1T), [Codersera](https://codersera.com/blog/ring-2-6-1t-ant-group-trillion-parameter-reasoning-model-2026/)
- Other entries on Opper with no specs: "LingSante-3.1-flash" (22 Nov; the name may be a typo) and Ming-Image-0.2-Design (25 Nov, an image model) — [Opper](https://opper.ai/model-releases/inclusionai)

#### Tencent (Hunyuan → "Hy")
- **Hy3 preview:** open-sourced on 23 Apr 2026. 295B / 21B, up to 256K context, hybrid fast/slow thinking. Released on GitHub, HF, ModelScope and GitCode — [Tencent Cloud](https://www.tencentcloud.com/techpedia/144775). One source says the preview used the Hunyuan community licence — [DigitalApplied](https://www.digitalapplied.com/blog/tencent-hunyuan-hy3-open-weight-reasoning-model-2026)
- **Hy3 final** (6 Jul 2026), from [NYU Shanghai RITS](https://rits.shanghai.nyu.edu/ai/tencent-releases-hy3-295b-open-moe-model-under-apache-2-0/):
  - 295B / 21B; 192 experts with top-8 active.
  - GQA attention: 64 heads, 8 KV heads, head dimension 128.
  - 80 layers plus 1 MTP layer; vocabulary 120,832; 256K context.
  - Apache 2.0, repo `tencent/Hy3`, in BF16 and FP8, with day-one vLLM and SGLang support.
  - API price: about $0.18 per 1M input tokens and $0.59 per 1M output tokens.
- **Hy4-preview** (28 Aug 2026): 770B / 49B, 78-layer MoE, 1M context, Apache 2.0, BF16 and FP8 repos — [HF](https://huggingface.co/tencent/Hy4-preview), [TechNode Global](https://technode.global/2026/09/04/tencent-hy4-preview-open-source-model/)
- **Hy4 flash:**
  - Hosted launch, then open weights on 18 Nov 2026 in three repos: `tencent/Hy4-flash`, `Hy4-flash-FP8` and `Hy4-flash-base` — [AI Compass](https://ashutoshai.com/ai-compass/2026/11/18/tencent-hy4-flash-open-weight-models/), [AGTP on X](https://x.com/AGTPinsights/status/2122973602576208235)
  - "224 billion total parameters (including 64 billion Engram parameters) with only 12 billion active", multimodal input, context up to 1M — [AIbase](https://news.aibase.com/news/32380)
  - Licence: Tencent Hy License (not Apache or MIT). It requires a separate written licence for model-as-a-service businesses with more than $50M revenue or products with more than 100M MAU — [AI Compass](https://ashutoshai.com/ai-compass/2026/11/18/tencent-hy4-flash-open-weight-models/), [DEV](https://dev.to/shamuddin/tencent-hy4-770b-open-weights-free-to-run-not-apache-20j2)
  - Tencent's official press page exists, but I could not retrieve its content — [Tencent](https://www.tencent.com/tencent-launches-hy4-flash-to-power-high-speed-cost-efficient-ai-deployment-for-everyday-workflows/)
- **Hy4 full:**
  - API on 4 Nov; weights (instruct, FP8 and base) on 20 Nov 2026 under the Tencent Hy License — [N Globe](https://nglobenews.com/en/article/china-tencent-hy4-open-weights-2026-11-20), [DEV](https://dev.to/paullovelace/tencent-just-open-sourced-hy4-a-770b-model-with-a-1m-context-but-the-licence-is-the-real-story-1gfl)
  - Headline: "Out of Preview, Now With Vision" — [CellCog](https://cellcog.ai/blog/what-is-tencent-hy4/)
  - Weights total about 1.55 TB — [OrcaRouter](https://www.orcarouter.ai/blog/tencent-hy4-preview-open-source)
  - One outlier source claims Apache 2.0, conflicting with the others — [CompleteAITraining](https://completeaitraining.com/news/tencent-open-sources-hy4-model-completing-full-release-of/)

#### Baidu (ERNIE)
- **ERNIE-5.5-Flash-Base:** the HF repo was created on 21 Oct 2026 and last modified on 5 Nov — [ultrathink](https://ultrathink.ai/news/baidu-ernie-5-5-flash-preview-apache-2-0)
  - 280B / 14B MoE on HF and ModelScope — [Kompozy](https://kompozy.io/news/baidu-ernie-5-5-flash-base-open-source)
  - Licence: "ERNIE 5.5 Flash Base Model License Agreement v1.0" (HF API shows "other"). One source says it excludes the EU and UK — [llms.blog](https://www.llms.blog/posts/ernie-5-5-flash-base-open-weights-license)
- **ERNIE 5.5 Flash Preview** — from [ultrathink](https://ultrathink.ai/news/baidu-ernie-5-5-flash-preview-apache-2-0):
  - Release post on 11 Nov; HF repos created on 23 Nov 2026.
  - 43 layers (1 dense + 42 MoE), hidden size 4096, 64 heads.
  - Attention: 37 "HCA" layers (head dimension 512) and 6 "MLA-DSA" layers (head dimension 256).
  - 512 routed experts with top-10 routing, plus 1 shared expert. Vocabulary 201,216.
  - Context 1,048,576 (mid-training extended it from 128K to 1M). Thinking is on by default.
  - Repos: `baidu/ERNIE-5.5-Flash-Preview` (FP8 + FP4 experts + a "DSpark" draft head), `-FP8` and `-BF16`. Apache 2.0 covers the Preview weights only.
  - The card describes it as an "intermediate checkpoint"; post-training is not finished.

#### RedNote / Xiaohongshu (dots)
- **dots3-note preview** (open-sourced 14 Aug 2026) — from [AI Bacon](https://aibacon.net/posts/dots3-note-preview-xiaohongshu-280b-apache-2-imo-sibling-open-weights.html):
  - 280B / 16B: 1 dense layer plus 45 MoE layers, 256 routed experts plus 1 shared, top-8. Hidden size 5120, vocabulary 152K.
  - 512K context.
  - Inputs: text, image, video and audio, through a MoE ViT (7B total, 1.2B active) and an 800M audio encoder.
  - Apache 2.0, repo `dots-studio/dots3-note-prev`.
  - Its closed sibling dots-note-3.0 scored 42/42 at IMO 2026.
  - Background: [MindStudio](https://www.mindstudio.ai/blog/dots3-note-preview-chinese-moe-model)
- **dots.llm1** (Jun 2025): 142B / 14B, MIT — [Rohan Paul on X](https://x.com/rohanpaul_ai/status/1931036235440759025). I found nothing named "dots.llm2".

#### Huawei (openPangu)
- **openPangu-2.0-Flash:** 92B / 6B MoE, 512K context, 34T pretraining tokens, trained on Ascend — [HF README](https://huggingface.co/openpangu/openPangu-2.0-Flash/blob/main/README_EN.md)
  - Weights, inference code and operators were released on GitCode (Ascend Tribe) around 30 Jun 2026 — [Startup Fortune](https://startupfortune.com/huawei-open-sources-a-505-billion-parameter-ai-model-built-without-nvidia-chips/)
  - A KuCoin headline saying "9.2B" is a typo — [KuCoin](https://www.kucoin.com/news/flash/huawei-open-sources-9-2b-parameter-openpangu-2-0-flash-model)
- **openPangu-2.0-Pro:** 505B / 18B, 512K context, trained on Ascend 910B without Nvidia. Weights, code and a technical report were released (report dated 4 Aug 2026) — [OSFY](https://www.opensourceforu.com/2026/08/huawei-open-sources-505b-openpangu-ai-drops-weights-and-code/), [Sandbase](https://blog.sandbase.ai/huawei-openpangu-505b-open-source-2026/)

#### Shanghai AI Lab (Intern)
- **Intern-S2-Preview** — from [SHLab](https://www.shlab.org.cn/news/5444267):
  - 35B, open-sourced on 15 May 2026.
  - Uses MTP in RL, XTuner for training, LMDeploy for serving, and is optimised for Ascend A3.
  - HF collection: `Internlm/Intern-s2`.
  - Base model not stated.
- **Intern-S2 (official):** open-sourced on 13 Sep 2026 — [Baidu Baike](https://baike.baidu.com/en/item/Intern-S2/5946499)
  - `Intern-S2-397B`: Apache 2.0, 403.42B parameters per ModelScope — [ModelScope](https://modelscope.ai/models/Shanghai_AI_Laboratory/Intern-S2-397B)
  - The lab calls it 397B, while HF lists about 404B — [AI Intel Report](https://aiintelreport.com/frontier-models/intern-s2-397b-shanghai-ai-lab-release)
  - Trained on RL tasks across more than 20 scientific domains — [AI Intel Report](https://aiintelreport.com/frontier-models/intern-s2-397b-shanghai-ai-lab-release)

#### Kuaishou (Kwaipilot / KwaiKAT)
- **KAT-Coder-V2.5-Dev:** HF release on 23 Jul 2026 — [HF](https://huggingface.co/Kwaipilot/KAT-Coder-V2.5-Dev), [KwaiKAT on X](https://x.com/KwaiAICoder/status/2080277845700698166)
  - "Built on Qwen3.6-35B-A3B… 35B total, 3B active. Apache 2.0."
  - Text-only: the vision components are not included.
  - The stronger KAT-Coder-V2.5-Pro is API-only (StreamLake) — [ai-tldr](https://ai-tldr.dev/releases/kwaipilot-kat-coder-v2-5-dev/), [MarkTechPost](https://www.marktechpost.com/2026/07/26/kwaikat-team-releases-kat-coder-v2-5-an-agentic-coding-model-trained-on-100000-verifiable-repository-environments/)

#### Meituan (LongCat)
- **LongCat-Flash-Lite** (early 2026): 68.5B total / about 3–4.5B active. Over 30B parameters sit in N-gram embedding layers — [AIbase](https://news.aibase.com/news/25351), [HF GGUF](https://huggingface.co/InquiringMinds-AI/LongCat-Flash-Lite-GGUF)
- **LongCat-Flash-Lite-Sparse** (Aug 2026): 69B / 3B, 1M context, MIT. Only one tracker lists it, so it is unverified — [ThursdAI](https://thursdai.news/companies/meituan)
- **LongCat-2.0:** 1.6T MoE announced on 30 Jun 2026. Native 1M context with "LongCat Sparse Attention"; trained and served on domestic chips — [MarkTechPost](https://www.marktechpost.com/2026/07/05/meituan-releases-longcat-2-0-a-1-6t-parameter-open-moe-model-with-native-1m-context-and-longcat-sparse-attention/)
  - Weights and inference code released under MIT — [Meituan LongCat on X](https://x.com/Meituan_LongCat/status/2073768940078317713)
- **LongCat-2.5** (reported 15 Nov 2026; weights about a week after unveiling): 1.6T / ~48B active. 1M input / 128K output; inputs are text, image and video. MIT — [af.net (The Decoder)](https://af.net/realtime/meituan-releases-open-weight-1-6t-moe-model-longcat-2-5/)

#### ByteDance Seed, Baichuan, iFlytek
- **ByteDance:**
  - Its only open-weight LLM series is still **Seed-OSS-36B**: Base, Base-woSyn and Instruct, released 20 Aug 2025 under Apache 2.0. The flagship Seed 2.x models remain closed (Volcano Engine / BytePlus) — [NHIMG guide](https://nhimg.org/bytedance-doubao-seed-llm-models-guide)
  - A tracker counts 3 open-weight releases among 17 ByteDance AI releases from Jan 2025 to Aug 2026 — [ThursdAI](https://thursdai.news/companies/bytedance)
- **Baichuan-M3** (medical): open-sourced on 13 Jan 2026. Listed as 235B under Apache 2.0 — [DataLearner](https://www.datalearner.com/en/ai-models/pretrained-models/baichuan-m3-235b), [arXiv 2602.06570](https://arxiv.org/abs/2602.06570v1)
- **iFlytek:**
  - The flagship Spark X2.5 is a 293B-A30B MoE, API-only.
  - Only the edge models Spark X2.5-4B and 1.7B (up to 1M context) were open-sourced — [AIbase](https://news.aibase.com/news/30867), [Gradually.ai](https://www.gradually.ai/en/ai-models/spark-x2.5-4b/)

### Inferences
- Size twins of the reference class:
  - Qwen3.8-Flash-Next (125B-A6B): Ling-3.0-flash and Ling-3.2-air (124B-A5.1–5.5B). Nearer the size range: openPangu-2.0-Flash (92B-A6B).
  - DeepSeek V4-Flash (284B-A13B): Hy4 flash (224B-A12B), ERNIE 5.5 Flash (280B-A14B), dots3-note preview (280B-A16B), MiMo-V2.6-Flash (309B-A15B) and, more loosely, Step 3.7 Flash (198B-A11B) and Hy3 (295B-A21B).
  - Qwen4-35B-A3B: only KAT-Coder-V2.5-Dev (itself a Qwen3.6 derivative) and Intern-S2-Preview 35B, a science specialist. In practice the 35B class is a Qwen monoculture.
- Architecture convergence: almost all are sparse MoE with 1M context and some form of cheap attention:
  - Ant: KDA linear attention plus Gated MLA, 5:1.
  - Xiaomi: 128-token sliding window plus global attention, about 4:1.
  - Baidu: HCA plus MLA-DSA.
  - Tencent: Engram memory in Hy4 flash.
  - Hy3 is a GQA exception.
- Licence trend — tightening at some labs:
  - Tencent went from Apache 2.0 (Hy3, Hy4-preview) to a custom Hy License with revenue/MAU thresholds (Hy4, Hy4 flash).
  - Baidu's Base model uses a custom licence that reportedly excludes the EU/UK. The Preview is Apache 2.0, but only for itself.
  - StepFun went from Apache 2.0 (3.7 Flash) to a custom licence (Step 5 Preview).
  - Xiaomi, Ant and Meituan stay MIT; RedNote, Kuaishou and Shanghai AI Lab use Apache 2.0.
- Several "previews" (ERNIE 5.5 Flash Preview, Step 5 Preview, dots3-note preview) are explicitly not final, so final checkpoints are likely to follow (see KQ3).

### Gaps
- I did not verify Step 3.5 Flash specs or date. HF has official GGUF and Int4 repos, but I did not open its card.
- Intern-S2 base models (35B and 397B) are not stated in the lab's post. They may be Qwen3.5/3.6-derived, but I found no source.
- Context length, licence and modalities for Intern-S2-Preview are not stated. Modalities for ERNIE 5.5 Flash Preview are not stated.
- openPangu licence terms were not found.
- Exact active-parameter count for Hy4 flash excluding Engram, and how Engram is served, are not documented in the sources I read.
- For 01.AI and JD, I found no 2026 open-weight LLM releases; absence of results is weak evidence.
- For ByteDance, I found no 2026 open-weight LLM. Only research such as the "Cortex" paper ([AI Weekly](https://aiweekly.co/alerts/bytedance-seeds-cortex-bakes-context-into-llm-weights-keeps-998-base)), with no confirmed weights.
- The size of Ling-2.6-flash (Apr 2026) is not established. Its predecessor Ling-flash-2.0 was a 100B-class model, but I have no 2026 source for this.

---

## KQ2. Vendor benchmark claims vs independent measurements: who is genuinely competitive with Qwen4-35B-A3B or Qwen3.8-Flash-Next, and in what?

### Takeaway
Independent data is thin and mostly limited to the Artificial Analysis (AA) Intelligence Index. Scores across AA index versions are not comparable: v5 replaced v4.x on 27 Oct 2026.

On v5:
- Baidu's ERNIE 5.5 Flash Preview (31) sits almost level with DeepSeek V4.1-Flash (32).
- MiMo-V2.6-Pro scores 30 and Step 5 Preview 28.5, against an open-weight median of 24.

On older v4.x snapshots:
- Step 3.7 Flash scored 43 and Hy3 42.
- Ling-3.0-flash scored 38, which put it on the Pareto frontier for intelligence vs total parameters.

Vendor coding claims are strongest for:
- dots3-note preview: SWE-bench Verified 78.4, SWE-bench Pro 61.0
- Hy3: SWE-bench Pro 57.9
- Ling-3.0-flash: SWE-bench Pro 56.6, at only 5.1B active
- MiMo-V2.6-Flash: Terminal-Bench 2.1 87.6

### Cited Findings

#### Independent (Artificial Analysis and press)
- AA moved to Intelligence Index **v5 on 27 Oct 2026**, which explains score gaps between sources — [GeoToolbox](https://geotoolbox.ai/blog/chinese-ai-models-compared)
- On v5: **DeepSeek V4.1-Flash 32, GLM-5.3 32, MiMo-V2.6-Pro 30** — [Slash Digital](https://slash-digital.io/en/insights/open-weight-models-2026/)
- **ERNIE 5.5 Flash Preview: 31** on the AA Intelligence Index, "above the open-weight median of 24" — [Artificial Analysis](https://artificialanalysis.ai/models/ernie-5-5-flash). BenchLM shows 31.3 with status pending — [BenchLM](https://benchlm.ai/benchmarks/artificialanalysis)
- **Step 5 Preview: 28.5** — [OpenRouter compare](https://openrouter.ai/compare/baidu/ernie-5.5-flash-preview/stepfun/step-5-preview). BenchLM also lists a separate closed "Step 5" entry at 40.4 — [BenchLM](https://benchlm.ai/benchmarks/artificialanalysis)
- **MiMo-V2.6-Pro: 46** at launch (pre-v5; Xiaomi reported 46.32). Some outlets called it the top open model at that time. There was no independent Flash score — [MerginIT](https://merginit.com/blog/25092026-xiaomi-mimo-v2-6-pro-flash), [CellCog](https://cellcog.ai/blog/mimo-v2-6/), [i-SCOOP](https://www.i-scoop.eu/chinese-ai-labs/)
- **Step 3.7 Flash: 43**, "on the Intelligence vs Output Speed Pareto frontier", served at over 400 tok/s (pre-v5, ~June 2026) — [Artificial Analysis on X](https://x.com/ArtificialAnlys/status/2062381047212638697)
- **Ling 3.0 Flash: 38** on AA v4.1.1 at launch, "on the Pareto frontier for Intelligence versus Total Parameters" — [Artificial Analysis on X](https://x.com/ArtificialAnlys/status/2085878147782939064)
  - It scored 27 on v4.2 (Sep 2026) — [AIWiki](https://aiwiki.ai/wiki/ling_3_0_flash)
  - The AA comparison page shows **Hy3 42 vs Ling 3.0 Flash 38** (index version unclear) — [Artificial Analysis comparison](https://artificialanalysis.ai/models/comparisons/ling-3-0-flash-vs-hy3)
  - BenchLM lists Hy3 Preview at 41.2 and Ling 3.0 Flash at 20.1 — [BenchLM](https://benchlm.ai/benchmarks/artificialanalysis)
- Context (4 Dec 2026):
  - Raschka (AA Progress Index) and Epoch AI (ECI) put Chinese open-weight models about 4–7 months behind the closed frontier in 2026.
  - The open models named are Kimi K3.1 Pro and GLM-5.3. None of the labs in this note are mentioned — [The Register](https://www.theregister.com/ai-and-ml/2026/12/04/chinese-open-weight-models-now-about-six-months-behind-the-leaders/5314471)
- In mid-October, Meta's open model ranked 7th behind six Chinese models — [Progressive Robot](https://www.progressiverobot.com/2026/10/16/meta-open-model-rival-chinese-open-weight-models/)
- No independent results existed for the full Hy4 at the time of the reports — [search summary of Hy4 coverage, e.g. DEV](https://dev.to/shamuddin/tencent-hy4-770b-open-weights-free-to-run-not-apache-20j2)
- For ERNIE 5.5, the long agent-run demos (for example an 11-hour Unreal Engine task) are Baidu's own accounts. No independent evaluations had been reported — [ultrathink](https://ultrathink.ai/news/baidu-ernie-5-5-flash-preview-apache-2-0)

#### Vendor claims (self-reported; harnesses differ, so cross-model comparison is unsafe)
- **Ling-3.0-flash** (124B-A5.1B): SWE-Bench Pro **56.6**, SWE-Bench Multilingual **72.4**, AIME 2026 93.2, HMMT Feb 2026 87, HLE 22.7 — [HF card](https://huggingface.co/inclusionAI/Ling-3.0-flash)
- **Ling-3.2-air:** a third-party data-analytics benchmark exists, but I did not read its numbers — [Plotly](https://plotly.com/blog/ling-3-2-air-plotly-data-analytics-bench/)
- **dots3-note preview** (280B-A16B):
  - SWE-bench Verified **78.4**, SWE-bench Multilingual 75.7, SWE-bench Pro **61.0**
  - MMMU-Pro 79.1, HLE 52.6, Apex Agents 30.8
  - ARC-AGI-3 about 0.35 at under $500 test cost (via 36Kr)
  - Source: [AI Bacon](https://aibacon.net/posts/dots3-note-preview-xiaohongshu-280b-apache-2-imo-sibling-open-weights.html)
- **Hy3** (295B-A21B), from [NYU Shanghai RITS](https://rits.shanghai.nyu.edu/ai/tencent-releases-hy3-295b-open-moe-model-under-apache-2-0/):
  - Preview → final: SWE-bench Pro 46.0 → **57.9**; Terminal-Bench 2.1 58.0 → 71.7; BrowseComp 67.1 → 84.2.
  - AA-LCR 73.4; MathArena Apex 38.7 (GPT-5.5: 85.4).
  - Hallucination rate 12.5% → 5.4%.
  - Expert blind evaluation 2.67/4 vs 2.51 for GLM-5.1.
  - Tencent says it trails Claude Opus 4.8 and GPT-5.5 on most reasoning and coding benchmarks.
- **MiMo-V2.6-Flash / Pro** — [MerginIT](https://merginit.com/blog/25092026-xiaomi-mimo-v2-6-pro-flash):

  | Benchmark | Flash | Pro |
  |---|---|---|
  | DeepSWE v1.1 | 67.9 | 71.9 |
  | Terminal-Bench 2.1 | 87.6 | 89.9 |
  | MiMo VisualCoding | 71.5 | 72.3 |
  | SEC Bench Pro | 47.5 | 66.3 |
  | ExploitBench | 25.3 | 47.9 |

  Aggregators also cite Flash at OSWorld-Verified 80.8, Toolathlon-Verified 73.6 and CyberGym 95.1, which I could not verify — [ai-tldr](https://ai-tldr.dev/models/mimo-v2-6-flash/)
- **ERNIE 5.5 Flash Preview** (highest reasoning setting) — [ultrathink](https://ultrathink.ai/news/baidu-ernie-5-5-flash-preview-apache-2-0):
  - Terminal-Bench 4.0: 46.5 (GPT-6.1 Sol 56.1; Claude Opus 5.5 66.4)
  - DeepSWE v1.1: **71.2**
  - AutomationBench: 61.9
  - SpreadsheetBench V2: 36.4
  - BrowseComp: 87.4
  - HLE, no tools, text-only subset: 46.4 (GPT-6.1 Sol 52.9; Opus 5.5 61.4)
- **Hy4 flash:** DeepSWE v1.1 of **64.6** at full precision, mentioned in Tencent's quantisation report — [AIbase](https://news.aibase.com/news/32527)
- **LongCat-2.5** (1.6T) — [af.net (The Decoder)](https://af.net/realtime/meituan-releases-open-weight-1-6t-moe-model-longcat-2-5/):
  - Terminal-Bench v2.1: 88.4. In Meituan's own table, DeepSeek-V4.1-Flash scores 90.6, Claude Opus 5 89.1 and GPT-5.6 Sol 88.8.
  - DeepSWE: 64.6 (LongCat-2.0: 9.7).
  - Terminal-Bench v4.0: 38.5.
  - BrowseComp: 91.9 on an internal testbed.
- **KAT-Coder-V2.5-Dev** (35B-A3B): SWE-bench Verified **69.4**, SWE-bench Multilingual 63.0, SWE-bench Pro 45.96, Terminal-Bench 2.1 41.02 — [KwaiKAT on X](https://x.com/KwaiAICoder/status/2080277845700698166), [HF](https://huggingface.co/Kwaipilot/KAT-Coder-V2.5-Dev)
- **Intern-S2-Preview** (35B):
  - MolecularIQ 57.26 vs 41.33 for Gemini-3.1-Pro.
  - Crystal-structure generation pass rate above 40% vs about 10% for closed models such as GPT-5.5.
  - Claims to surpass Claude-Haiku-4.5 and GPT-5.4-Nano on scientific-discovery tasks (no numbers).
  - Source: [SHLab](https://www.shlab.org.cn/news/5444267)
- **Baichuan-M3:** claims to beat GPT-5.2 on medical benchmarks — [ifeng](https://tech.ifeng.com/c/8pslgzsgoKx), [Neurohive](https://neurohive.io/en/state-of-the-art/baichuan-m3-an-open-medical-model-that-conducts-consultations-like-a-real-doctor-and-outperforms-gpt-5-2-on-benchmarks/)

### Inferences
- **Against Qwen3.8-Flash-Next (125B-A6B):** Ant's Ling-3.0-flash and Ling-3.2-air are the only genuine size-for-size rivals among these labs.
  - Ling-3.0-flash claims SWE-bench Pro 56.6 at 5.1B active. That is in the same range Tencent claims for the 4× larger Hy3 (57.9).
  - AA independently placed Ling-3.0-flash on the intelligence-per-parameter frontier.
  - Ling-3.2-air adds image and video input.
  - Likely strengths are coding and agentic work, plus long context, which is cheap because only 7 of 42 layers keep a KV cache. I found no independent evals of Ling-3.2-air.
- **Against Qwen4-35B-A3B:** I found no non-Qwen-lineage general model of this size from these labs in 2026.
  - KAT-Coder-V2.5-Dev is a Qwen3.6-35B-A3B coding fine-tune from July. It is useful for agentic coding (SWE-bench Verified 69.4, vendor) but is likely superseded in base capability by Qwen4.
  - Intern-S2-Preview is a narrow science specialist.
- **Against DeepSeek V4-Flash class:**
  - ERNIE 5.5 Flash Preview has the best independent evidence: AA v5 31 vs DeepSeek V4.1-Flash 32. Strengths: long agentic runs (DeepSWE 71.2, BrowseComp 87.4, vendor). It is still an intermediate checkpoint.
  - MiMo-V2.6-Flash has strong vendor agentic/coding numbers (Terminal-Bench 2.1 87.6, comparable to the 90.6 Meituan reports for V4.1-Flash, though harnesses may differ). It also has native audio, video and image input, with the most permissive licence (MIT).
  - dots3-note preview has the strongest vendor SWE-bench claims plus omni-modal input. There is no independent check.
  - Hy4 flash is the most parameter-efficient here (12B active). It has little evidence so far and a restrictive licence.
- **Vision:** natively multimodal open models in this class are MiMo-V2.6-Flash, dots3-note preview, Step 3.7 Flash, Ling-3.2-air and Hy4 flash.
  - Only dots3 reports a standard vision benchmark: MMMU-Pro 79.1, vendor.
- **Multilingual:** the "SWE-bench Multilingual" scores measure programming languages, not human languages. I found no evidence on natural-language multilingual quality, Ukrainian included.

### Gaps
- No LMArena rankings were found for any model in this note.
- No independent SWE-bench runs (for example the official SWE-bench leaderboard or SWE-rebench) were found for these models.
- No AA v5 scores were found for Hy3, Hy4, Hy4 flash, Ling-3.x, MiMo-V2.6-Flash, dots3 or openPangu.
- AA scores for Qwen4-35B-A3B and Qwen3.8-Flash-Next were not collected here (other researchers' scope). The writer should line them up against the v5 numbers above, not the v4.x ones.
- No vendor or independent benchmarks were found for openPangu-2.0-Flash/Pro, LongCat-Flash-Lite or Ling-3.1-flash.
- The index version behind AA's "Hy3 42" on the comparison page is unclear. On v5 it would make Hy3 the top open model, which conflicts with other v5 lists, so it is probably a v4.x snapshot.

---

## KQ3. What is officially announced, or reported as coming next, from these labs?

### Takeaway
I found **no officially dated upcoming open-weight release** from any of these labs for Dec 2026 or early 2027.

The clearest signals that something will follow are the "preview" labels:
- Baidu says the ERNIE 5.5 Flash Preview's post-training "is not finished".
- StepFun's Step 5 Preview implies a final Step 5, and BenchLM already lists a closed "Step 5".
- RedNote's dots3-note preview has a closed sibling.

Ant's monthly Ling cadence (3.0 in Aug, 3.1 in Oct, 3.2-air in Nov) suggests more Ling-3.2 sizes, but this is an inference. Researchers expect December and January to be busy months for Chinese open models.

### Cited Findings

#### (a) Released most recently (Nov 2026), for timeline context
- Hy4 flash weights (18 Nov) and Hy4 weights (20 Nov) — [AI Compass](https://ashutoshai.com/ai-compass/2026/11/18/tencent-hy4-flash-open-weight-models/), [N Globe](https://nglobenews.com/en/article/china-tencent-hy4-open-weights-2026-11-20)
- Official Hy4 flash GGUFs via Tencent's AngelSlim toolkit (25 Nov) — [AIbase](https://news.aibase.com/news/32527)
- ERNIE 5.5 Flash Preview (23 Nov) — [ultrathink](https://ultrathink.ai/news/baidu-ernie-5-5-flash-preview-apache-2-0)
- Ling-3.2-air (23 Nov) — [AI Weekly](https://aiweekly.co/alerts/inclusionai-drops-ling-32-air-124b-moe-at-55b-active)
- MiMo-V2.6-Flash-MOPD (23 Nov) — [OpenRouter](https://openrouter.ai/xiaomi/mimo-v2.6-flash-mopd)
- LongCat-2.5 (~15 Nov) — [af.net](https://af.net/realtime/meituan-releases-open-weight-1-6t-moe-model-longcat-2-5/)

#### (b) Officially stated or implied by vendors
- **Baidu:** the ERNIE 5.5 Flash Preview card calls it "the first post-trained model on ERNIE 5.5 Flash Base and an intermediate checkpoint", with post-training not finished. No date for the final post-trained Flash or a full ERNIE 5.5 open release — [ultrathink](https://ultrathink.ai/news/baidu-ernie-5-5-flash-preview-apache-2-0). As of early November, one source said no release date for a post-trained Flash had been announced — [llms.blog](https://www.llms.blog/posts/ernie-5-5-flash-base-open-weights-license)
- **StepFun:**
  - Step 5 Preview is explicitly a "Preview" — [StepFun on X](https://x.com/StepFun_ai/status/2110717330657616092)
  - BenchLM lists a separate closed "Step 5" entry at 40.4 vs 28.5 for the Preview — [BenchLM](https://benchlm.ai/benchmarks/artificialanalysis)
  - I found no announced open-weight date for a final Step 5.
- **Tencent:**
  - The Hy4 weights release was described as "completing full release of Hunyuan LLM series" — [CompleteAITraining](https://completeaitraining.com/news/tencent-open-sources-hy4-model-completing-full-release-of/). This source is also the one that contradicts the licence.
  - When Hy4 flash weights came out on 18 Nov, Tencent said the 770B model would follow, which it did on 20 Nov — [AIbase](https://news.aibase.com/news/32380)
  - No further Hy models have been announced.
- **RedNote:** dots3-note preview is "the first open release in the dots3 family". No further release has been announced, and dots-note-3.0 (IMO 42/42) stays closed — [AI Bacon](https://aibacon.net/posts/dots3-note-preview-xiaohongshu-280b-apache-2-imo-sibling-open-weights.html)
- **Shanghai AI Lab:** only general commitments to keep improving the Intern-S2 family, with no specific releases named — [SHLab](https://www.shlab.org.cn/news/5444267)
- **Meituan:** no upcoming releases announced in LongCat-2.5 coverage — [af.net](https://af.net/realtime/meituan-releases-open-weight-1-6t-moe-model-longcat-2-5/)
- **Xiaomi:** I found no MiMo-V3 announcement. The MOPD checkpoint shows post-release checkpoint refreshes — [OpenRouter](https://openrouter.ai/xiaomi/mimo-v2.6-flash-mopd)

#### (c) Rumoured or unverified
- A Step 5 Preview BF16 checkpoint reportedly appeared on a non-StepFun HF account about two hours after the 20 Sep announcement. This was not verified elsewhere — [ai.rs](https://ai.rs/ai-for-business/step-5-preview-weights-leak-hugging-face)
- "LongCat-Flash-Lite-Sparse" (69B-A3B, 1M context, Aug 2026) appears only on one tracker — [ThursdAI](https://thursdai.news/companies/meituan)
- One blog claims Tencent released an official 1.3-bit GGUF of the 770B Hy4. Unverified — [RunAIHome](https://runaihome.com/blog/tencent-hy4-770b-local-ai-hardware-guide-2026/)
- Seasonality: Raschka notes that December and January are busy release months for Chinese open models — [The Register](https://www.theregister.com/ai-and-ml/2026/12/04/chinese-open-weight-models-now-about-six-months-behind-the-leaders/5314471)

### Inferences
- The likely next items are:
  - a final (post-trained) ERNIE 5.5 Flash
  - a final Step 5, whose open-weight status is uncertain given the licence shift
  - more Ling-3.2 sizes (for example a 3.2-flash) and a Ring-3.x reasoning line
  - further MiMo-V2.6 checkpoint refreshes

  None of these have dated official announcements.
- Given the licence tightening at Tencent, Baidu (Base) and StepFun, future flagships from these three may come with custom licences rather than Apache or MIT.

### Gaps
- No official roadmap posts with dates were found for any of the labs.
- I did not check 36Kr, Pandaily or SCMP specifically for December 2026 reports.

---

## KQ4. Which could run on a laptop with 64 GB RAM + 12 GB VRAM?

### Takeaway
The realistic budget is about 76 GB combined, roughly 65 GB usable for weights after the OS and KV cache. The best fits:
- **Ling-3.0-flash / Ling-3.2-air** (124B-A5–5.5B) at 2–3-bit. Real GGUFs are 42–51 GB, and ~28–36 tok/s has been measured on a 16 GB GPU + 64 GB RAM box.
- **KAT-Coder-V2.5-Dev** (35B-A3B) at Q4–Q6.
- In principle, LongCat-Flash-Lite (68.5B) and openPangu-2.0-Flash (92B-A6B), but engine support for both is unconfirmed.

Everything in the DeepSeek V4-Flash class does not fit as files:
- Step 3.7 Flash: smallest official GGUF ~102 GB
- MiMo-V2.6-Flash: Q2_K ~126 GB
- Hy4 flash: smallest official GGUF ~126 GiB, despite a "64GB Mac mini" headline

### Cited Findings
- **Ling-3.0-flash GGUF sizes** — [Locally Uncensored](https://locallyuncensored.com/blog/how-to-run-ling-3-0-flash-locally.html):

  | Quant | Size |
  |---|---|
  | IQ1_S/M | 27–30 GB |
  | **IQ2_M / Q2_K_XL** | **42–43 GB** |
  | **IQ3_XXS** | **51 GB** |
  | Q4_K_M | 78 GB |
  | Q5_K_M | 92 GB |
  | Q6_K | 105 GB |
  | Q8_0 | 136 GB |

  - The HF card lists 48 quantized derivatives and names llama.cpp, Ollama and LM Studio as compatible apps — [HF](https://huggingface.co/inclusionAI/Ling-3.0-flash)
  - Community GGUFs: [bloomer010](https://huggingface.co/bloomer010/Ling-3.0-flash-GGUF), [prometheusAIR](https://huggingface.co/prometheusAIR/Ling-3.0-flash-GGUF). The latter reports 135.9 tok/s decode at Q4_K_M on unstated hardware.
- **Ling-3.0-flash measured speed:** RTX 5070 Ti (16 GB) + 64 GB RAM, IQ2_XXS with most expert layers on CPU: **36.4 tok/s** in chat (32.2 raw API) using 12.3 GB VRAM. About **28 tok/s** with all expert layers on CPU — [TurboLLM](https://turbollm.dev/models/ling-3.0-flash)
- **Ling-3.2-air:** about 74 GB for 4-bit weights (estimate). Other reports say full-precision serving needs 4× 141 GB or 8× 80 GB GPUs — [search summary incl. KBlip/llmendpoint](https://llmendpoint.com/models/ling-3-2-air)
- **Step 3.7 Flash:**
  - Official llama.cpp GGUF table, per search excerpt of the official repo: Q4_K_S about 111.5 GB, IQ4_XS 104.99 GB, Q3_K_L 102.5 GB — [GitHub stepfun-ai/Step-3.7-Flash](https://github.com/stepfun-ai/Step-3.7-Flash)
  - A guide says 64 GB laptops are not enough for Q4_K_M (~100 GB). It estimates 10–20 tok/s for Q3_K on a 128 GB Mac Studio (not measured) — [AIMadeTools](https://www.aimadetools.com/blog/how-to-run-step-3-7-flash-locally/)
- **Step 5 Preview:** community GGUFs only, for example SHSLab Q3_K_M — [SHSLab](https://huggingface.co/SHSLab/Step-5-Preview-GGUF), [smalinin](https://huggingface.co/smalinin/Step-5-Preview-GGUF)
- **MiMo-V2.6-Flash:**
  - `ggml-org/MiMo-V2.6-Flash-RL-GGUF`: MXFP4 about 167 GB, Q2_K about 126 GB.
  - The author recommends 192 GB system RAM for Flash GGUF builds.
  - Source: [MerginIT](https://merginit.com/blog/25092026-xiaomi-mimo-v2-6-pro-flash)
- **Hy4 flash official GGUF** (AngelSlim, 25 Nov 2026) — [AIbase](https://news.aibase.com/news/32527):
  - Original weights: 410.27 GiB.
  - Q3_K: 144.70 GiB; 47 tok/s generation at 32K context on M5 Max.
  - IQ2-AH: 125.73 GiB, the smallest tier.
  - 48 GB VRAM device: 89 tok/s at 10K context.
  - DGX Spark 4-bit: 717 tok/s prefill, 33 tok/s generation.
  - The 4090D setup relies on an unexplained "Strata" offload framework.
  - Q3_K is at most 0.4 points below full precision across four evals (DeepSWE v1.1: 64.6 → 64.3).
  - A separate AIbase headline claims "224B model squeezed into a 64GB Mac mini", which the article lists as tested hardware.
- **KAT-Coder-V2.5-Dev:** a local setup guide covers GGUF, vLLM and SGLang — [DEV](https://dev.to/ai_made_tools/kat-coder-v25-local-setup-guide-gguf-vllm-sglang-2fdi). The open release is text-only, and serving with vLLM requires a specific flag — [ai-tldr](https://ai-tldr.dev/releases/kwaipilot-kat-coder-v2-5-dev/)
- **LongCat-Flash-Lite:** a community GGUF exists — [InquiringMinds-AI](https://huggingface.co/InquiringMinds-AI/LongCat-Flash-Lite-GGUF). A local-runtime site lists it as "custom runtime" — [LocalClaw](https://localclaw.io/models/longcat-flash-lite)
- **dots3-note preview:** recommended deployment is one 8× H100 node with FP8 (about 280 GB of weights). No GGUF is mentioned — [AI Bacon](https://aibacon.net/posts/dots3-note-preview-xiaohongshu-280b-apache-2-imo-sibling-open-weights.html)

### Inferences

#### Weight-size estimates
Method: size ≈ total params × bits-per-weight / 8. I use effective bpw of about 2.6 for IQ2_M/Q2_K_XL, 3.9 for Q3_K_M and 4.8 for Q4_K_M. The Ling row is calibrated against its real files: IQ2_M 42–43 GB, Q4_K_M 78 GB.

| Model | ~2-bit | ~3-bit | ~4-bit | Fits 64 GB RAM + 12 GB VRAM? |
|---|---|---|---|---|
| KAT-Coder-V2.5-Dev / Intern-S2-Preview (35B) | ~11 GB | ~17 GB | ~21 GB | Yes, comfortably (Q4–Q6). MoE A3B should be fast; Intern engine support unknown |
| LongCat-Flash-Lite (68.5B) | ~22 GB | ~33 GB | ~41 GB | Yes on size; runtime support for N-gram embeddings uncertain |
| openPangu-2.0-Flash (92B-A6B) | ~30 GB | ~45 GB | ~55 GB | Yes on size, up to ~Q4; no GGUF or llama.cpp evidence found |
| Ling-3.0-flash / Ling-3.2-air (124B) | real 42–43 GB | real 51 GB (IQ3_XXS) | real 78 GB | **Yes at IQ2_M–IQ3_XXS; no at Q4_K_M** |
| Step 3.7 Flash (198B) | ~64 GB (no official file) | real 102.5 GB (Q3_K_L) | real ~111.5 GB (Q4_K_S) | Practically no. Only an aggressive community ~2-bit might squeeze in |
| Hy4 flash (224B incl. 64B Engram) | real 125.73 GiB (IQ2-AH) | real 144.7 GiB | n/a | No as a file. The "64 GB Mac mini" claim implies offload (probably Engram tables from SSD); unverified for a 12 GB-GPU laptop |
| ERNIE 5.5 Flash / dots3 (280B) | ~91 GB | ~137 GB | ~168 GB | No |
| Hy3 (295B) | ~96 GB | ~144 GB | ~177 GB | No |
| MiMo-V2.6-Flash (309B) | real ~126 GB (Q2_K) | n/a | real ~167 GB (MXFP4) | No |

#### Speed and fit notes
- **Ling on 12 GB VRAM:** the measured 28–36 tok/s was on a 16 GB card. With 12 GB VRAM and experts kept in RAM, it is plausibly in the 20–30 tok/s range, but this is not measured.
- **Ling long context:** its KDA layers keep a KV cache on only 7 of 42 layers. That makes long local context much cheaper in RAM than for full-attention models of similar size.
- **Practical recommendation for this laptop class:**
  - Ling-3.2-air at IQ2_M/IQ3_XXS for a near-Qwen3.8-Flash-Next-class generalist with vision. Llama.cpp support for its vision path is still to be verified.
  - Ling-3.0-flash for text-only use.
  - KAT-Coder-V2.5-Dev as a fast coding model.

### Gaps
- I found no measured tok/s on exactly 12 GB VRAM + 64 GB RAM for any model here.
- llama.cpp support status was not confirmed for:
  - Ling-3.2-air's vision encoder
  - openPangu-2.0-Flash, which is Ascend-oriented
  - LongCat-Flash-Lite's N-gram embeddings
  - Hy4 flash's Engram memory, which may need Tencent's own runtime or the "Strata" offload
- I did not find real GGUF file sizes for KAT-Coder-V2.5-Dev, Intern-S2-Preview, LongCat-Flash-Lite or openPangu-2.0-Flash; the figures above are estimates.
- The Step 3.5 Flash official Q4_K_S GGUF size was not checked.
