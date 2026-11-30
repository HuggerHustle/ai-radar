# Hugging Face Trending Models Weekly 2026-11-30

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-11-30 02:37 UTC

---

# 🤗 Hugging Face Trending Models Digest — 2026-11-30

## 1. Today's Highlights

The Inkling-2-Mini family dominates this week's chart, with five separate repos (official, GGUF, uncensored, abliterated, and quantized variants) collectively drawing millions of downloads — a striking example of how a single popular base model spawns an entire ecosystem of community derivatives. Qwen's Qwen3.8-27B leads in raw engagement with 22,076 likes and 5.5M downloads, cementing Alibaba's family as a default choice for open-weight multimodal work. Lightricks' LTX-2.5 is the week's biggest breakout release at 13,981 likes, pushing high-fidelity video generation into the mainstream. Meanwhile, NVIDIA, Apple, Meta, and Baidu all shipped notable entries, signaling that big-lab competition in open weights remains intense. Ternary and 2-bit quantization (e.g., Ternary-Bonsai-2.5) continues to mature as a serious deployment path.

---

## 2. Trending Models

### 🧠 Language Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Qwen | 22,076 | 5,507,087 | Alibaba's flagship 27B image-text-to-text model, leading the chart by a wide margin in both likes and downloads. Its popularity reflects the Qwen family's status as a go-to open-weight base for chat and multimodal applications. |
| [DeepSeek-V4.1-Flash-1017](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017) | deepseek-ai | 6,927 | 553,656 | DeepSeek's "Flash" iteration of V4.1, a text-generation and image-text-to-text model built on the deepseek_v41 architecture. High likes with moderate downloads suggest strong anticipation and early adoption among the open-LLM community. |
| [ERNIE-5.5-Flash-Preview](https://huggingface.co/baidu/ERNIE-5.5-Flash-Preview) | baidu | 472 | 4,711 | Baidu's preview release of ERNIE 5.5 Flash, a MoE-based text-generation model. Low download counts reflect its preview status, but its presence signals growing international interest in Chinese open-weight LLMs. |
| [Ling-3.2-air](https://huggingface.co/inclusionAI/Ling-3.2-air) | inclusionAI | 366 | 3,077 | A MIT-licensed MoE model with custom code and eval results, from inclusionAI's Ling family. It's trending as a lightweight, permissively licensed option for experimentation. |
| [Raon-1-mini](https://huggingface.co/KRAFTON/Raon-1-mini) | KRAFTON | 256 | 2,243 | A compact text-generation model from KRAFTON's Raon family. Modest but steady engagement marks it as an emerging Korean-origin open-weight entrant. |
| [Kolibri-1.1](https://huggingface.co/Aleph-Alpha/Kolibri-1.1) | Aleph-Alpha | 253 | 2,357 | A vLLM-ready MoE reasoning model from Aleph-Alpha. Its reasoning focus and vLLM compatibility make it attractive for efficient inference pipelines. |

### 🎨 Multimodal & Generation

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 13,981 | 3,063,511 | Lightricks' next-gen video model supporting image-to-video, text-to-video, and video-to-video. It's the week's breakout release, with 13,981 likes and 3M+ downloads signaling surging demand for open video generation. |
| [Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 6,777 | 211,843 | The original image-text-to-text Inkling-2-Mini, a conversational MoE model with the inkling2_loop architecture. It's the base of a sprawling derivative ecosystem and anchors the week's trending conversation. |
| [flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 4,922 | 827,872 | Black Forest Labs' ComfyUI-ready FLUX 3 image generation and editing model. Its single-file diffusion format and ComfyUI integration drive strong adoption among creative workflows. |
| [sam3](https://huggingface.co/facebook/sam3) | facebook | 8,526 | 1,675,720 | Meta's Segment Anything 3, a mask-generation model with video support and feature extraction. It's a foundational tool for segmentation and is trending strongly as an open vision backbone. |
| [sam-3d-body-dinov3](https://huggingface.co/facebook/sam-3d-body-dinov3) | facebook | 2,306 | 22,652 | Meta's 3D human mesh recovery and pose estimation model built on DINOv3. It's gaining traction for 3D body reconstruction and pose-driven applications. |
| [DepthPro2](https://huggingface.co/apple/DepthPro2) | apple | 1,429 | 0 | Apple's second-gen monocular metric depth estimation model, supporting video depth. Zero downloads yet 1,429 likes shows intense community anticipation for this just-released vision model. |
| [Qwen-Image-2.1-Uncensored-Omni-Quantized](https://huggingface.co/chatrlabs/Qwen-Image-2.1-Uncensored-Omni-Quantized) | chatrlabs | 1,143 | 677,672 | A quantized, uncensored variant of Qwen-Image 2.1 for text-to-image generation. It combines GGUF quantization with an uncensored finetune, appealing to local-generation enthusiasts. |
| [MAGI-2-preview](https://huggingface.co/sand-ai/MAGI-2-preview) | sand-ai | 461 | 0 | A preview multimodal model supporting text-to-video, image-to-video, and even text-to-audio-video. Zero downloads but 461 likes indicate early buzz around this ambitious audio-video generation preview. |
| [Nemotron-Labs-Image-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Image-30B-A3B) | nvidia | 450 | 2,331 | NVIDIA's 30B-A3B text-to-image model built on the nemotron_h architecture. It's a notable entry from NVIDIA into open image generation with a sparse MoE design. |
| [Ming-Image-0.2-Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) | inclusionAI | 290 | 923 | A design-focused text-to-image model from inclusionAI's Ming family, built on a MoE architecture. It targets design-oriented generation with a custom diffusers pipeline. |
| [voice-isolator](https://huggingface.co/inworld/voice-isolator) | inworld | 1,087 | 25,148 | Inworld's audio-to-audio speech enhancement and denoising model. It's trending for practical voice isolation in speech pipelines and content production. |
| [Haru-4B](https://huggingface.co/higurashi-ai/Haru-4B) | higurashi-ai | 1,213 | 11,803 | A 4B full-duplex speech-to-speech model supporting real-time conversational audio. Its full-duplex capability makes it a standout for interactive voice agents. |

### 🔧 Specialized Models

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Sulphur-3](https://huggingface.co/SulphurAI/Sulphur-3) | SulphurAI | 1,522 | 888,085 | A finetune of MiniMax-H3 (minimax-h3 architecture) with a custom license. High downloads suggest it's being adopted as a capable base for downstream specialization. |
| [OCRia-nano-1](https://huggingface.co/llamaindex/OCRia-nano-1) | llamaindex | 461 | 12,632 | LlamaIndex's compact ONNX-based OCR model for PDF-to-markdown parsing. It's trending for document AI pipelines needing lightweight, local OCR. |
| [Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | kandinskylab | 411 | 1,744 | A diffusers-based image super-resolution model from the Kandinsky lab. It's a focused tool for upscaling and restoration workflows. |
| [GigaAM-v4](https://huggingface.co/ai-sage/GigaAM-v4) | ai-sage | 92 | 3,352 | A Russian-language automatic speech recognition and feature-extraction model. It's a niche but important ASR entry for non-English speech applications. |

### 📦 Fine-tunes & Quantizations

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF](https://huggingface.co/DavidAU/Qwen3.8-27B-TURBO-Fable-Cold-Fusion-735-882-Heretic-Uncensored-NEO-CODER-MAX-MTP-GGUF) | DavidAU | 4,546 | 1,976,924 | A wildly named community GGUF finetune of Qwen3.8-27B, uncensored and coder-focused. Its 4,546 likes and ~2M downloads show strong appetite for specialized local Qwen derivatives. |
| [Inkling-2-Mini-GGUF](https://huggingface.co/unsloth/Inkling-2-Mini-GGUF) | unsloth | 1,757 | 3,926,671 | Unsloth's GGUF conversion of Inkling-2-Mini, the highest-download model in this week's list at 3.9M. It's the primary local-deployment path for the Inkling family. |
| [Inkling-2-Mini-Uncensored-GGUF](https://huggingface.co/AtomicChat/Inkling-2-Mini-Uncensored-GGUF) | AtomicChat | 1,166 | 1,470,331 | An uncensored LoRA-based GGUF variant of Inkling-2-Mini for llama.cpp. It's trending as a popular uncensored local option with 1.4M downloads. |
| [Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) | prism-ml | 873 | 554,366 | A ternary 2-bit GGUF model for llama.cpp, pushing extreme quantization into a 27B-class model. Its 554K downloads highlight growing interest in ultra-low-bit deployment. |
| [Inkling-2-Mini-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF) | ISTA-DASLab | 431 | 139,677 | A research-oriented mixed-precision quantization (GSQ/RCO) of Inkling-2-Mini. It's notable for advancing quantization methodology on a popular base model. |
| [Inkling-2-Mini-abliterated-GGUF](https://huggingface.co/orcarouter/Inkling-2-Mini-abliterated-GGUF) | orcarouter | 417 | 25,915 | An abliterated GGUF variant of Inkling-2-Mini for local llama.cpp use. It's part of the broader uncensored-community trend around the Inkling base. |
| [Inkling-2-Mini-Strata](https://huggingface.co/strata-engine/Inkling-2-Mini-Strata) | strata-engine | 387 | 5,571 | A quantized MoE variant of Inkling-2-Mini from strata-engine. It's a smaller but growing participant in the Inkling derivative ecosystem. |
| [Qwen3.8-27B-NariQ-GGUF](https://huggingface.co/nari-labs/Qwen3.8-27B-NariQ-GGUF) | nari-labs | 317 | 43,939 | A NariQ-quantized GGUF of Qwen3.8-27B, positioned for coding agents. It's a practical local option for agentic coding workflows. |

---

## 3. Ecosystem Signal

The Inkling-2-Mini family is the clearest momentum story this week: five derivatives (official, Unsloth GGUF, uncensored, abliterated, and Strata) span the full range from 3.9M downloads down to 5.5K, demonstrating how a single strong base model can seed an entire supply chain of quantizations and finetunes. The Qwen family shows similar dynamics — Qwen3.8-27B's 22K likes and 5.5M downloads fuel community derivatives like DavidAU's elaborate uncensored coder GGUF (2M downloads) and NariQ's quantized version. Quantization activity is notably intense: ternary 2-bit models, GSQ/RCO mixed precision, and NariQ all appear, signaling that ultra-low-bit deployment is moving from research curiosity to practical default. Open-weight competition is fierce across labs — NVIDIA, Apple, Meta, Baidu, and DeepSeek all shipped entries — while "uncensored" and "abliterated" variants remain a persistent, high-engagement subculture, particularly around popular bases. Proprietary licensing is largely absent; MIT and permissive tags dominate, reinforcing open weights as the ecosystem's center of gravity.

---

## 4. Worth Exploring

1. **Lightricks/LTX-2.5** — The week's breakout release at 13,981 likes. If you work with video generation, this is the most complete open video toolkit on the list, covering image-to-video, text-to-video, and video-to-video in one model. It's the best signal of where open video generation is heading.

2. **Qwen/Qwen3.8-27B** — The highest-engagement model this week and the anchor of a thriving derivative ecosystem. Studying it offers both a strong general-purpose base and a window into how the open-weight community builds on top of a flagship model.

3. **prism-ml/Ternary-Bonsai-2.5-27B-GGUF** — The most technically interesting quantization entry: a 2-bit ternary 27B model with 554K downloads. It's worth studying as a case in extreme quantization and its practical trade-offs for local deployment.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*