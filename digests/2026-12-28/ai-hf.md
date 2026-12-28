# Hugging Face Trending Models Weekly 2026-12-28

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-28 00:54 UTC

---

# Hugging Face Trending Models Digest — December 28, 2026

## 1. Today's Highlights

Qwen4-35B-A3B is the dominant force on the Hub today, racking up 11,974 weekly likes and spawning both massive GGUF and "uncensored" community derivatives with tens of millions of downloads. Lightricks/LTX-2.5 leads all models by likes (17,613) as video generation continues its surge, with image-to-video and image-to-3D models (Apple's FLiTo, Meta's ActionMeshV2) appearing prominently. Mistral's new NemoChonk family and Meta's Muse-Glimmer-1.5-30B are drawing heavy quantization activity from ISTA-DASLab, unsloth, and AtomicChat. A striking trend is the sheer download volume of community GGUF quants — unsloth/Qwen4 at 46.5M downloads and AtomicChat's uncensored Qwen4 variant at nearly 20M — dwarfing their base models. Meanwhile, MoE architectures (A3B, A7B naming) have become the default across nearly every major lab's flagship.

---

## 2. Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [GLM-5.4](https://huggingface.co/zai-org/GLM-5.4) | zai-org | 1,067 | 14,124 | zai-org's latest GLM generation using a new "glm_loop" architecture for conversational text generation. It's trending as a top open-weight alternative in the competitive Chinese LLM ecosystem. |
| [Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) | nvidia | 1,227 | 22,136 | NVIDIA's MoE model (30B total, 3B active) built on the nemotron_h architecture. It's gaining traction as a deployable, efficient enterprise-grade open model. |
| [Ling-3.3-flash](https://huggingface.co/inclusionAI/Ling-3.3-flash) | inclusionAI | 448 | 2,934 | inclusionAI's multimodal-capable MoE using the bailing_moe_v3_vl architecture. It's a fresh face attracting attention for its efficient flash-tier performance. |
| [Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) | tencent | 473 | 6,320 | Tencent's Hunyuan 4.1 flash-tier model supporting text-generation with multimodal pipelines. It's being watched as Tencent's push into the efficient open-weight tier. |
| [Neutrino-2](https://huggingface.co/FermionResearch/Neutrino-2) | FermionResearch | 627 | 12,050 | A reasoning-focused model with a "looped" architecture from FermionResearch. It's trending among researchers interested in non-standard recurrent/looped transformer designs. |
| [Dory2.0-4B-BF16](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16) | nvidia | 321 | 7,023 | NVIDIA's compact 4B text-generation model in full BF16 precision. It serves as the reference checkpoint for the popular GGUF variant attracting small-model enthusiasts. |
| [loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 1,140 | 535,811 | A ternary-quantized conversational model with tool-use support, sized to run in 6GB. Its huge download count reflects demand for ultra-low-footprint local models. |
| [daughter-eim1](https://huggingface.co/Sauers/daughter-eim1) | Sauers | 266 | 2,932 | A character-level poetry model from an independent author aimed at interpretability research. It's a niche but notable example of small-scale, interpretability-focused releases trending. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 2,178 | 83,905 | Meta's 30B multimodal image-text-to-text model in the Muse-Glimmer family. It's trending as a flagship open multimodal checkpoint and the base for multiple quantizations. |
| [NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 2,966 | 52,407 | Mistral's 95B MoE with only 7B active parameters, supporting image-text-to-text in English and French. It's trending for delivering large-model capability at small active-parameter cost. |
| [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 11,974 | 567,520 | Qwen's flagship 35B MoE (3B active) multimodal model under Apache 2.0. As the clear leader in weekly likes, it anchors the entire trending ecosystem. |
| [DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 5,319 | 235,891 | DeepSeek's V4.1 flash release handling both text and image-text-to-text. It's trending as DeepSeek's latest efficient frontier model with strong download velocity. |
| [LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 17,613 | 3,776,294 | Lightricks' image-to-video, text-to-video, and video-to-video diffusion model. It leads the entire list by likes and downloads among generation models, signaling video generation's breakout moment. |
| [flux-3-image-klein-comfy](https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy) | black-forest-labs | 6,064 | 1,174,928 | Black Forest Labs' FLUX 3 image generation/editing model packaged for ComfyUI. It's trending heavily among the creative community for accessible image-editing workflows. |
| [Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 1,894 | 613,972 | Ideogram's 4.6 dev image-to-image editing model, also ComfyUI-ready. It's a direct competitor to FLUX in the trending image-editing space. |
| [FLiTo](https://huggingface.co/apple/FLiTo) | apple | 1,106 | 102,513 | Apple's image-to-3D model using Gaussian splatting with MLX support. It's notable for Apple entering the 3D generation space with native Apple Silicon tooling. |
| [ActionMeshV2](https://huggingface.co/facebook/ActionMeshV2) | facebook | 377 | 2,868 | Meta's video-to-4D animation model producing 4D outputs from video. It's an early-stage but interesting research release in the emerging 4D generation field. |
| [Minimax-h3_Singularity_V3](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3) | DataifyResearch | 502 | 739,053 | A reference-to-video generation model with audio-video capability. It's trending for its huge download count in the competitive video-generation space. |
| [ZONOS3-Small](https://huggingface.co/Zyphra/ZONOS3-Small) | Zyphra | 275 | 91,850 | Zyphra's any-to-any text-to-audio model in the ZONOS3 family. It's an audio-generation entrant with both safetensors and GGUF availability. |

### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [TinyASR](https://huggingface.co/TelegramMessenger/TinyASR) | TelegramMessenger | 618 | 0 | An automatic-speech-recognition model from TelegramMessenger targeting lightweight ASR. Despite zero recorded downloads, it's trending on likes as a notable speech-recognition release. |
| [neutts-mini-1](https://huggingface.co/neuphonic/neutts-mini-1) | neuphonic | 452 | 9,539 | Neuphonic's multilingual text-to-speech model with voice cloning, optimized for on-device inference. It's trending among developers seeking compact, cloneable TTS. |

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Muse-Glimmer-1.5-30B-GSQ-RCO-GGUF) | ISTA-DASLab | 595 | 1,166,392 | A mixed-precision GGUF quantization of Meta's Muse-Glimmer using GSQ-RCO methods. Its 1.1M+ downloads show strong demand for research-grade quant techniques. |
| [Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 1,079 | 3,765,139 | Unsloth's widely-used GGUF quantization of Muse-Glimmer-1.5-30B. With 3.7M downloads, it's the primary route for local users to run Meta's multimodal model. |
| [Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | AtomicChat | 1,251 | 4,688,284 | AtomicChat's uncensored imatrix GGUF variant of Muse-Glimmer with mixed-precision encoding. Its 4.7M downloads outpace the base GGUF, reflecting demand for unfiltered local models. |
| [Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,947 | 46,486,217 | Unsloth's GGUF quant of Qwen4-35B-A3B capturing the exact base-model format. At 46.5M downloads, it's the single most-downloaded model in this digest. |
| [Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 5,136 | 19,971,665 | AtomicChat's uncensored Qwen4 GGUF variant for llama.cpp. Nearly 20M downloads underscore a strong community preference for unrestricted local Qwen deployment. |
| [Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,875 | 7,684,527 | ISTA-DASLab's mixed-precision GSQ-RCO quantization of Qwen4. Its 7.7M downloads validate the research lab's quant methods at scale. |
| [NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/NemoChonk-Nano-95B-A7B-Preview-GSQ-RCO-GGUF) | ISTA-DASLab | 303 | 528,057 | A GSQ-RCO quantized GGUF of Mistral's NemoChonk preview. It enables the 95B MoE to run in local environments, driving half a million downloads. |
| [DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/DeepSeek-V4.1-Flash-1214-GSQ-RCO-GGUF) | ISTA-DASLab | 357 | 2,319,254 | ISTA-DASLab's quantized GGUF of DeepSeek-V4.1-Flash. Over 2.3M downloads highlight sustained interest in running DeepSeek locally. |
| [NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF](https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-GGUF) | nvidia | 464 | 122,439 | NVIDIA's official llama.cpp-compatible GGUF of Dory2.0-4B. It's the vendor's own quant offering for small local deployments. |

---

## 3. Ecosystem Signal

The Qwen4 family is unmistakably the momentum leader, with its base model and derivatives monopolizing download charts (over 74M combined across quant variants). MoE architectures have gone mainstream: nearly every flagship — Qwen4, NemoChonk, Nemotron-Cascade, Ling-3.3 — uses sparse active parameters (A3B, A7B), confirming efficiency-per-token as the central design goal. Open-weight models dominate this trending list entirely, with no proprietary/gated models present — every entry is downloadable, reinforcing the Hub's open-first posture. A clear research-vs-deployment split is emerging: ISTA-DASLab's GSQ-RCO method now ranks among the most-downloaded quantizations, suggesting research quantization techniques are reaching production use. Community "uncensored" and imatrix fine-tunes from AtomicChat consistently outpace official GGUFs in downloads, indicating strong demand for unrestricted local deployment. Video and 3D generation (LTX-2.5, FLiTo, ActionMeshV2) is the fastest-rising modality by likes.

---

## 4. Worth Exploring

**Qwen4-35B-A3B** — The clear center of gravity today. With 11,974 likes and the whole quantization ecosystem built around it, studying it offers the best picture of where efficient MoE multimodal design is heading in 2026.

**LTX-2.5** — Leading the entire list on likes (17,613) and downloads (3.7M), it's the strongest signal of video generation's maturation. Worth examining for both architecture and its ComfyUI-friendly diffusion-single-file packaging.

**ISTA-DASLab's GSQ-RCO GGUF series** — Rather than a single model, this quantization family (spanning Qwen4, Muse-Glimmer, NemoChonk, and DeepSeek-V4.1) deserves attention as a methodology: its research-grade mixed-precision quantization is now pulling millions of downloads and shaping how large open models actually get deployed.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*