# Awesome MAGI-2

A field guide to Sand AI’s audio-video models, community weights, LoRAs, prompt recipes and runnable workflows.

<div align="center">

[![Sand AI](https://img.shields.io/badge/Sand_AI-MAGI--2-151827?style=for-the-badge)](https://github.com/SandAI-org/MAGI-2) [![Weights](https://img.shields.io/badge/Hugging_Face-Weights-FFD21E?style=for-the-badge)](https://huggingface.co/collections/sand-ai/magi-2) [![Workflows](https://img.shields.io/badge/ComfyUI-Workflows-4169E1?style=for-the-badge)](#workflows)

**English** · [简体中文](README.zh-CN.md) · Reviewed 2026-12-31

</div>

<details open>
<summary><b>Contents</b></summary>

- [Start here](#intro) · [Recent additions](#recent)
- [Models](#models) · [Checkpoints](#checkpoints) · [Community variants](#variants) · [Quantized models](#quants)
- [Text encoders and codecs](#components)
- [LoRAs](#lora) · [Acceleration](#turbo) · [Preview adapters](#preview) · [RefMods](#refmods)
- [ComfyUI nodes](#nodes) · [Workflow files](#workflows)
- [Prompt guides and examples](#prompts) · [Inference and benchmarks](#inference) · [Contributing](#contributing)

</details>

<a id="intro"></a>

## Start here

| I want to… | Start with |
|---|---|
| Run the reference implementation | [Inference code](https://github.com/SandAI-org/MAGI-2) · [Checkpoint layout](https://huggingface.co/sand-ai/MAGI-2) · [Sample batch](https://github.com/SandAI-org/MAGI-2/blob/main/assets/demo_samples.json) |
| Generate on one GPU | [Choose a build by RAM and VRAM](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/docs/YOUR_PC.md), then open a [matching graph](#workflows). |
| Direct a scene with images, video and speech | [Reference slots](#prompts) · [Three original prompt recipes](examples/README.md) |
| Serve multiple GPUs | [SGLang cookbook](https://docs.sglang.io/cookbook/diffusion/SandAI/MAGI-2) · [vLLM-Omni measurements](https://vllm.ai/blog/2026-12-29-magi2-day0) |

> **License check.** Read the [MAGI Model Community License](https://huggingface.co/sand-ai/MAGI-2/blob/main/LICENSE) before using the weights, derivatives or outputs. Sand AI requires separate permission for commercial use, including internal evaluation by a for-profit organization. Check each third-party component separately.

<a id="recent"></a>

## ◆ Recent additions

- **Fewer denoising steps** · [DMD2 v3 and v4](#turbo) target the full 482B model. Check the layer exclusions before trying 720p.
- **Reusable characters** · [RefMods](#refmods) save encoded references for repeated shots.
- **Single-GPU experiments** · [SwiGLU-535](https://huggingface.co/mesmertech/MAGI-2-SwiGLU-535) allocates different bit widths to expert projections. [Atomic](https://github.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic) groups expert work across clips.
- **Smaller single-GPU build** · [SN-QTIP-LDLQ-258](https://huggingface.co/mesmertech/MAGI-2-SN-QTIP-LDLQ-258) is 144.8 GiB; the Wrapper reports 19m 30s for a 5-second 480p/25 fps clip on one RTX 5090. This is an upstream benchmark, not an independent result.
- **Hardware coverage** · [MAGI-2-ComfyUI](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/docs/YOUR_PC.md#amd-cards-experimental) adds basic experimental AMD/ROCm support, tested on an RX 6800 (16 GB) with QTIP-1.5-Mix.
- **Serving** · [Cache-DiT and Sol-Attention](#inference) offer two ways to reduce the cost of long sequences.

<a id="models"></a>

## ◆ Models

<a id="checkpoints"></a>

### ◇ Checkpoints

| Release | Total / active per token | What to load |
|---|---|---|
| [MAGI-2](https://huggingface.co/sand-ai/MAGI-2) | 482B / ~27B | Current full release. BF16 transformer and audio statistics, plus the [external components](#components). [Code](https://github.com/SandAI-org/MAGI-2) |
| [MAGI-2 Preview](https://huggingface.co/sand-ai/MAGI-2-preview) | 114B / 6B | Earlier architecture. Follow its own checkpoint layout and [Preview adapter list](#preview). |

**482B defaults.** The reference pipeline generates picture and stereo audio together with 16 Euler steps. Choose 540p or 720p and 12.5 or 25 fps. At 16:9 the two presets yield 896×512 and 1280×720. See the [config](https://github.com/SandAI-org/MAGI-2/blob/main/configs/magi2.json) and [resolution table](https://github.com/SandAI-org/MAGI-2#resolution-and-frame-rate).

<a id="variants"></a>

### ◇ Community variants

These projects reuse MAGI-2 weights. The distinction matters when choosing an adapter or comparing step counts.

| Project | What changes |
|---|---|
| [Omega V1 INT8](https://huggingface.co/ELEZIOR/MAGI-2-Omega-V1-INT8) | DGX Spark pipeline with BF16 layers 0, 1, 38 and 39 and an INT8 core. |
| [Omega Super Fast](https://huggingface.co/ELEZIOR/MAGI-2-Omega-Super-Fast-INT8) | Reuses Omega V1. Eight low-resolution steps precede four full-resolution steps. Count both stages when benchmarking. |
| [RBA-MAGI-2](https://github.com/DAGroup-PKU/RBA-MAGI-2) | Hardware-specific inference paths, including an RTX PRO 6000 implementation with [NVFP4 weights](https://huggingface.co/DAGroup-PKU/RBA-MAGI-2-NVFP4). |

<a id="quants"></a>

### ◇ Quantized models

Sizes below describe files on disk. Account separately for runtime buffers, the encoder, codecs and host memory. Start with the loader listed in the same row. [More quantizations on Hugging Face](https://huggingface.co/models?other=base_model%3Aquantized%3Asand-ai%2FMAGI-2).

| Weights | Format / size | Loader and notes |
|---|---|---|
| [mesmertech INT8](https://huggingface.co/mesmertech/MAGI-2-INT8-ConvRot) | INT8 ConvRot · 485.84 GB | [Wrapper](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper) · Largest of the listed Mesmer builds. |
| [mesmertech INT4](https://huggingface.co/mesmertech/MAGI-2-INT4-ConvRot) | INT4 ConvRot · 244.85 GB | [Wrapper](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper) · Pick an INT4 graph. |
| [mesmertech W4A8](https://huggingface.co/mesmertech/MAGI-2-W4A8-ConvRot) | W4A8 ConvRot · 274.98 GB | [Wrapper](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper) · Four-bit weights with eight-bit activations. |
| [mesmertech NVFP4](https://huggingface.co/mesmertech/MAGI-2-NVFP4) | NVFP4 · 272.25 GB | [Wrapper](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper) · [SGLang settings](https://docs.sglang.io/cookbook/diffusion/SandAI/MAGI-2) |
| [SwiGLU-535](https://huggingface.co/mesmertech/MAGI-2-SwiGLU-535) | ConvRot · 275.73 GB | [Wrapper](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper) · Asymmetric gate and up projections. |
| [SN-QTIP-LDLQ-258](https://huggingface.co/mesmertech/MAGI-2-SN-QTIP-LDLQ-258) | 2.31 bpp · 144.8 GiB | [Wrapper](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper) · 482B; upstream 480p benchmark used one RTX 5090, NVMe and an 87.5 GiB host RAM limit. |
| [RadixArk](https://huggingface.co/RadixArk/MAGI-2-INT4) | GPTQ INT4 | [SGLang](https://docs.sglang.io/cookbook/diffusion/SandAI/MAGI-2) · Use the revision and subdirectory pinned in the cookbook. |
| [Alissonerdx](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI) | QTIP 2-bit · 128 GiB / QTIP-1.5-Mix · 105 GiB | [MAGI-2-ComfyUI](https://github.com/alisson-anjos/MAGI-2-ComfyUI) · Check the [hardware table](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/docs/YOUR_PC.md) for RAM and disk needs. |
| [Mamad8](https://huggingface.co/Mamad8/MAGI-2-experts-1-2-4-bit) | 1 / 2 / 4-bit experts | [Mamad](https://github.com/mamad8c/ComfyUI-MAGI2-Mamad) · Shares SSD reads across prompts. |
| AtomicChat · [W3A8](https://huggingface.co/AtomicChat/MAGI-2-W3A8) · [W4A8](https://huggingface.co/AtomicChat/MAGI-2-W4A8) | Mixed precision | [Atomic](https://github.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic) · See supported formats and batch sizes by release. |
| [IHaBiS](https://huggingface.co/IHaBiS/MAGI-2-FITQ) | FITQ | [FITQ nodes and offline quantizer](https://github.com/IHaBiS02/ComfyUI-MAGI2-FITQ) · Check the model family before loading. |

<a id="components"></a>

## ◆ Text encoders and codecs

| Component | Role in the 482B pipeline |
|---|---|
| [Qwen3.5-27B](https://huggingface.co/Qwen/Qwen3.5-27B) | Official multimodal encoder. For Wrapper, check its [Q4_K_M GGUF option](https://huggingface.co/unsloth/Qwen3.5-27B-GGUF/blob/main/Qwen3.5-27B-Q4_K_M.gguf). |
| [Wan2.2 VAE](https://huggingface.co/Wan-AI/Wan2.2-TI2V-5B/blob/main/Wan2.2_VAE.pth) | Encodes the first frame and visual references. Also available for decoding. |
| [εar-VAE](https://huggingface.co/earlab/EAR_VAE) | Audio codec. The official setup uses `pretrained_weight/ear_vae_44k.pyt`. |
| [TurboVAED](https://huggingface.co/sand-ai/MAGI-2-TurboVAED) | Default video decoder. It speeds up the last stage and leaves the denoising schedule unchanged. |

<a id="lora"></a>

## ◆ LoRAs and character references

<a id="turbo"></a>

### ◇ Acceleration LoRAs · 482B

[Alissonerdx’s DMD2 guide](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/DISTILL_LORAS.md) covers T2V, I2V and R2V. These are experimental adapters. The author’s primary configurations use QTIP 2-bit or W4A8. Verify your loader’s key mapping when changing quantization formats.

| Adapter | Suggested use |
|---|---|
| [DMD2 v3 · g0042](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI/blob/main/loras/magi2_dmd2_v3_4-6step_WIP_g0042.safetensors) | Author’s starting point. Try 6 steps for a draft, 8 for 720p. Use the revised file or the node’s automatic exclusion of layers 0, 1, 38 and 39 to avoid colored edge artifacts. |
| [DMD2 v4 · g0120](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI/blob/main/loras/magi2_dmd2_v4_4-6step_WIP_g0120.safetensors) | Experimental. Adds higher-resolution training. Check shadows and saturation against v3 on the same shot. |

Use strength **1.0**, Euler, `magi2_shifted`, video shift **7**, audio shift **3** in the [example graph](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/examples/t2v_dmd2_6step_clean.json). The filename mentions 4 steps. The author reports ghosting at 4, particularly during fast motion. Keep a 16-step render without the LoRA for comparison. [All revisions](https://huggingface.co/Alissonerdx/MAGI-2-ComfyUI/tree/main/loras).

<a id="preview"></a>

### ◇ Preview adapters · 114B only

- [feifeibear · Preview Distill LoRA](https://huggingface.co/feifeibear/MAGI-2-Preview-Distill-LoRA) — Experimental eight-evaluation adapter with a pinned Preview base revision.
- [gc558 · F1 Distill & RL](https://huggingface.co/gc558/MAGI-2-preview-F1-Distill-RL-LoRAs) — Several training stages including DMD2 and Flow-GRPO. Follow the model card for the adapter combination.

<a id="refmods"></a>

### ◇ RefMods

[Hearmeman24’s RefMods](https://github.com/Hearmeman24/MAGI-2-RefMods) store pre-encoded character pictures and expose a strength control. This lets you reuse an identity without training a LoRA. The format is experimental. Keep the original images so you can rebuild the file. [Examples](https://github.com/Hearmeman24/MAGI-2-RefMods/tree/main/example_workflows).

<a id="nodes"></a>

## ◆ ComfyUI nodes

| Project | Why use it |
|---|---|
| [alisson-anjos · MAGI-2-ComfyUI](https://github.com/alisson-anjos/MAGI-2-ComfyUI) | QTIP and W4A8 builds, DMD2 loader, reference inputs and a [prompt guide](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/docs/PROMPTS.md). |
| [mesmerlord · MAGI2Wrapper](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper) | Streams weights from SSD; main supports SN-QTIP-LDLQ-258. Choose the model in a compatible workflow. [Single-GPU benchmarks](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper/blob/main/BENCHMARKS.md) |
| [Hearmeman24 · HmAI](https://github.com/Hearmeman24/Magi2-ComfyUI-HmAI) | INT4 streaming and Triton kernels, with optional SageAttention. [Author’s measurements](https://github.com/Hearmeman24/Magi2-ComfyUI-HmAI#speed) |
| [darkshark9 · darkshark MAGI2](https://github.com/darkshark9/ComfyUI-darkshark-MAGI2) | Templates for reference clips and stacking compatible 482B LoRAs. |
| [ash-629 · R2V Boost](https://github.com/ash-629/ComfyUI-MAGI2-R2V-Boost) | Companion to Alisson’s nodes for multi-reference runs and Windows NVMe I/O. |
| [Mamad](https://github.com/mamad8c/ComfyUI-MAGI2-Mamad) · [Atomic](https://github.com/AtomicBot-ai/ComfyUI-MAGI2-Atomic) | Explore low-bit streamed inference and multiple prompts per batch. Each uses its own weights. |

<a id="workflows"></a>

### ◇ Workflow files

Install the corresponding node pack first. Open a JSON link, download the raw file, then drop it into ComfyUI. Replace example paths and check the model selectors.

| Node pack | Text → video | First frame → video | References → video |
|---|---|---|---|
| Alisson | [T2V](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/examples/t2v_clean.json) · [DMD2 6-step](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/examples/t2v_dmd2_6step_clean.json) | [I2V](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/examples/i2v_low_vram.json) | [R2V](https://github.com/alisson-anjos/MAGI-2-ComfyUI/blob/main/examples/r2v_low_vram.json) |
| Wrapper · NVFP4 · 720p | [T2V](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper/blob/main/examples/MAGI-2_NVFP4_720p_T2V.json) | [I2V](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper/blob/main/examples/MAGI-2_NVFP4_720p_I2V.json) | [R2V](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper/blob/main/examples/MAGI-2_NVFP4_720p_R2V.json) |
| Wrapper · INT8 · 720p | [T2V](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper/blob/main/examples/MAGI-2_INT8-ConvRot_720p_T2V.json) | [I2V](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper/blob/main/examples/MAGI-2_INT8-ConvRot_720p_I2V.json) | [R2V](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper/blob/main/examples/MAGI-2_INT8-ConvRot_720p_R2V.json) |

<a id="prompts"></a>

## ◆ Prompt guides and examples

- **Sand AI** · [Prompt guide](https://sand.ai/resource/magi-2-prompt-guide/) · [MAGI Skills](https://github.com/SandAI-org/magi-skills) · [English examples](https://github.com/SandAI-org/magi-skills/blob/main/skills/magi2-prompt-guide-skill/references/examples.en.md) · [中文示例](https://github.com/SandAI-org/magi-skills/blob/main/skills/magi2-prompt-guide-skill/references/examples.zh-CN.md)
- **Local pipeline** · [Reference syntax](https://github.com/SandAI-org/MAGI-2#references) · [T2V enhancer](https://github.com/SandAI-org/MAGI-2/blob/main/inference/prompt_enhancement/prompts/t2v.md) · [I2V enhancer](https://github.com/SandAI-org/MAGI-2/blob/main/inference/prompt_enhancement/prompts/i2v.md)
- **Worked example** · [The last train, three ways](examples/README.md) · [Sample batch](examples/samples.json)

**A useful first draft** gives the camera a starting position, describes one visible change, then ties a sound to a specific action. For dialogue, name the speaker and quote the line in the language you want to hear.

> A locked medium shot of a station clerk at dusk. She slides a paper ticket under the glass. The ticket taps the metal tray. She looks up and says in Mandarin, “还赶得上。” A train bell rings outside.

For R2V, assign roles **in group order**. A video and its soundtrack can share one group. In the official CLI, a first frame uses `--image` and does not consume a reference slot. Requests with references bypass the [optional prompt enhancer](https://github.com/SandAI-org/MAGI-2#prompt-enhancement). Check your UI’s ordering before reusing a prompt.

<a id="inference"></a>

## ◆ Inference and benchmarks

| Project | What to check |
|---|---|
| [SGLang Diffusion](https://docs.sglang.io/cookbook/diffusion/SandAI/MAGI-2) · [Engineering notes](https://www.lmsys.org/blog/2026-12-29-magi-2-day0-support/) | Cache-DiT S5 skips five video updates and keeps the audio schedule. Sol-Attention can revert to dense attention on short inputs or video references. Verify the selected path in logs. |
| [vLLM-Omni](https://github.com/vllm-project/vllm-omni) · [MAGI-2 results](https://vllm.ai/blog/2026-12-29-magi2-day0) | Compare mixed references, first frames and text separately. Attention kernel speedups and full video latency are reported independently. |
| [hibalos · Single-GPU bench](https://github.com/hibalos/magi2-single-gpu-bench) | Single-card experiments with hardware and operating system details. |
| [SGLang + Miles](https://www.lmsys.org/blog/2026-12-29-magi-2-day0-support/) | Training resources covering per-expert LoRA and joint audio-video rollouts. |
| [Wrapper multi-GPU branch](https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper/tree/feat/multi-gpu-parallel) | Experimental 2/4/8 NVIDIA GPU inference on Linux, separate from `main`; check branch-specific format and memory guidance. |

**Compare fairly.** Hold the same checkpoint, input order, duration, resolution, fps and seed. Report cold start and warm generation separately. Review a moving subject, fine textures, the exact spoken line and sound timing alongside the elapsed time.

<a id="contributing"></a>

## Contributing

Please link to the original release, identify the target model and loader, and include a graph or settings when possible. Label experimental work and keep Preview entries separate. This index links to upstream work. Inclusion does not imply independent testing.

Inspired by [wildminder/awesome-minimax-H3](https://github.com/wildminder/awesome-minimax-H3). Independent community index maintained by [JialeDeng](https://github.com/JialeDeng).
