# Awesome Muse Glimmer 1.5

**English** | [简体中文](README.zh-CN.md)

A curated list of resources for Muse Glimmer 1.5, Meta Superintelligence Labs' 30-billion-parameter dense open-weight model for local coding agents and multi-step tool use: official checkpoints, local runtimes, quantized builds, deployment recipes, benchmarks, and reviews.

Muse Glimmer 1.5 was released on December 18, 2026 under the Apache 2.0 license. It keeps the 30B dense architecture of Muse Glimmer 1.0 (August 2026) and adds video input, a 1M+ token context window, and faster local inference. Meta ships two quantization-aware-distilled 4-bit schemes (INT4 and NVFP4), DFlash-2 speculative-decoding drafters, and an open-source local runtime called `muse-inference`. Meta says 32 GB of RAM holds the full 1M-token context with a 4-bit KV cache, and that a 24 GB GPU fits 512K tokens (1M with the vision encoder on the CPU).

Inclusion criteria: the link works and the resource is reproducible. Everything listed targets Muse Glimmer 1.5 natively unless it is marked as covering only Muse Glimmer 1.0. Speeds, memory figures, and benchmark scores are vendor claims or author-reported community measurements unless an independent evaluator is named. Snapshot: December 20, 2026.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](#license)

## Contents

- [Promotion](#promotion)
- [Model details](#model-details)
- [Capabilities and key facts](#capabilities-and-key-facts)
- [Official resources](#official-resources)
- [Guides and tutorials](#guides-and-tutorials)
- [Inference engines and runtimes](#inference-engines-and-runtimes)
- [Quantized checkpoints and weights](#quantized-checkpoints-and-weights)
- [Prompts and configuration](#prompts-and-configuration)
- [Community deployment recipes and tools](#community-deployment-recipes-and-tools)
- [Papers and technical background](#papers-and-technical-background)
- [Benchmarks and analysis](#benchmarks-and-analysis)
- [Articles and reviews](#articles-and-reviews)
- [Contributing](#contributing)
- [License](#license)

## Promotion

> Promotional content. It does not affect the list's inclusion criteria.

[bestapi.fugue.pro](https://bestapi.fugue.pro) is an API relay. The operator advertises it as stable, secure, and low-cost, with a unified endpoint for common models and usage-based billing.

Third-party service. Check availability, key handling, and billing terms before use.

## Model details

| Item | Muse Glimmer 1.5 |
| --- | --- |
| Developer | Meta Superintelligence Labs |
| Released | December 18, 2026 |
| Hugging Face | `meta-models/Muse-Glimmer-1.5-30B` (BF16), with GGUF, INT4, NVFP4, ExecuTorch, and `-assistant` (DFlash-2 drafter) variants |
| License | Apache 2.0, plus a separate Muse Glimmer 1.5 Usage Policy |
| Architecture | Dense causal Transformer with a dedicated perception encoder (no mixture of experts) |
| Parameters | About 29.6B total, including a ~1.8B ViT-G/14 vision encoder |
| Depth and width | 52 layers, hidden size 6,656, SwiGLU FFN width 19,968 |
| Attention | 32 query heads / 2 KV heads (GQA 16:1), head dim 128; [Local, Local, Local, Global] pattern; 2,048-token sliding window on 39 local layers, full attention on 13 global layers; gated attention; RoPE (θ = 500,000) on local layers only |
| Tokenizer | 202,048 tokens (200,000 BPE + 2,048 special) |
| Modalities | Text, image, and video input; text output (no audio) |
| Context | 1M+ tokens; up to 4,096 visual tokens per image |
| Knowledge cutoff | February 28, 2026 |
| Reasoning effort | `low`, `medium`, `high`, `xhigh` (default `xhigh`) |
| Sampling defaults | `temperature=1.0`, `top_p=0.95`, `top_k=64` |
| Quantized formats | QAD INT4 (asymmetric INT4 weights / INT8 activations, group size 256) and NVFP4 (1×16 blocks); DFlash-2 drafters (~2.8B, 5 layers) in BF16 / INT4 / NVFP4 |
| Predecessor | Muse Glimmer 30B (Muse Glimmer 1.0), August 2026: same 30B dense family, 128K+ context, text and image input |

Figures come from the official model card, the Getting Started guide, and the release announcement. They are Meta-reported numbers and have not been independently reproduced for this list.

## Capabilities and key facts

- **Same size, retrained for agents**: Muse Glimmer 1.5 keeps the 52-layer dense architecture and 30B scale of 1.0; Meta attributes the gains to training. It adds video input and extends context from 128K+ to 1M+ tokens, with shorter reasoning traces and fewer tool calls per task.
- **Local memory budget**: 4-bit weights plus a full 1M-token KV cache take about 22.1 GiB (INT4) or 21.8 GiB (NVFP4), before 2.5–3.5 GiB of runtime buffers. Meta lists 32 GB of RAM for the full context, or a 24 GiB GPU for 512K tokens (1M with the vision encoder offloaded to the CPU).
- **Two 4-bit schemes**: INT4 targets Apple M5+ Neural Accelerators, pre-Blackwell NVIDIA GPUs, AMD and Intel GPUs, and CPUs. NVFP4 targets NVIDIA Blackwell GPUs (RTX 50 series). Across 16 benchmarks, Meta measures average accuracy loss of 2.0% for INT4 and 1.3% for NVFP4 relative to BF16.
- **DFlash-2 speculative decoding**: Each 4-bit checkpoint has a matching ~2.8B drafter trained with quantization-aware distillation. DFlash-2 is block-diffusion speculative decoding from Inco AI; the same drafters are published in BF16, INT4, and NVFP4.
- **Speed (Meta, batch size 1, 128-token input, DFlash-2 enabled)**: up to 271.8 tokens/s on one RTX 5090 with INT4 weights, 258.6 tokens/s with NVFP4, 218.8 tokens/s on an A100, and 55.6 tokens/s on an Apple M5 Max. At 128K input tokens: 182.7 tokens/s (RTX 5090) and 45.8 tokens/s (M5 Max).
- **Benchmarks (Meta model card, xhigh effort)**: DeepSWE v1.1 74.1 (1.0: 4.4; Qwen4-35B-A3B: 63.0), Terminal-Bench 4.1 (AA) 34.9 (1.0: 0.5), FrontierCode-AA 2.0 26.2, AutomationBench 65.0, AA-Briefcase Elo 1,547, OSWorld v2.1 32.1, MMMU Pro 80, VideoMME v2 66.0, DeepSearchQA 90.7, HLE Diamond 24.7. Meta's card lists Artificial Analysis Intelligence Index v5.0.2 = 34 (1.0: 6); Artificial Analysis later published v5.1 = 31, which press coverage describes as the top open-weights score under 40B parameters.
- **Known weak spot — factual knowledge**: Meta's own table reports AA-Omniscience v1.1 = −5.9 (Qwen4-35B-A3B: 2.0), and independent write-ups flag low hard-knowledge accuracy and frequent abstention. Pair the model with search or retrieval for factual work; its strength is agentic coding and tool use, not recall.
- **Runtime status**: Meta's own `muse-inference` ships ready to run. Native support in llama.cpp, vLLM, SGLang, Ollama, LM Studio, and MLX appeared within 48 hours, much of it via draft pull requests and community builds; confirm the PR or build before relying on a runtime in production.
- **License**: Weights and `muse-inference` are Apache 2.0. A separate Muse Glimmer 1.5 Usage Policy applies, and Meta notes that open weights can be modified to remove safety behavior.

## Official resources

- [Muse-Glimmer-1.5-30B model card (BF16)](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B): full-precision reference weights, architecture table, benchmarks, safety evaluations, and recommended settings.
- [Muse Glimmer 1.5 collection](https://huggingface.co/collections/meta-models/muse-glimmer-15): all eight official repositories (BF16, GGUF, INT4, NVFP4, ExecuTorch, and three `-assistant` drafters) in one place.
- [Official announcement: Muse Glimmer 1.5 — Pushing the Frontier of Local Agentic Models](https://research.meta.ai/blog/muse-glimmer-1-5): Meta's release post covering positioning, hardware targets, and demo workloads.
- [Model page on dev.meta.ai](https://dev.meta.ai/models/muse-glimmer): Meta's developer landing page for the Muse Glimmer family, linked from the Hacker News launch thread.
- [Evaluation methodology report](https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology): Meta's methodology behind the numbers in the model card.
- [Usage policy](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/USAGE_POLICY.md): acceptable-use terms that accompany the Apache 2.0 license.
- [Getting Started guide](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md): which checkpoint to use where, plus llama.cpp, SGLang, vLLM, and muse-inference commands with the draft pull requests they depend on.
- [Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF): official Q4_K GGUF (17.4 GB) with the vision projector (1.9 GB) and the DFlash-2 drafter bundled; Meta's recommended path for llama.cpp and GGUF runtimes.
- [Muse-Glimmer-1.5-30B-NVFP4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4): NVIDIA ModelOpt NVFP4 checkpoint (17.4 GB), Meta's recommended format for SGLang and vLLM on Blackwell GPUs.
- [Muse-Glimmer-1.5-30B-NVFP4-assistant](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant): matching NVFP4 DFlash-2 drafter (1.9 GB) for speculative decoding.
- [Muse-Glimmer-1.5-30B-INT4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4): packed INT4 weights (16.0 GB) with `qat_quantization_spec.json`; intended for engine authors and custom converters rather than direct loading.
- [Muse-Glimmer-1.5-30B-INT4-assistant](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4-assistant): matching INT4 DFlash-2 drafter (1.8 GB).
- [Muse-Glimmer-1.5-30B-ExecuTorch](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-ExecuTorch): pre-exported ExecuTorch checkpoints that `muse-inference pull glimmer_1_5` downloads.
- [Muse-Glimmer-1.5-30B-assistant](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-assistant): BF16 DFlash-2 drafter for full-precision inference and research.
- [meta-models/meta-oss-cookbook](https://github.com/meta-models/meta-oss-cookbook): Meta's official recipes for its open-weight models, covering download, serving, agent loops, SFT, and RL.
- [Cookbook: Muse Glimmer chapter](https://github.com/meta-models/meta-oss-cookbook/tree/main/muse-glimmer): the Muse Glimmer-specific quickstart, prompting and tool-call guide, inference-server guide, hardware guides, and agent recipes (computer use, voice agent on macOS).
- [Muse-Glimmer-30B model card (Muse Glimmer 1.0, previous generation)](https://huggingface.co/meta-models/Muse-Glimmer-30B): the August 2026 baseline for architecture comparisons and 1.0-only recipes.

## Guides and tutorials

- [CosmoNet: Muse Glimmer 1.5 — Meta's open 30B model with 1M context](https://www.cosmonet.info/muse-glimmer-1-5-meta-30b-open-guida/): Italian walkthrough with specs, official commands for four runtimes, memory requirements, and an explicit separation of vendor claims from verified numbers.
- [LLMCheck: Muse Glimmer 1.5 on Mac — RAM, speed, Ollama and MLX setup](https://llmcheck.net/blog/muse-glimmer-1-5-mac/): Apple Silicon memory math (24 GB and 32 GB tiers, 3-bit builds on 16 GB), runtime versions, and the small-KV explanation (13 global layers, 39 sliding-window layers).
- [MindStudio: Meta Muse Glimmer 1.5 — run this 30B coding model on one GPU](https://www.mindstudio.ai/blog/meta-muse-glimmer-1-5-local-coding-agent): hands-on walkthrough reporting about 23 GB peak VRAM with KV cache, commercial-use notes, and caveats on the text-only CUDA path.
- [NeonRev: Muse Glimmer 1.5 — Meta's open 30B model for local coding agents](https://www.neonrev.com/news/muse-glimmer-1-5-open-local-model): practical overview of what runs today, which runtimes are still waiting on llama.cpp pull requests, and how the two 4-bit schemes differ.

## Inference engines and runtimes

- [muse-inference](https://github.com/meta-models/muse-inference) (official): `uv pip install muse-inference`, then `muse-inference pull glimmer_1_5` and `muse-inference serve`. Requires macOS 26.2+ on Apple silicon, or Linux with NVIDIA CUDA 13.2 or AMD ROCm 10.0. Apple silicon and CUDA default to a text-only checkpoint; pull `--variant metal-int4-text-vision`, `cuda-int4-text-vision`, or `cuda-nvfp4-text-vision` for images.
- [Ollama: muse-glimmer-1.5](https://ollama.com/library/muse-glimmer-1.5): official Ollama library page; default tag is 19 GB with a 1M-token context and supports vision, tools, and thinking. Run `ollama run muse-glimmer-1.5`, or launch it from Claude Code, OpenCode, Hermes Agent, and OpenClaw with `ollama launch`.
- [LM Studio: Muse Glimmer 1.5](https://lmstudio.ai/models/muse-glimmer-1.5): LM Studio model page (`meta/muse-glimmer-1.5`), GGUF at 19.2 GB, with vision input, tool use, and reasoning; LM Studio lists a 19 GB minimum system memory.
- [Transformers docs: MuseGlimmer](https://huggingface.co/docs/transformers/main/en/model_doc/muse_glimmer): Hugging Face Transformers documentation for `MuseGlimmerForConditionalGeneration` and its config. The documented default config (131,072 positions) and examples reflect the 1.0-generation architecture, so check the Getting Started guide for 1.5-specific settings.
- [llama.cpp PR #35153: support Glimmer 1.5 vision and video](https://github.com/ggml-org/llama.cpp/pull/35153): adds the `muse-glimmer-1.5` projector, image/video inputs, and converter support (draft PR by ruanslv at the time of writing).
- [llama.cpp PR #35154: hybrid SWA KV cache flags](https://github.com/ggml-org/llama.cpp/pull/35154): adds `--cache-type-k-swa` and `--cache-type-v-swa` so the 39 sliding-window layers can stay FP16 while the global layers use 4-bit KV cache.
- [vLLM PR #75696: Muse Glimmer 1.5 draft changes](https://github.com/vllm-project/vllm/pull/75696): NVFP4 ModelOpt checkpoint loading and DFlash-2 speculative decoding for Muse Glimmer 1.5 in upstream vLLM; community recipes run it on vLLM nightly builds.
- [SGLang PR #59492: Muse Glimmer 1.5 draft changes](https://github.com/sgl-project/sglang/pull/59492): image `ij` position encoding, 4-bit embeddings, NVFP4 DFlash-2 drafter, hybrid SWA NVFP4 KV cache, and video encoding for 1.5.
- [ggml-org/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/ggml-org/Muse-Glimmer-1.5-30B-GGUF): ggml-org's own GGUF conversion of the official checkpoint, tracking upstream llama.cpp support.
- [z-lab/dflash](https://github.com/z-lab/dflash): reference implementation of DFlash and DFlash-2 block-diffusion speculative decoding; lists Muse-Glimmer-30B among DFlash-2 checkpoints and ships on PyPI as `dflash` (0.1.1).
- [NVIDIA/hyperflare-inference](https://github.com/NVIDIA/hyperflare-inference): NVIDIA's research-prototype local inference server for SM103/SM120/SM121 GPUs (workstations and DGX Spark); the runtime behind several EXL3 community recipes below.
- [SGLang day-0 support blog for Muse Glimmer (August 2026)](https://www.lmsys.org/blog/2026-08-10-meta-muse-glimmer/): SGLang team's integration notes for Muse Glimmer 1.0 (DFlash, RadixAttention, SM120 and MLX backends). Applies to the previous generation only; useful as background for the 1.5 port.

## Quantized checkpoints and weights

- [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF): Unsloth Dynamic GGUF quantizations (recommended UD 4-bit for about 18 GB of RAM/VRAM, 2-bit for 12–14 GB), with RAM/VRAM guidance in the model card.
- [bartowski/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/bartowski/Muse-Glimmer-1.5-30B-GGUF): bartowski's GGUF conversions of the 1.5 checkpoint across standard quant levels.
- [lmstudio-community/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/lmstudio-community/Muse-Glimmer-1.5-30B-GGUF): the GGUF build distributed through LM Studio.
- [mlx-community/Muse-Glimmer-1.5-30B-MLX-4bit](https://huggingface.co/mlx-community/Muse-Glimmer-1.5-30B-MLX-4bit): 4-bit MLX conversion for Apple Silicon.
- [seudonym/Muse-Glimmer-1.5-30B-QAD-INT4-MLX-4bit](https://huggingface.co/seudonym/Muse-Glimmer-1.5-30B-QAD-INT4-MLX-4bit): community MLX 4-bit port built from Meta's QAD INT4 weights rather than a fresh post-training quantization.
- [kaisers/Muse-Glimmer-1.5-30B-DFlash2-MLX-4bit](https://huggingface.co/kaisers/Muse-Glimmer-1.5-30B-DFlash2-MLX-4bit): 4-bit MLX package paired with the DFlash-2 drafter for speculative decoding on Apple Silicon; an 8-bit twin also exists.
- [SharkQuant/Muse-Glimmer-1.5-30B-EXL3-5.0bpw](https://huggingface.co/SharkQuant/Muse-Glimmer-1.5-30B-EXL3-5.0bpw): 5.0-bpw EXL3 quantization for ExLlamaV3-style runtimes.
- [aktor-lab/Muse-Glimmer-1.5-30B-EXL3-4.0bpw](https://huggingface.co/aktor-lab/Muse-Glimmer-1.5-30B-EXL3-4.0bpw): 4.0-bpw EXL3 weights, from the same author as the Hyperflare recipe below; 3.0, 3.5, 5.0, and 6.0 bpw variants are also published.
- [Inco AI DFlash-2 collection](https://huggingface.co/collections/incoai/dflash-2): official DFlash-2 drafter checkpoints from Inco AI across supported model families.
- Note: many abliterated and "uncensored" fine-tunes appeared within a day of release. They are not listed here because they deliberately alter model behavior and are not reproducible reference points.

## Prompts and configuration

- **Reasoning effort**: send `reasoning_effort` as `low`, `medium`, `high`, or `xhigh` (or `chat_template_kwargs={"reasoning_effort": ...}`). Default is `xhigh`; use `high` or `xhigh` for coding and multi-step agent work.
- **Sampling**: `temperature=1.0`, `top_p=0.95`, `top_k=64` are Meta's recommended values.
- **llama.cpp server (from the Getting Started guide)**:
  `llama-server -m Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf --mmproj mmproj-Muse-Glimmer-1.5-30B-INT4.gguf --image-max-tokens 4096 --model-draft dflash-Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf --spec-type draft-dflash --spec-draft-n-max 15 -ngld 999 -ngl 999 -fa on`
- **Hybrid 4-bit KV cache in llama.cpp**: add `-ctk q4_1 -ctv q4_1 --cache-type-k-swa f16 --cache-type-v-swa f16`. For CUDA builds, include `q4_1-q4_1` in `-DGGML_CUDA_FA_QUANTS`.
- **DFlash-2 in vLLM**: add `--speculative-config '{"method": "dflash", "model": "meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant", "num_speculative_tokens": 15}'`. For very long videos, set `VLLM_MAX_MEDIA_REQUEST_DECODE_BYTES=0` if you hit the default decode-byte cap.
- **Vision in muse-inference**: pull a `*-text-vision` variant (Apple silicon `metal-int4-text-vision`, CUDA `cuda-int4-text-vision` or NVFP4 `cuda-nvfp4-text-vision`). A conversation holds one image; send the next image without the earlier `image_url` part.
- **Video in llama.cpp**: requires `ffmpeg` and `ffprobe` on your `PATH`.
- **Custom converters**: start from the packed `Muse-Glimmer-1.5-30B-INT4` weights and `qat_quantization_spec.json`. Meta warns that re-quantizing from dequantized weights at smaller group sizes degrades perplexity by about 3%.
- **Prompting**: give a clear system message with task, output format, and tool schemas; state constraints explicitly; for factual questions, route through search or a database rather than relying on model recall.

## Community deployment recipes and tools

- [tonyd2wild/Muse-Glimmer-1.5-30B-NVFP4-DGX-Spark](https://github.com/tonyd2wild/Muse-Glimmer-1.5-30B-NVFP4-DGX-Spark): vLLM recipe on one DGX Spark (GB10) with NVFP4 weights and DFlash-2, full 1M context per request, a 10.2M-token FP8 KV pool, and up to 64 concurrent requests; author reports 1,128 tokens/s total code at 32 concurrency.
- [tonyd2wild/Muse-Glimmer-1.5-30B-vLLM-2x-RTX3090](https://github.com/tonyd2wild/Muse-Glimmer-1.5-30B-vLLM-2x-RTX3090): tensor-parallel vLLM on two RTX 3090s using Meta's INT4 weights as shipped, via a small Triton quantization plugin (`glimmer_q4`) for the fractional zero points.
- [NevermindNilas/glimmer-turbo](https://github.com/NevermindNilas/glimmer-turbo): patch set for a pinned llama.cpp build that the author reports runs 1.7–2.1× faster than stock on one 24 GB NVIDIA card, with lower VRAM use and the same outputs.
- [lucataco/Muse-Glimmer-1.5-RTX-4090](https://github.com/lucataco/Muse-Glimmer-1.5-RTX-4090): llama.cpp (CUDA sm_89) recipe for one RTX 4090 with DFlash-2, a 655K-token unified KV pool, 1–4 concurrent sessions, tool calling, and optional vision.
- [VibeCodyH/glimmer15-16gb-mac](https://github.com/VibeCodyH/glimmer15-16gb-mac): MLX setup on a base 16 GB M2 Pro with a custom imatrix-weighted `oQe` quantization and a bit-exact QAD DFlash-2 drafter converter; author reports 22–34 tokens/s without raising the GPU memory limit.
- [aktor-lab/Muse-Glimmer-1.5-30B-Hyperflare](https://github.com/aktor-lab/Muse-Glimmer-1.5-30B-Hyperflare): EXL3 weights plus NVIDIA Hyperflare kernels and DFlash-2 for Blackwell GPUs (sm_120/sm_121) under WSL.
- [FeliksMaks/MuseGlimmer-AMD](https://github.com/FeliksMaks/MuseGlimmer-AMD): tuned llama.cpp Vulkan patches and ROCm/HIP recipes for Muse Glimmer 1.5 on AMD RDNA 3, with build, launch, and benchmark scripts.
- [leo-dcfa/muse-glimmer-1.5-vllm-rtx5090](https://github.com/leo-dcfa/muse-glimmer-1.5-vllm-rtx5090): single 32 GB RTX 5090 serving with upstream vLLM nightly plus the one file from Meta's vLLM PR; container, image, and checkpoint files are pinned by hash.
- [surya501/muse-glimmer-5090](https://github.com/surya501/muse-glimmer-5090): custom sm_120a CUDA kernels and DSpark speculative decoding for NVFP4 on one RTX 5090; author reports 6,377.8 tokens/s aggregate across 80 streams and 240–445 tokens/s single-stream.
- [lxe/mgx](https://github.com/lxe/mgx): zero-Python Rust + CUDA (sm_86) engine for dual RTX 3090 desktops that implements Meta's asymmetric group-256 INT4 × INT8 kernels and the 5-layer DFlash-2 drafter.
- [filliptm/muse-glimmer-cuda](https://github.com/filliptm/muse-glimmer-cuda): from-scratch C++20 / CUDA 13 / CUTLASS engine for SM120 with NVFP4 Tensor Core decode, a 50-layer ViT-G/14 vision encoder, and an OpenAI-compatible SSE server.
- [batschu/Muse-Glimmer-1.5-30B-RTX5090M-vLLM](https://github.com/batschu/Muse-Glimmer-1.5-30B-RTX5090M-vLLM): vLLM recipe on a single 24 GB RTX 5090 Laptop GPU with BF16 SWA + NVFP4 global KV, 512K verified context (1M in text-only mode), vision, and JSON-schema outputs.
- [mxfp0/Muse-Glimmer-1.5-30B-NVFP4-RTX-5090](https://github.com/mxfp0/Muse-Glimmer-1.5-30B-NVFP4-RTX-5090): NVFP4 serving on one 32 GB RTX 5090 with the full 1,048,576-token context, DFlash-2, reasoning, and tool calling.
- [Cesar7220/Muse-Glimmer-1.5-30B-RTX3090](https://github.com/Cesar7220/Muse-Glimmer-1.5-30B-RTX3090): single RTX 3090 (300 W) vLLM + DFlash-2 setup with a 128K launcher, benchmark clients, and recorded measurements.
- [danbunnell/muse-glimmer-1.5-rtx3090](https://github.com/danbunnell/muse-glimmer-1.5-rtx3090): single RTX 3090 recipe running up to 1M context inside VRAM; author reports 307 tokens/s on code and 102–126 tokens/s on prose.
- [cantkow/muse-glimmer-15-30b-exl3-m5-ultra](https://github.com/cantkow/muse-glimmer-15-30b-exl3-m5-ultra): turnkey EXL3 (2.5–4.0 bpw `mcg`) plus DFlash-2 serving recipe on an Apple M5 Ultra.
- [ushotmireal/muse-glimmer-rdna3](https://github.com/ushotmireal/muse-glimmer-rdna3): llama.cpp patches for two-way tensor parallelism and HIP peer-to-peer across two RX 7900 XTX cards, running INT4 with vision and a 256K context.
- [Yxonyx/glimmer-autotune](https://github.com/Yxonyx/glimmer-autotune): CLI that sweeps DFlash draft quant and block size for oMLX on Apple Silicon, checks greedy output agreement, and exports a settings snippet.
- [HemangKumawat/glimmer-lens](https://github.com/HemangKumawat/glimmer-lens): runs NVFP4 + DFlash-2 on a 16 GB Blackwell card (RTX 5070 Ti / 5060 Ti) and audits steering or abliteration vectors with a logit lens against Meta's official `lm_head`.
- [FarerLander/glimmer-launcher](https://github.com/FarerLander/glimmer-launcher): unofficial macOS app that loads, unloads, and configures Muse Glimmer models through `muse-inference` and exposes an OpenAI-compatible endpoint for editors and agent tools.
- [jayowen/muse-glimmer-mac](https://github.com/jayowen/muse-glimmer-mac): native SwiftUI/AppKit chat app for Muse Glimmer 1.5 that starts and stops a local `llama-server`, with photo attachment support.

## Papers and technical background

- [Perception Encoder (arXiv:2504.13181)](https://arxiv.org/abs/2504.13181): the vision encoder line behind Muse Glimmer 1.5's frozen ~1.8B ViT-G/14 perception encoder.
- [DFlash: Block Diffusion for Flash Speculative Decoding (arXiv:2602.06036)](https://arxiv.org/abs/2602.06036): the block-diffusion drafting method that DFlash-2 extends.
- [Inco AI: DFlash 2 — Keep drafting parallel](https://inco.ai/blog/dflash2/): technical blog for DFlash-2, the drafter family paired with Muse Glimmer 1.5's 4-bit checkpoints.
- [DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression (arXiv:2609.19969)](https://arxiv.org/abs/2609.19969): the KV-cache compression paper cited in the Muse Glimmer 1.5 model card for its NVFP4 global KV cache design.
- [NVIDIA: How Quantization Aware Training Enables Low-Precision Accuracy Recovery](https://developer.nvidia.com/blog/how-quantization-aware-training-enables-low-precision-accuracy-recovery/): background on QAD, the technique behind Meta's INT4 and NVFP4 checkpoints.

## Benchmarks and analysis

- [Hacker News: Muse Glimmer 1.5](https://news.ycombinator.com/item?id=50957517): launch discussion with about 700 points; commenters compare it with Mistral 5 Nano released the day before and note the 16 GB VRAM gap.
- [MLQ.ai: Meta releases Muse Glimmer 1.5, a 30B open model that runs in 32GB of RAM](https://mlq.ai/news/meta-releases-muse-glimmer-15-a-30b-open-model-that-runs-in-32gb-of-ram/): tidy summary of Meta's vendor claims (memory, quantization loss, decode speeds, and benchmark table).
- [TestingCatalog: Meta releases Muse Glimmer 1.5 for local coding and agents](https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/): lists the headline scores (DeepSWE v1.1 74.1, Terminal-Bench 4.1 34.9, AA index 31) and confirms availability on Meta APIs and Hugging Face.
- [AI Frontier Post: Meta's Muse Glimmer 1.5 is a 30B open model built to run agents on one consumer GPU](https://aifrontierpost.com/articles/meta-muse-glimmer-1-5-local-agentic-model-dec18/): independent read that highlights the knowledge weakness (21% Omniscience accuracy, 51% abstention) alongside the headline gains.
- [TSN Media: Meta releases Muse Glimmer 1.5, a 30B local model under Apache 2.0](https://tsnmedia.org/meta-muse-glimmer-local-model/): roundup covering muse-inference, supported runtimes, Ollama availability, and OpenRouter pricing reported at release.

## Articles and reviews

- [腾讯新闻：单卡就能跑！Meta 开源 30B 新模型，编程跑分追平 2.8T Kimi](https://news.qq.com/rain/a/20261219A0FQ4700): Chinese report on the launch, the DeepSWE v1.1 jump from 4.4 to 74.1, the Artificial Analysis score, and the offline MacBook demo.
- [AI Reiter: Muse Glimmer 1.5 review (Korean)](https://aireiter.com/ko/blog/muse-glimmer-1-5-review-benchmarks): long-form review with the most detailed checkpoint-size and memory table found at snapshot time.
- [DEV Community: Muse Glimmer 1.5 is live — 30B open model, 1M context, and the 22 GiB local math](https://dev.to/paullovelace/meta-muse-glimmer-15-is-live-30b-open-model-1m-context-and-the-22-gib-local-math-4cgp): explains the 22 GiB footprint, quantization loss, and the knowledge weakness; the author states the numbers were not independently run.
- [AIChatDaily: Meta releases Muse Glimmer 1.5, a 30B open model for local coding agents](https://www.aichatdaily.com/ai-models/meta-releases-muse-glimmer-1-5-30b-open): concise news write-up covering the architecture carry-over, benchmark jumps, and the Artificial Analysis v5.1 score.

## Contributing

Pull requests are welcome. Make sure the link works and state how the resource relates to Muse Glimmer 1.5, and note if it only covers Muse Glimmer 1.0. Dead links are removed periodically.

## License

This list is released under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Copyrights for quoted articles, images, and trademarks remain with their owners. "Muse", "Muse Glimmer", and related names are trademarks of Meta Platforms, Inc. This list is community-maintained and not affiliated with Meta.