# Awesome MAGI-2

Sand AI 音视频生成模型资源索引，收录底模、量化权重、LoRA、提示词写法与可导入的工作流。

<div align="center">

[![Sand AI](https://img.shields.io/badge/Sand_AI-MAGI--2-151827?style=for-the-badge)](https://github.com/SandAI-org/MAGI-2) [![Weights](https://img.shields.io/badge/Hugging_Face-Weights-FFD21E?style=for-the-badge)](https://huggingface.co/collections/sand-ai/magi-2) [![Workflows](https://img.shields.io/badge/ComfyUI-Workflows-4169E1?style=for-the-badge)](#workflows)

[English](README.md) · **简体中文** · 2026-12-31 复核

</div>

<details open>
<summary><b>目录</b></summary>

- [从这里开始](#intro) · [近期收录](#recent)
- [模型](#models) · [底模](#checkpoints) · [社区衍生版本](#variants) · [量化模型](#quants)
- [文本编码器与音视频组件](#components)
- [LoRA](#lora) · [加速蒸馏](#turbo) · [Preview 适配器](#preview) · [RefMods](#refmods)
- [ComfyUI 节点](#nodes) · [工作流文件](#workflows)
- [提示词写法与示例](#prompts) · [推理加速与基准测试](#inference) · [参与维护](#contributing)

</details>

<a id="intro"></a>

## 从这里开始

| 需求 | 从这里开始 |
|---|---|
| 运行官方实现 | [推理代码](https://github.com/SandAI-org/MAGI-2) · [权重目录结构](https://huggingface.co/sand-ai/MAGI-2) · [批量示例](https://github.com/SandAI-org/MAGI-2/blob/main/assets/demo_samples.json) |
| 单卡生成 | [根据内存和显存选择版本](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/docs/YOUR_PC.md)，再导入[对应工作流](#workflows)。 |
| 用图片、视频和对白控制一场戏 | [参考素材编号](#prompts) · [三个原创提示词示例](examples/README.zh-CN.md) |
| 多卡部署 | [SGLang 部署指南](https://docs.sglang.io/cookbook/diffusion/SandAI/MAGI-2) · [vLLM-Omni 实测](https://vllm.ai/blog/2026-12-29-magi2-day0) |

> **许可提示**　使用权重、衍生模型或生成结果前，请阅读 [MAGI 模型社区许可](https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE)。Sand AI 要求商业使用另行授权，范围包括营利组织的内部评估。第三方组件需分别核对许可。

<a id="recent"></a>

## ◆ 近期收录

- **少步蒸馏**　[DMD2 v3 和 v4](#turbo) 面向 482B 正式版。测试 720p 前先检查跳层设置。
- **角色复用**　[RefMods](#refmods) 保存编码后的角色参考，可跨镜头调用。
- **单卡实验**　[SwiGLU-535](https://huggingface.co/mesmertech/MAGI-2-SwiGLU-535) 为专家网络的不同投影分配不同位宽。[Atomic](https://github.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic) 将多条视频的专家计算合批。
- **更小的单卡版本**　[SN-QTIP-LDLQ-258](https://huggingface.co/mesmertech/MAGI-2-SN-QTIP-LDLQ-258) 体积为 144.8 GiB；Wrapper 报告单张 RTX 5090 生成 5 秒 480p/25 fps 视频耗时 19 分 30 秒。这是上游基准，不代表独立复测。
- **硬件覆盖**　[MAGI-2-ComfyUI](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/docs/YOUR_PC.md#amd-cards-experimental) 新增基础 AMD/ROCm 实验性支持，已在 RX 6800（16 GB）上测试 QTIP-1.5-Mix。
- **服务端推理**　[Cache-DiT 与 Sol-Attention](#inference) 分别减少视频计算步数和长序列注意力开销。

<a id="models"></a>

## ◆ 模型

<a id="checkpoints"></a>

### ◇ 底模

| 版本 | 总参数 / 每个 token 激活参数 | 加载说明 |
|---|---|---|
| [MAGI-2 正式版](https://huggingface.co/sand-ai/MAGI-2) | 482B / 约 27B | BF16 主模型与音频统计量，还需[独立组件](#components)。[官方代码](https://github.com/SandAI-org/MAGI-2) |
| [MAGI-2 Preview](https://huggingface.co/sand-ai/MAGI-2-preview) | 114B / 6B | 早期架构。按其模型卡的目录加载，使用 [Preview 专用适配器](#preview)。 |

**482B 默认设置**　官方管线用 16 步 Euler 同步生成视频与立体声音频。分辨率可选 540p 或 720p，帧率可选 12.5 或 25 fps。16:9 下两个档位分别输出 896×512 和 1280×720。参见[默认配置](https://github.com/SandAI-org/MAGI-2/blob/main/configs/magi2.json)和[分辨率表](https://github.com/SandAI-org/MAGI-2#resolution-and-frame-rate)。

<a id="variants"></a>

### ◇ 社区衍生版本

下面的项目沿用 MAGI-2 权重。选 LoRA 或比较步数时，要分清底模、精度和采样流程。

| 项目 | 主要变化 |
|---|---|
| [Omega V1 INT8](https://huggingface.co/ELEZIOR/MAGI-2-Omega-V1-INT8) | 面向 DGX Spark 的推理管线，首尾各两层保留 BF16，中间层使用 INT8。 |
| [Omega Super Fast](https://huggingface.co/ELEZIOR/MAGI-2-Omega-Super-Fast-INT8) | 沿用 Omega V1。先低分辨率 8 步，再全分辨率 4 步，测速要计入两阶段。 |
| [RBA-MAGI-2](https://github.com/DAGroup-PKU/RBA-MAGI-2) | 针对不同硬件优化推理，包含面向 RTX PRO 6000 的实现与 [NVFP4 权重](https://huggingface.co/DAGroup-PKU/RBA-MAGI-2-NVFP4)。 |

<a id="quants"></a>

### ◇ 量化模型

下表标注的是磁盘文件大小。运行时还需要给计算缓冲区、编码器、编解码器和主机内存留出空间。优先选用同一行的加载器。[Hugging Face 量化列表](https://huggingface.co/models?other=base_model%3Aquantized%3Asand-ai%2FMAGI-2)。

| 权重 | 格式 / 大小 | 加载器与说明 |
|---|---|---|
| [mesmertech INT8](https://huggingface.co/mesmertech/MAGI-2-INT8-ConvRot) | INT8 ConvRot · 485.84 GB | [Wrapper](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper) · 所列 Mesmer 版本中体积最大。 |
| [mesmertech INT4](https://huggingface.co/mesmertech/MAGI-2-INT4-ConvRot) | INT4 ConvRot · 244.85 GB | [Wrapper](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper) · 选择 INT4 工作流。 |
| [mesmertech W4A8](https://huggingface.co/mesmertech/MAGI-2-W4A8-ConvRot) | W4A8 ConvRot · 274.98 GB | [Wrapper](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper) · 4 位权重与 8 位激活。 |
| [mesmertech NVFP4](https://huggingface.co/mesmertech/MAGI-2-NVFP4) | NVFP4 · 272.25 GB | [Wrapper](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper) · [SGLang 配置](https://docs.sglang.io/cookbook/diffusion/SandAI/MAGI-2) |
| [SwiGLU-535](https://huggingface.co/mesmertech/MAGI-2-SwiGLU-535) | ConvRot · 275.73 GB | [Wrapper](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper) · 门控与上投影使用不同位宽。 |
| [SN-QTIP-LDLQ-258](https://huggingface.co/mesmertech/MAGI-2-SN-QTIP-LDLQ-258) | 2.31 bpp · 144.8 GiB | [Wrapper](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper) · 482B；上游 480p 基准使用单张 RTX 5090、NVMe 和 87.5 GiB 主机内存限额。 |
| [RadixArk](https://huggingface.co/RadixArk/MAGI-2-INT4) | GPTQ INT4 | [SGLang](https://docs.sglang.io/cookbook/diffusion/SandAI/MAGI-2) · 按指南选择指定版本与子目录。 |
| [Alissonerdx](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI) | QTIP 2-bit · 128 GiB / QTIP-1.5-Mix · 105 GiB | [MAGI-2-ComfyUI](https://github.com/alisson-anjos/MAGI-2-ComfyUI) · 按[硬件表](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/docs/YOUR_PC.md)预留内存和硬盘空间。 |
| [Mamad8](https://huggingface.co/Mamad8/MAGI-2-experts-1-2-4-bit) | 1 / 2 / 4 位专家 | [Mamad](https://github.com/mamad8c/ComfyUI-MAGI2-Mamad) · 多提示词共享 SSD 读取。 |
| AtomicChat · [W3A8](https://huggingface.co/AtomicChat/MAGI-2-W3A8) · [W4A8](https://huggingface.co/AtomicChat/MAGI-2-W4A8) | 混合精度 | [Atomic](https://github.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic) · 按节点版本核对格式和批量大小。 |
| [IHaBiS](https://huggingface.co/IHaBiS/MAGI-2-FITQ) | FITQ | [FITQ 节点及离线量化工具](https://github.com/IHaBiS02/ComfyUI-MAGI2-FITQ) · 加载前检查底模版本。 |

<a id="components"></a>

## ◆ 文本编码器与音视频组件

| 组件 | 在 482B 管线中的作用 |
|---|---|
| [Qwen3.5-27B](https://huggingface.co/Qwen/Qwen3.5-27B) | 官方多模态编码器。Wrapper 用户可查看 [Q4_K_M GGUF 版本](https://huggingface.co/unsloth/Qwen3.5-27B-GGUF/blob/main/Qwen3.5-27B-Q4_K_M.gguf)。 |
| [Wan2.2 VAE](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B/blob/main/Wan2.2_VAE.pth) | 编码首帧和视觉参考，也可用于解码。 |
| [εar-VAE](https://huggingface.co/earlab/EAR_VAE) | 音频编解码器。官方使用 `pretrained_weight/ear_vae_44k.pyt`。 |
| [TurboVAED](https://huggingface.co/sand-ai/MAGI-2-TurboVAED) | 默认视频解码器，加快最后的解码阶段，去噪步数保持不变。 |

<a id="lora"></a>

## ◆ LoRA 与角色参考

<a id="turbo"></a>

### ◇ 加速 LoRA · 482B

[Alissonerdx 的 DMD2 指南](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/DISTILL_LORAS.md)覆盖文生视频、图生视频和参考生视频。以下均为实验性适配器。作者主要使用 QTIP 2-bit 或 W4A8，更换量化格式时需要确认加载器的权重映射。

| 适配器 | 使用建议 |
|---|---|
| [DMD2 v3 · g0042](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI/blob/main/loras/magi2_dmd2_v3_4-6step_WIP_g0042.safetensors) | 作者首选。预览用 6 步，720p 先试 8 步。用修订版文件或节点的自动跳层功能，排除第 0、1、38、39 层，减少边缘彩斑。 |
| [DMD2 v4 · g0120](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI/blob/main/loras/magi2_dmd2_v4_4-6step_WIP_g0120.safetensors) | 实验版，增加了高分辨率训练。建议和 v3 同场景比较暗部与饱和度。 |

[示例工作流](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/examples/t2v_dmd2_6step_clean.json)采用强度 **1.0**、Euler、`magi2_shifted`，视频 shift **7**、音频 shift **3**。文件名虽然带有 4 步，作者实际观察到快速运动时 4 步容易出现重影。建议保留一份关闭 LoRA 的 16 步结果用于对照。[全部修订版](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI/tree/main/loras)。

<a id="preview"></a>

### ◇ Preview 适配器 · 仅限 114B

- [feifeibear · Preview Distill LoRA](https://huggingface.co/feifeibear/MAGI-2-Preview-Distill-LoRA) — 实验性 8 NFE 蒸馏适配器，模型卡指定了 Preview 底模版本。
- [gc558 · F1 Distill & RL](https://huggingface.co/gc558/MAGI-2-preview-F1-Distill-RL-LoRAs) — 包含 DMD2、Flow-GRPO 等训练阶段，按模型卡选择适配器组合。

<a id="refmods"></a>

### ◇ RefMods

[Hearmeman24 的 RefMods](https://github.com/Hearmeman24/MAGI-2-RefMods) 将角色图片预编码并保存，可调节强度。复用角色时无需训练 LoRA。文件格式仍在迭代，请保留原图以便重新编码。[工作流示例](https://github.com/Hearmeman24/MAGI-2-RefMods/tree/main/example_workflows)。

<a id="nodes"></a>

## ◆ ComfyUI 节点

| 项目 | 适用场景 |
|---|---|
| [alisson-anjos · MAGI-2-ComfyUI](https://github.com/alisson-anjos/MAGI-2-ComfyUI) | QTIP 与 W4A8、DMD2 加载、参考输入和[提示词指南](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/docs/PROMPTS.md)。 |
| [mesmerlord · MAGI2Wrapper](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper) | 从 SSD 流式加载权重；main 支持 SN-QTIP-LDLQ-258，在兼容工作流中选择对应模型。[单卡实测](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper/blob/main/BENCHMARKS.md) |
| [Hearmeman24 · HmAI](https://github.com/Hearmeman24/Magi2-ComfyUI-HmAI) | INT4 流式推理和 Triton 算子，可选 SageAttention。[作者实测](https://github.com/Hearmeman24/Magi2-ComfyUI-HmAI#speed) |
| [darkshark9 · darkshark MAGI2](https://github.com/darkshark9/ComfyUI-darkshark-MAGI2) | 参考生视频模板，支持叠加兼容的 482B LoRA。 |
| [ash-629 · R2V Boost](https://github.com/ash-629/ComfyUI-MAGI2-R2V-Boost) | 配合 Alisson 节点使用，针对多参考生成和 Windows NVMe 读取优化。 |
| [Mamad](https://github.com/mamad8c/ComfyUI-MAGI2-Mamad) · [Atomic](https://github.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic) | 低位宽流式推理与多提示词批处理，分别使用配套权重。 |

<a id="workflows"></a>

### ◇ 工作流文件

先安装对应节点包。打开 JSON 链接，下载原始文件并拖入 ComfyUI，替换示例路径并检查模型选择框。

| 节点包 | 文生视频 | 首帧生视频 | 参考生视频 |
|---|---|---|---|
| Alisson | [T2V](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/examples/t2v_clean.json) · [DMD2 6-step](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/examples/t2v_dmd2_6step_clean.json) | [I2V](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/examples/i2v_low_vram.json) | [R2V](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/examples/r2v_low_vram.json) |
| Wrapper · NVFP4 · 720p | [T2V](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper/blob/main/examples/MAGI-2_NVFP4_720p_T2V.json) | [I2V](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper/blob/main/examples/MAGI-2_NVFP4_720p_I2V.json) | [R2V](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper/blob/main/examples/MAGI-2_NVFP4_720p_R2V.json) |
| Wrapper · INT8 · 720p | [T2V](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper/blob/main/examples/MAGI-2_INT8-ConvRot_720p_T2V.json) | [I2V](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper/blob/main/examples/MAGI-2_INT8-ConvRot_720p_I2V.json) | [R2V](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper/blob/main/examples/MAGI-2_INT8-ConvRot_720p_R2V.json) |

<a id="prompts"></a>

## ◆ 提示词写法与示例

- **Sand AI** · [Prompt guide](https://sand.ai/resource/magi-2-prompt-guide/) · [MAGI Skills](https://github.com/SandAI-org/magi-skills) · [English examples](https://github.com/SandAI-org/magi-skills/blob/main/skills/magi2-prompt-guide-skill/references/examples.en.md) · [中文示例](https://github.com/SandAI-org/magi-skills/blob/main/skills/magi2-prompt-guide-skill/references/examples.zh-CN.md)
- **本地推理**　[参考素材格式](https://github.com/SandAI-org/MAGI-2#references) · [T2V 改写指令](https://github.com/SandAI-org/MAGI-2/blob/main/inference/prompt_enhancement/prompts/t2v.md) · [I2V 改写指令](https://github.com/SandAI-org/MAGI-2/blob/main/inference/prompt_enhancement/prompts/i2v.md)
- **原创示例**　[同一场末班车戏的三种写法](examples/README.zh-CN.md) · [批量请求文件](examples/samples.json)

**起稿方法**　先确定机位，写清画面里发生的一件事，再把一个声音落到具体动作上。对白写明说话人，直接用希望听到的语言写出台词。

> 黄昏的车站售票窗，固定中景。售票员把一张纸票从玻璃下方推出来，票角轻敲金属托盘。她抬眼用普通话说：“还赶得上。”窗外响起列车铃声。

R2V 按**素材组顺序**分配编号，视频与原声可以合为一组。官方 CLI 的首帧用 `--image` 单独输入，不占参考编号。带参考素材的请求跳过[可选提示词改写](https://github.com/SandAI-org/MAGI-2#prompt-enhancement)，请直接写完整提示词。换用其他 UI 时先核对素材顺序。

<a id="inference"></a>

## ◆ 推理加速与基准测试

| 项目 | 关注点 |
|---|---|
| [SGLang Diffusion](https://docs.sglang.io/cookbook/diffusion/SandAI/MAGI-2) · [技术说明](https://www.lmsys.org/blog/2026-12-29-magi-2-day0-support/) | Cache-DiT S5 跳过五次视频更新，保留音频调度。短输入或参考视频可能使 Sol-Attention 回退至稠密注意力，需查日志确认。 |
| [vLLM-Omni](https://github.com/vllm-project/vllm-omni) · [MAGI-2 实测](https://vllm.ai/blog/2026-12-29-magi2-day0) | 分别对比多参考、首帧和纯文本请求。注意区分注意力算子加速比和整条视频耗时。 |
| [hibalos · 单卡基准](https://github.com/hibalos/magi2-single-gpu-bench) | 可查询硬件和操作系统设置的单卡实验。 |
| [SGLang + Miles](https://www.lmsys.org/blog/2026-12-29-magi-2-day0-support/) | 训练资料，涉及逐专家 LoRA 和音视频联合采样。 |
| [Wrapper 多卡分支](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper/tree/feat/multi-gpu-parallel) | Linux 下的 2/4/8 张 NVIDIA GPU 实验性并行推理，独立于 `main`；核对分支专用量化格式与内存要求。 |

**对照方法**　固定底模、输入顺序、时长、分辨率、帧率和种子。冷启动和预热后生成分别计时。除耗时外，一并核对运动主体、纹理、对白内容和音画同步。

<a id="contributing"></a>

## 参与维护

欢迎补充原始发布链接、适用底模、加载器及可复现的工作流或参数。请标记实验性项目，并将 Preview 资源单独归类。此索引提供上游资料入口，收录不代表已经独立实测。

目录形式参考 [wildminder/awesome-minimax-H3](https://github.com/wildminder/awesome-minimax-H3)。由 [JialeDeng](https://github.com/JialeDeng) 独立维护的社区索引。
