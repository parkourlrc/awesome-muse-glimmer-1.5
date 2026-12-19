# Awesome Muse Glimmer 1.5

[English](README.md) | **简体中文**

Muse Glimmer 1.5 是 Meta Superintelligence Labs 面向本地编程智能体与多步工具调用发布的 30B 稠密开放权重模型。本清单收录其官方权重、本地运行时、量化版本、部署案例、基准评测与相关文章。

Muse Glimmer 1.5 于 2026 年 12 月 18 日发布，采用 Apache 2.0 许可证。它延续 Muse Glimmer 1.0（2026 年 8 月）的 30B 稠密架构，新增视频输入，把上下文扩展到 100 万 token 以上，并加快本地推理。Meta 同时提供两套经过量化感知蒸馏（QAD）的 4 比特方案（INT4 与 NVFP4）、DFlash-2 推测解码草稿模型，以及名为 `muse-inference` 的开源本地运行时。Meta 表示 32 GB 内存配合 4 比特 KV 缓存即可容纳完整的 1M token 上下文；24 GB 显存显卡可跑 512K token（如果把视觉编码器放到 CPU，则可到 1M）。

收录标准是链接可访问、内容可复现。除特别标注“仅适用于 Muse Glimmer 1.0”外，本清单所有条目都原生面向 Muse Glimmer 1.5。速度、显存和基准分数除注明为独立评测外，均为厂商自述或社区作者自报，尚未由本清单独立复现。快照时间：2026 年 12 月 20 日。

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0--1.0-lightgrey.svg)](#许可证)

## 目录

- [推广](#推广)
- [模型信息](#模型信息)
- [主要能力与关键事实](#主要能力与关键事实)
- [官方资源](#官方资源)
- [教程与指南](#教程与指南)
- [推理引擎与运行时](#推理引擎与运行时)
- [量化权重与检查点](#量化权重与检查点)
- [提示词与配置](#提示词与配置)
- [社区部署方案与工具](#社区部署方案与工具)
- [论文与技术背景](#论文与技术背景)
- [基准与分析](#基准与分析)
- [文章与评测](#文章与评测)
- [参与贡献](#参与贡献)
- [许可证](#许可证)

## 推广

> 本段为推广内容，不影响清单的收录标准。

[bestapi.fugue.pro](https://bestapi.fugue.pro) 是一个 AI API 中转站，服务方主打稳定、安全和低价，提供主流模型的统一接口，按量计费。

第三方服务，使用前请自行确认可用性、密钥处理方式和计费规则。

## 模型信息

| 项目 | Muse Glimmer 1.5 |
| --- | --- |
| 开发方 | Meta Superintelligence Labs |
| 发布时间 | 2026 年 12 月 18 日 |
| Hugging Face | `meta-models/Muse-Glimmer-1.5-30B`（BF16），另有 GGUF、INT4、NVFP4、ExecuTorch 以及 `-assistant`（DFlash-2 草稿模型）变体 |
| 许可证 | Apache 2.0，另受《Muse Glimmer 1.5 使用政策》约束 |
| 架构 | 稠密因果 Transformer + 独立感知编码器（非 MoE） |
| 参数量 | 总计约 29.6B，其中视觉编码器为约 1.8B 的 ViT-G/14 |
| 层数与宽度 | 52 层，隐藏维度 6,656，SwiGLU FFN 中间维度 19,968 |
| 注意力 | 32 个 Q 头 / 2 个 KV 头（GQA 16:1），头维度 128；[Local, Local, Local, Global] 重复模式；39 个局部层使用 2,048 token 滑动窗口，13 个全局层做全注意力；门控注意力；仅在局部层使用 RoPE（θ = 500,000） |
| 分词器 | 202,048 个 token（200,000 BPE + 2,048 特殊 token） |
| 模态 | 输入文本、图像、视频；输出文本（不支持音频） |
| 上下文 | 1M+ token；单张图像最多 4,096 个视觉 token |
| 知识截止 | 2026 年 2 月 28 日 |
| 推理强度 | `low`、`medium`、`high`、`xhigh`（默认 `xhigh`） |
| 采样默认值 | `temperature=1.0`、`top_p=0.95`、`top_k=64` |
| 量化格式 | QAD INT4（非对称 INT4 权重 / INT8 激活，分组大小 256）与 NVFP4（1×16 分块）；DFlash-2 草稿模型（约 2.8B、5 层）提供 BF16 / INT4 / NVFP4 三个版本 |
| 前代模型 | Muse Glimmer 30B（Muse Glimmer 1.0），2026 年 8 月：同为 30B 稠密家族，128K+ 上下文，文本与图像输入 |

以上数据来自官方模型卡、Getting Started 指南与发布公告，属于 Meta 自述数字，本清单未独立复现。

## 主要能力与关键事实

- **尺寸不变，面向智能体重训**：Muse Glimmer 1.5 保留 1.0 的 52 层稠密架构与 30B 规模，Meta 称提升主要来自训练。新增视频输入，上下文从 128K+ 扩展到 1M+，单任务推理链更短、工具调用次数更少。
- **本地内存预算**：4 比特权重加完整 1M token KV 缓存约占 22.1 GiB（INT4）或 21.8 GiB（NVFP4），另需 2.5–3.5 GiB 运行时缓冲。Meta 给出的配置是 32 GB 内存跑满上下文，或 24 GiB 显存显卡跑 512K token（把视觉编码器卸载到 CPU 可跑 1M）。
- **两套 4 比特方案**：INT4 面向 Apple M5+ 神经加速器、Blackwell 之前的 NVIDIA 显卡、AMD 与 Intel 显卡以及 CPU；NVFP4 面向 NVIDIA Blackwell 显卡（RTX 50 系列）。在 16 个基准上，Meta 测得相对 BF16 的平均精度损失为 INT4 2.0%、NVFP4 1.3%。
- **DFlash-2 推测解码**：每个 4 比特检查点都配有经量化感知蒸馏训练的约 2.8B 草稿模型。DFlash-2 是 Inco AI 的分块扩散推测解码方法，同一套草稿模型提供 BF16、INT4、NVFP4 版本。
- **速度（Meta 数据，batch size 1、输入 128 token、开启 DFlash-2）**：单张 RTX 5090 用 INT4 达 271.8 token/s，用 NVFP4 达 258.6 token/s；A100 为 218.8 token/s；Apple M5 Max 为 55.6 token/s。输入达到 128K token 时：RTX 5090 为 182.7 token/s，M5 Max 为 45.8 token/s。
- **基准（Meta 模型卡，xhigh 档）**：DeepSWE v1.1 74.1（1.0 为 4.4；Qwen4-35B-A3B 为 63.0）、Terminal-Bench 4.1（AA）34.9（1.0 为 0.5）、FrontierCode-AA 2.0 26.2、AutomationBench 65.0、AA-Briefcase Elo 1,547、OSWorld v2.1 32.1、MMMU Pro 80、VideoMME v2 66.0、DeepSearchQA 90.7、HLE Diamond 24.7。模型卡表格中的 Artificial Analysis 智能指数 v5.0.2 为 34（1.0 为 6）；Artificial Analysis 随后发布的 v5.1 为 31，媒体称其为 40B 以下开放权重模型中的最高分。
- **已知短板——事实知识**：Meta 自己的表格给出 AA-Omniscience v1.1 为 −5.9（Qwen4-35B-A3B 为 2.0），多家独立解读也指出硬知识准确率偏低、拒答或转而不答的比例偏高。做事实类任务时应配合搜索或检索；它的强项是智能体编程与工具调用，而不是记忆。
- **运行时状态**：Meta 自研的 `muse-inference` 开箱可用。llama.cpp、vLLM、SGLang、Ollama、LM Studio、MLX 的原生支持在 48 小时内相继出现，其中不少仍通过草稿 PR 或社区构建提供；生产使用前请确认对应 PR 或构建版本。
- **许可证**：权重与 `muse-inference` 均为 Apache 2.0，另受《Muse Glimmer 1.5 使用政策》约束；Meta 提示开放权重可能被微调削弱安全行为。

## 官方资源

- [Muse-Glimmer-1.5-30B 模型卡（BF16）](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)：全精度参考权重、架构表、基准、安全评测与推荐配置。
- [Muse Glimmer 1.5 合集](https://huggingface.co/collections/meta-models/muse-glimmer-15)：八个官方仓库（BF16、GGUF、INT4、NVFP4、ExecuTorch 与三个 `-assistant` 草稿模型）集中入口。
- [官方公告：Muse Glimmer 1.5 — Pushing the Frontier of Local Agentic Models](https://research.meta.ai/blog/muse-glimmer-1-5)：Meta 发布博文，介绍定位、目标硬件与演示场景。
- [dev.meta.ai 模型页](https://dev.meta.ai/models/muse-glimmer)：Meta 开发者门户上的 Muse Glimmer 家族页面，Hacker News 发布帖所链接的地址。
- [评测方法报告](https://research.meta.ai/static/muse-glimmer-1-5-evaluation-methodology)：模型卡各项数字背后的评测方法。
- [使用政策](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/USAGE_POLICY.md)：与 Apache 2.0 许可同时适用的使用条款。
- [Getting Started 指南](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B/blob/main/GETTING_STARTED.md)：说明哪种场景该用哪个检查点，并给出 llama.cpp、SGLang、vLLM 与 muse-inference 的命令及所依赖的草稿 PR。
- [Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF)：官方 Q4_K GGUF（17.4 GB），附带视觉投影文件（1.9 GB）与 DFlash-2 草稿模型；Meta 推荐的 llama.cpp 与 GGUF 运行时路径。
- [Muse-Glimmer-1.5-30B-NVFP4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4)：NVIDIA ModelOpt 格式的 NVFP4 检查点（17.4 GB），Meta 推荐用于 Blackwell 显卡上的 SGLang 与 vLLM。
- [Muse-Glimmer-1.5-30B-NVFP4-assistant](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant)：配套的 NVFP4 DFlash-2 草稿模型（1.9 GB），用于推测解码。
- [Muse-Glimmer-1.5-30B-INT4](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4)：打包的 INT4 权重（16.0 GB）及 `qat_quantization_spec.json`，面向引擎作者与自定义转换器，不能直接被通用引擎加载。
- [Muse-Glimmer-1.5-30B-INT4-assistant](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-INT4-assistant)：配套的 INT4 DFlash-2 草稿模型（1.8 GB）。
- [Muse-Glimmer-1.5-30B-ExecuTorch](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-ExecuTorch)：预导出的 ExecuTorch 检查点，供 `muse-inference pull glimmer_1_5` 下载。
- [Muse-Glimmer-1.5-30B-assistant](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-assistant)：BF16 DFlash-2 草稿模型，用于全精度推理与研究。
- [meta-models/meta-oss-cookbook](https://github.com/meta-models/meta-oss-cookbook)：Meta 面向开放权重模型的官方食谱，覆盖下载、部署、Agent 循环、SFT 与 RL。
- [Cookbook：Muse Glimmer 分卷](https://github.com/meta-models/meta-oss-cookbook/tree/main/muse-glimmer)：Muse Glimmer 专属的快速上手、提示与工具调用、推理服务、硬件指南及 Agent 食谱（电脑操作、macOS 语音 Agent）。
- [Muse-Glimmer-30B 模型卡（前代 Muse Glimmer 1.0）](https://huggingface.co/meta-models/Muse-Glimmer-30B)：2026 年 8 月的基线，用于架构对比与仅适用于 1.0 的方案。

## 教程与指南

- [CosmoNet：Muse Glimmer 1.5——Meta 开放 30B 模型，1M 上下文](https://www.cosmonet.info/muse-glimmer-1-5-meta-30b-open-guida/)：意大利语指南，含规格、四种运行时的官方命令、内存需求，并把厂商自述与已核实数据分开标注。
- [LLMCheck：Mac 上的 Muse Glimmer 1.5——内存、速度、Ollama 与 MLX 配置](https://llmcheck.net/blog/muse-glimmer-1-5-mac/)：Apple Silicon 内存测算（24 GB 与 32 GB 档位、16 GB 上的 3 比特版本）、运行时版本要求，以及小 KV 缓存的原理（13 个全局层 + 39 个滑动窗口层）。
- [MindStudio：Meta Muse Glimmer 1.5——在单张显卡上运行 30B 编程模型](https://www.mindstudio.ai/blog/meta-muse-glimmer-1-5-local-coding-agent)：上手实录，报告含 KV 缓存约 23 GB 峰值显存、商用许可说明，以及对当前 CUDA 路径仅文本的提醒。
- [NeonRev：Muse Glimmer 1.5——面向本地编程智能体的 30B 开放模型](https://www.neonrev.com/news/muse-glimmer-1-5-open-local-model)：梳理当前可直接使用的路径、仍在等待 llama.cpp PR 的运行时，以及两套 4 比特方案的区别。

## 推理引擎与运行时

- [muse-inference](https://github.com/meta-models/muse-inference)（官方）：执行 `uv pip install muse-inference`，再运行 `muse-inference pull glimmer_1_5` 与 `muse-inference serve`。要求 Apple Silicon 上的 macOS 26.2+，或带 NVIDIA CUDA 13.2 / AMD ROCm 10.0 的 Linux。Apple Silicon 与 CUDA 默认拉取纯文本检查点；需要图像时改用 `--variant metal-int4-text-vision`、`cuda-int4-text-vision` 或 `cuda-nvfp4-text-vision`。
- [Ollama：muse-glimmer-1.5](https://ollama.com/library/muse-glimmer-1.5)：Ollama 官方库页面，默认标签 19 GB、1M 上下文，支持视觉、工具调用与思考模式。可直接 `ollama run muse-glimmer-1.5`，也可用 `ollama launch` 接入 Claude Code、OpenCode、Hermes Agent 与 OpenClaw。
- [LM Studio：Muse Glimmer 1.5](https://lmstudio.ai/models/muse-glimmer-1.5)：LM Studio 模型页（`meta/muse-glimmer-1.5`），GGUF 体积 19.2 GB，支持视觉输入、工具调用与推理；LM Studio 标注最低系统内存 19 GB。
- [Transformers 文档：MuseGlimmer](https://huggingface.co/docs/transformers/main/en/model_doc/muse_glimmer)：Hugging Face Transformers 中 `MuseGlimmerForConditionalGeneration` 及其配置的文档。文档默认配置（131,072 位置）与示例对应 1.0 代架构，1.5 的专属设置请以 Getting Started 指南为准。
- [llama.cpp PR #35153：支持 Glimmer 1.5 视觉与视频](https://github.com/ggml-org/llama.cpp/pull/35153)：新增 `muse-glimmer-1.5` 投影器、图像/视频输入与转换器支持（快照时仍为 ruanslv 的草稿 PR）。
- [llama.cpp PR #35154：混合 SWA KV 缓存参数](https://github.com/ggml-org/llama.cpp/pull/35154)：新增 `--cache-type-k-swa` 与 `--cache-type-v-swa`，让 39 个滑动窗口层保持 FP16，而全局层使用 4 比特 KV 缓存。
- [vLLM PR #75696：Muse Glimmer 1.5 草稿改动](https://github.com/vllm-project/vllm/pull/75696)：为上游 vLLM 增加 NVFP4 ModelOpt 检查点加载与 DFlash-2 推测解码；社区方案基于 vLLM nightly 构建运行。
- [SGLang PR #59492：Muse Glimmer 1.5 草稿改动](https://github.com/sgl-project/sglang/pull/59492)：新增图像 `ij` 位置编码、4 比特嵌入、NVFP4 DFlash-2 草稿模型、混合 SWA NVFP4 KV 缓存与视频编码。
- [ggml-org/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/ggml-org/Muse-Glimmer-1.5-30B-GGUF)：ggml-org 基于官方检查点的 GGUF 转换，跟随上游 llama.cpp 支持进度。
- [z-lab/dflash](https://github.com/z-lab/dflash)：DFlash 与 DFlash-2 分块扩散推测解码参考实现；DFlash-2 检查点列表中包含 Muse-Glimmer-30B，PyPI 包名为 `dflash`（0.1.1）。
- [NVIDIA/hyperflare-inference](https://github.com/NVIDIA/hyperflare-inference)：NVIDIA 面向 SM103/SM120/SM121 显卡（工作站与 DGX Spark）的研究原型本地推理服务，是下文多个 EXL3 社区方案的底层运行时。
- [SGLang 对 Muse Glimmer 的首发支持博客（2026 年 8 月）](https://www.lmsys.org/blog/2026-08-10-meta-muse-glimmer/)：SGLang 团队针对 Muse Glimmer 1.0 的集成说明（DFlash、RadixAttention、SM120 与 MLX 后端）。仅适用于前代，可作为 1.5 移植的背景资料。

## 量化权重与检查点

- [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF)：Unsloth Dynamic GGUF 量化（推荐 4 比特 UD 版，约需 18 GB 内存/显存；2 比特版约 12–14 GB），模型卡附内存/显存说明。
- [bartowski/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/bartowski/Muse-Glimmer-1.5-30B-GGUF)：bartowski 基于 1.5 检查点的多档位 GGUF 转换。
- [lmstudio-community/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/lmstudio-community/Muse-Glimmer-1.5-30B-GGUF)：通过 LM Studio 分发的 GGUF 版本。
- [mlx-community/Muse-Glimmer-1.5-30B-MLX-4bit](https://huggingface.co/mlx-community/Muse-Glimmer-1.5-30B-MLX-4bit)：面向 Apple Silicon 的 4 比特 MLX 转换。
- [seudonym/Muse-Glimmer-1.5-30B-QAD-INT4-MLX-4bit](https://huggingface.co/seudonym/Muse-Glimmer-1.5-30B-QAD-INT4-MLX-4bit)：基于 Meta 官方 QAD INT4 权重转换的社区 MLX 4 比特版本，而非重新做训练后量化。
- [kaisers/Muse-Glimmer-1.5-30B-DFlash2-MLX-4bit](https://huggingface.co/kaisers/Muse-Glimmer-1.5-30B-DFlash2-MLX-4bit)：搭配 DFlash-2 草稿模型的 Apple Silicon 4 比特 MLX 包，另有 8 比特版本。
- [SharkQuant/Muse-Glimmer-1.5-30B-EXL3-5.0bpw](https://huggingface.co/SharkQuant/Muse-Glimmer-1.5-30B-EXL3-5.0bpw)：适用于 ExLlamaV3 类运行时的 5.0 bpw EXL3 量化。
- [aktor-lab/Muse-Glimmer-1.5-30B-EXL3-4.0bpw](https://huggingface.co/aktor-lab/Muse-Glimmer-1.5-30B-EXL3-4.0bpw)：4.0 bpw EXL3 权重，作者同时发布了下文 Hyperflare 方案；另有 3.0、3.5、5.0、6.0 bpw 版本。
- [Inco AI DFlash-2 合集](https://huggingface.co/collections/incoai/dflash-2)：Inco AI 发布的 DFlash-2 草稿模型检查点，覆盖其支持的模型家族。
- 说明：发布一天内出现了大量去审查/“uncensored”微调版本。它们刻意改变模型行为、无法作为可复现的参照，本清单不收录。

## 提示词与配置

- **推理强度**：请求中传 `reasoning_effort` 为 `low`、`medium`、`high` 或 `xhigh`（或 `chat_template_kwargs={"reasoning_effort": ...}`）。默认 `xhigh`；编程与多步 Agent 任务建议 `high` 或 `xhigh`。
- **采样**：Meta 推荐 `temperature=1.0`、`top_p=0.95`、`top_k=64`。
- **llama.cpp 服务命令（摘自 Getting Started 指南）**：
  `llama-server -m Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf --mmproj mmproj-Muse-Glimmer-1.5-30B-INT4.gguf --image-max-tokens 4096 --model-draft dflash-Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf --spec-type draft-dflash --spec-draft-n-max 15 -ngld 999 -ngl 999 -fa on`
- **llama.cpp 混合 4 比特 KV 缓存**：追加 `-ctk q4_1 -ctv q4_1 --cache-type-k-swa f16 --cache-type-v-swa f16`。CUDA 构建需在 `-DGGML_CUDA_FA_QUANTS` 中包含 `q4_1-q4_1`。
- **vLLM 启用 DFlash-2**：追加 `--speculative-config '{"method": "dflash", "model": "meta-models/Muse-Glimmer-1.5-30B-NVFP4-assistant", "num_speculative_tokens": 15}'`。处理超长视频若触发默认解码字节上限，可设置 `VLLM_MAX_MEDIA_REQUEST_DECODE_BYTES=0`。
- **muse-inference 图像输入**：拉取 `*-text-vision` 变体（Apple Silicon 为 `metal-int4-text-vision`，CUDA 为 `cuda-int4-text-vision` 或 `cuda-nvfp4-text-vision`）。一个会话只保留一张图像；换图时不要带上一轮的 `image_url`。
- **llama.cpp 视频输入**：需要 `PATH` 中有 `ffmpeg` 与 `ffprobe`。
- **自定义转换器**：从打包的 `Muse-Glimmer-1.5-30B-INT4` 权重与 `qat_quantization_spec.json` 出发。Meta 提醒，从反量化权重按更小分组重新量化会让困惑度劣化约 3%。
- **提示技巧**：用清晰的系统消息写明任务、输出格式与工具 schema；明确列出约束；事实类问题交给搜索或数据库，不要依赖模型记忆。

## 社区部署方案与工具

- [tonyd2wild/Muse-Glimmer-1.5-30B-NVFP4-DGX-Spark](https://github.com/tonyd2wild/Muse-Glimmer-1.5-30B-NVFP4-DGX-Spark)：单台 DGX Spark（GB10）上的 vLLM 方案，NVFP4 权重 + DFlash-2，单请求满 1M 上下文，10.2M token FP8 KV 池，最多 64 并发；作者报告 32 并发代码场景总吞吐 1,128 token/s。
- [tonyd2wild/Muse-Glimmer-1.5-30B-vLLM-2x-RTX3090](https://github.com/tonyd2wild/Muse-Glimmer-1.5-30B-vLLM-2x-RTX3090)：两张 RTX 3090 上张量并行的 vLLM 方案，原样加载 Meta 的 INT4 权重，并提供小型 Triton 量化插件 `glimmer_q4` 处理小数零点。
- [NevermindNilas/glimmer-turbo](https://github.com/NevermindNilas/glimmer-turbo)：针对固定版本 llama.cpp 的补丁集，作者报告在单张 24 GB NVIDIA 显卡上比原版快 1.7–2.1 倍、显存更低且输出一致。
- [lucataco/Muse-Glimmer-1.5-RTX-4090](https://github.com/lucataco/Muse-Glimmer-1.5-RTX-4090)：单张 RTX 4090 的 llama.cpp（CUDA sm_89）方案，含 DFlash-2、655K token 统一 KV 池、1–4 并发会话、工具调用与可选视觉输入。
- [VibeCodyH/glimmer15-16gb-mac](https://github.com/VibeCodyH/glimmer15-16gb-mac)：16 GB M2 Pro 上的 MLX 方案，含自研 imatrix 加权 `oQe` 量化与逐比特一致的 QAD DFlash-2 草稿模型转换器；作者报告无需调高显存上限即可达 22–34 token/s。
- [aktor-lab/Muse-Glimmer-1.5-30B-Hyperflare](https://github.com/aktor-lab/Muse-Glimmer-1.5-30B-Hyperflare)：EXL3 权重 + NVIDIA Hyperflare 内核 + DFlash-2，面向 Blackwell 显卡（sm_120/sm_121，WSL 环境）。
- [FeliksMaks/MuseGlimmer-AMD](https://github.com/FeliksMaks/MuseGlimmer-AMD)：面向 AMD RDNA 3 的 llama.cpp Vulkan 调优补丁与 ROCm/HIP 方案，附构建、启动与基准脚本。
- [leo-dcfa/muse-glimmer-1.5-vllm-rtx5090](https://github.com/leo-dcfa/muse-glimmer-1.5-vllm-rtx5090)：单张 32 GB RTX 5090 的 vLLM nightly 方案，只打入 Meta 的 vLLM PR 中的那一个文件；容器镜像与检查点文件均按哈希锁定。
- [surya501/muse-glimmer-5090](https://github.com/surya501/muse-glimmer-5090)：面向 NVFP4 的自定义 sm_120a CUDA 内核与 DSpark 推测解码；作者报告单卡 RTX 5090 上 80 路并发总计 6,377.8 token/s，单路 240–445 token/s。
- [lxe/mgx](https://github.com/lxe/mgx)：面向双 RTX 3090 桌面的零 Python Rust + CUDA（sm_86）引擎，原生实现 Meta 的非对称 256 分组 INT4 × INT8 内核与 5 层 DFlash-2 草稿模型。
- [filliptm/muse-glimmer-cuda](https://github.com/filliptm/muse-glimmer-cuda)：从零编写的 C++20 / CUDA 13 / CUTLASS SM120 引擎，含 NVFP4 Tensor Core 解码、50 层 ViT-G/14 视觉编码器与 OpenAI 兼容 SSE 服务。
- [batschu/Muse-Glimmer-1.5-30B-RTX5090M-vLLM](https://github.com/batschu/Muse-Glimmer-1.5-30B-RTX5090M-vLLM)：单张 24 GB RTX 5090 Laptop GPU 上的 vLLM 方案，BF16 SWA + NVFP4 全局 KV，经实测 512K 上下文（纯文本模式 1M），支持视觉与 JSON Schema 输出。
- [mxfp0/Muse-Glimmer-1.5-30B-NVFP4-RTX-5090](https://github.com/mxfp0/Muse-Glimmer-1.5-30B-NVFP4-RTX-5090)：单张 32 GB RTX 5090 跑满 1,048,576 token 上下文的 NVFP4 方案，含 DFlash-2、推理强度与工具调用。
- [Cesar7220/Muse-Glimmer-1.5-30B-RTX3090](https://github.com/Cesar7220/Muse-Glimmer-1.5-30B-RTX3090)：单张 RTX 3090（300 W）的 vLLM + DFlash-2 方案，附 128K 启动器、基准客户端与实测记录。
- [danbunnell/muse-glimmer-1.5-rtx3090](https://github.com/danbunnell/muse-glimmer-1.5-rtx3090)：单张 RTX 3090 在显存内跑到 1M 上下文的方案；作者报告代码场景 307 token/s、散文 102–126 token/s。
- [cantkow/muse-glimmer-15-30b-exl3-m5-ultra](https://github.com/cantkow/muse-glimmer-15-30b-exl3-m5-ultra)：Apple M5 Ultra 上的开箱即用 EXL3（2.5–4.0 bpw `mcg`）+ DFlash-2 服务方案。
- [ushotmireal/muse-glimmer-rdna3](https://github.com/ushotmireal/muse-glimmer-rdna3)：针对两张 RX 7900 XTX 的 llama.cpp 双向张量并行与 HIP P2P 补丁，以 INT4 运行，支持视觉与 256K 上下文。
- [Yxonyx/glimmer-autotune](https://github.com/Yxonyx/glimmer-autotune)：Apple Silicon 命令行工具，自动扫描 oMLX 下 DFlash 草稿量化与块大小组合，校验贪心输出一致性并导出配置片段。
- [HemangKumawat/glimmer-lens](https://github.com/HemangKumawat/glimmer-lens)：在 16 GB Blackwell 显卡（RTX 5070 Ti / 5060 Ti）上运行 NVFP4 + DFlash-2，并用 logit lens 对照 Meta 官方 `lm_head` 审计引导向量或去审查向量。
- [FarerLander/glimmer-launcher](https://github.com/FarerLander/glimmer-launcher)：非官方 macOS 应用，通过 `muse-inference` 加载、卸载与配置 Muse Glimmer 模型，并为编辑器与 Agent 工具暴露 OpenAI 兼容接口。
- [jayowen/muse-glimmer-mac](https://github.com/jayowen/muse-glimmer-mac)：原生 SwiftUI/AppKit 聊天应用，自动启停本地 `llama-server`，支持附加图片。

## 论文与技术背景

- [Perception Encoder（arXiv:2504.13181）](https://arxiv.org/abs/2504.13181)：Muse Glimmer 1.5 冻结的约 1.8B ViT-G/14 感知编码器所属的视觉编码器研究线。
- [DFlash: Block Diffusion for Flash Speculative Decoding（arXiv:2602.06036）](https://arxiv.org/abs/2602.06036)：DFlash-2 所扩展的分块扩散草稿解码方法。
- [Inco AI：DFlash 2 — Keep drafting parallel](https://inco.ai/blog/dflash2/)：DFlash-2 技术博客，即 Muse Glimmer 1.5 的 4 比特检查点所搭配的草稿模型家族。
- [DeepSeek-V4.1-Flash: Pushing the Limits of KV Cache Compression（arXiv:2609.19969）](https://arxiv.org/abs/2609.19969)：Muse Glimmer 1.5 模型卡在 NVFP4 全局 KV 缓存设计中引用的 KV 缓存压缩论文。
- [NVIDIA：量化感知训练如何实现低精度精度恢复](https://developer.nvidia.com/blog/how-quantization-aware-training-enables-low-precision-accuracy-recovery/)：QAD 技术背景，Meta 的 INT4 与 NVFP4 检查点即由此训练。

## 基准与分析

- [Hacker News：Muse Glimmer 1.5](https://news.ycombinator.com/item?id=50957517)：发布讨论帖，约 700 分；评论把它与前一日发布的 Mistral 5 Nano 对比，并指出 16 GB 显存差一口气的遗憾。
- [MLQ.ai：Meta 发布 Muse Glimmer 1.5，32GB 内存可跑的 30B 开放模型](https://mlq.ai/news/meta-releases-muse-glimmer-15-a-30b-open-model-that-runs-in-32gb-of-ram/)：清晰汇总 Meta 自述数据（内存、量化损失、解码速度与基准表）。
- [TestingCatalog：Meta 为本地编程与 Agent 发布 Muse Glimmer 1.5](https://www.testingcatalog.com/meta-releases-muse-glimmer-1-5-for-local-coding-and-ai-agents/)：列出核心分数（DeepSWE v1.1 74.1、Terminal-Bench 4.1 34.9、AA 指数 31），并确认同步上线 Meta API 与 Hugging Face。
- [AI Frontier Post：Meta 的 Muse Glimmer 1.5 是面向单张消费级显卡的 30B 开放 Agent 模型](https://aifrontierpost.com/articles/meta-muse-glimmer-1-5-local-agentic-model-dec18/)：独立解读，在亮眼成绩之外重点提示知识短板（Omniscience 准确率 21%、51% 拒答）。
- [TSN Media：Meta 以 Apache 2.0 发布 30B 本地模型 Muse Glimmer 1.5](https://tsnmedia.org/meta-muse-glimmer-local-model/)：综述 muse-inference、支持的运行时、Ollama 上架情况，以及发布时报道的 OpenRouter 定价。

## 文章与评测

- [腾讯新闻：单卡就能跑！Meta 开源 30B 新模型，编程跑分追平 2.8T Kimi](https://news.qq.com/rain/a/20261219A0FQ4700)：中文报道，介绍发布、DeepSWE v1.1 从 4.4 跃升至 74.1、Artificial Analysis 得分，以及断网 MacBook 演示。
- [AI Reiter：Muse Glimmer 1.5 评测（韩语）](https://aireiter.com/ko/blog/muse-glimmer-1-5-review-benchmarks)：长篇评测，附快照时最详细的各检查点下载体积与 BF16/NVFP4/INT4 内存测算表。
- [DEV Community：Muse Glimmer 1.5 上线——30B 开放模型、1M 上下文与 22 GiB 本地账](https://dev.to/paullovelace/meta-muse-glimmer-15-is-live-30b-open-model-1m-context-and-the-22-gib-local-math-4cgp)：剖析 22 GiB 占用、量化损失与知识短板；作者声明未亲自运行，数字来自公开资料。
- [AIChatDaily：Meta 发布面向本地编程 Agent 的 30B 开放模型 Muse Glimmer 1.5](https://www.aichatdaily.com/ai-models/meta-releases-muse-glimmer-1-5-30b-open)：简讯，覆盖架构沿用、基准跃升与 Artificial Analysis v5.1 得分。

## 参与贡献

欢迎提交 PR。请确认链接可访问，并在说明中写清资源与 Muse Glimmer 1.5 的关系；若仅适用于 Muse Glimmer 1.0 请注明。失效链接会定期清理。

## 许可证

本清单采用 [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/)。引用文章、图片和商标的版权归原作者所有。“Muse”“Muse Glimmer”及相关名称是 Meta Platforms, Inc. 的商标，本项目为社区维护，与 Meta 无隶属关系。