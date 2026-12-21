# Hugging Face Trending Models Weekly 2026-12-21

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-21 00:21 UTC

---

# 🤗 Hugging Face Trending Models Digest — 2026-12-21

## 1. Today's Highlights

This week's leaderboard is dominated by the **Qwen4-35B-A3B** MoE family, which has spawned an extraordinary ecosystem of GGUF quantizations and uncensored derivatives — with `unsloth/Qwen4-35B-A3B-GGUF` alone pulling in 38.8M downloads. **Lightricks/LTX-2.5** is the breakout non-LLM release, topping the likes chart at 16,520 for its image-to-video capabilities, signaling that video generation is now a first-class citizen on the Hub. The **DeepSeek-V4.1-Flash-1214** and **Muse-Glimmer-1.5-30B** families are also seeing heavy community fine-tuning and quantization activity. Notably, uncensored variants (`AtomicChat`, `OpenUncensored`) are racking up massive download counts, suggesting strong demand for unaligned open-weight models. Meanwhile, Mistral's **NemoChonk** preview line and NVIDIA's **Nemotron** series round out a very active week for frontier labs.

---

## 2. Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 10,918 | 439,362 | A 35B-parameter MoE model with only 3B active parameters, offering strong efficiency for its class. It is trending as the foundational base for a wave of community quantizations and fine-tunes this week. |
| [mistralai/NemoChonk-Nano-95B-A7B-Preview](https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview) | mistralai | 1,984 | 20,465 | A preview MoE model with 95B total and 7B active parameters, conversational and bilingual (en/fr). It is trending as a preview release that has already spawned multiple community derivatives. |
| [meta-models/Muse-Glimmer-1.5-30B](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B) | meta-models | 1,070 | 14,907 | A 30B conversational multimodal LLM from the Muse-Glimmer line. It is trending both on its own and as the base for community GGUF and uncensored conversions. |
| [mistralai/NemoChonk-Flash-422B-A24B-Preview](https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview) | mistralai | 736 | 5,548 | A massive 422B-parameter MoE preview with 24B active parameters, aimed at high-end conversational workloads. Its size and preview status make it a notable frontier-lab release. |
| [nvidia/Nemotron-Labs-Cascade-3-30B-A3B](https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B) | nvidia | 441 | 4,868 | A 30B MoE text-generation model from NVIDIA's Nemotron Labs. It is trending as part of NVIDIA's expanding open-weight Nemotron lineup. |
| [nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4) | nvidia | 431 | 3,690 | An 8B decision-oriented model quantized in NVFP4 for vLLM deployment. It is notable for targeting agentic/decision workloads with a compact footprint. |
| [GeneralReasoning/Relic-Y2K-20B-Chat](https://huggingface.co/GeneralReasoning/Relic-Y2K-20B-Chat) | GeneralReasoning | 317 | 1,697 | A 20B Qwen3-based chat model with a retro Y2K theme. It is trending as a niche but distinctive community chat release. |
| [jesdga/Mistral-5-Nano-Basalt](https://huggingface.co/jesdga/Mistral-5-Nano-Basalt) | jesdga | 262 | 437,163 | A quantized MoE derivative of Mistral's NemoChonk-Nano preview. It is trending due to high download volume from users seeking a compact Mistral-5 variant. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 16,520 | 3,420,061 | A diffusion model supporting image-to-video, text-to-video, and video-to-video. It is the top-liked model this week, underscoring video generation's rise on the Hub. |
| [deepseek-ai/DeepSeek-V4.1-Flash-1214](https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214) | deepseek-ai | 4,303 | 121,760 | DeepSeek's V4.1 Flash multimodal image-text-to-text model. It is trending as the base for numerous community quantizations and uncensored forks. |
| [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 1,441 | 492,524 | A ComfyUI-ready single-file diffusion model for image-to-image and editing. It is trending for its plug-and-play integration with the popular ComfyUI workflow. |
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 1,432 | 10,321 | The diffusers-format release of Ideogram 4.6-dev for image editing and text-to-image. It is trending alongside its Comfy variant as a leading image-editing option. |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 1,273 | 11,706 | A text-to-audio music generation model capable of full song generation. It is trending as one of the few high-quality open music-generation releases this week. |
| [apple/FLiTo](https://huggingface.co/apple/FLiTo) | apple | 635 | 0 | An image-to-3D model using Gaussian splatting, built on Apple's MLX framework. It is notable for being an Apple MLX-native 3D generation release, despite zero recorded downloads so far. |
| [fishaudio/realtime1-mini-thinker](https://huggingface.co/fishaudio/realtime1-mini-thinker) | fishaudio | 452 | 2,030 | A realtime audio-text-to-text voice-agent model from Fish Audio. It is trending for enabling low-latency conversational voice agents. |
| [naklecha/caramel-2](https://huggingface.co/naklecha/caramel-2) | naklecha | 359 | 5,235 | An MLX-native text-to-speech model. It is trending as a lightweight TTS option optimized for Apple Silicon. |
| [Sandflow/dust-research-v1-9b](https://huggingface.co/Sandflow/dust-research-v1-9b) | Sandflow | 421 | 3,570 | A 9B Qwen3.5-based multimodal model touching image-text-to-text and image-to-3D. It is trending as a compact research-oriented multimodal release. |

### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B) | SteelmanLabs | 701 | 5,021 | A compact 0.8B robotics/VLA model for computer-use, browser-use, and GUI agents. It is trending for making GUI-agent capability accessible at a very small parameter count. |

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 4,496 | 15,903,735 | An uncensored GGUF quantization of Qwen4-35B-A3B for llama.cpp. It is trending on enormous download volume, reflecting strong demand for unaligned local models. |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 4,460 | 38,873,202 | Unsloth's GGUF quantization of Qwen4-35B-A3B. It is the single most-downloaded model this week, highlighting Unsloth's dominance in the GGUF space. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,552 | 6,218,214 | A mixed-precision GSQ/RCO-quantized GGUF of Qwen4-35B-A3B. It is trending for pushing the frontier of aggressive quantization research on a popular base model. |
| [OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored](https://huggingface.co/OpenUncensored/DeepSeek-V4.1-Flash-1214-Uncensored) | OpenUncensored | 726 | 7,677 | An uncensored transformers/safetensors fork of DeepSeek-V4.1-Flash. It is trending as part of the uncensored-model movement around DeepSeek's latest release. |
| [AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF](https://huggingface.co/AtomicChat/DeepSeek-V4.1-Flash-1214-Uncensored-GSQ-RCO-GGUF) | AtomicChat | 659 | 534,671 | An uncensored, GSQ-quantized GGUF of DeepSeek-V4.1-Flash. It is trending by combining two hot trends: uncensored forks and aggressive quantization. |
| [banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF](https://huggingface.co/banyohavlusu23/Qwen4-35B-A3B-Fable-5-Coding-Distilled-GGUF) | banyohavlusu23 | 578 | 599,064 | A coding-distilled GGUF fine-tune of Qwen4-35B-A3B, distilled from Fable-5. It is trending as a specialized coding variant of the week's hottest base model. |
| [unsloth/DeepSeek-V4.1-Flash-1214-GGUF](https://huggingface.co/unsloth/DeepSeek-V4.1-Flash-1214-GGUF) | unsloth | 540 | 1,618,145 | Unsloth's GGUF quantization of DeepSeek-V4.1-Flash-1214. It is trending for bringing DeepSeek's latest multimodal model to local llama.cpp users. |
| [AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Muse-Glimmer-1.5-30B-Uncensored-GGUF) | AtomicChat | 518 | 648,849 | An uncensored GGUF of Muse-Glimmer-1.5-30B. It is trending as AtomicChat continues to dominate uncensored GGUF conversions across major base models. |
| [unsloth/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF) | unsloth | 473 | 950,703 | Unsloth's GGUF quantization of Muse-Glimmer-1.5-30B. It is trending for enabling local inference of Meta's latest Glimmer release. |
| [unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF](https://huggingface.co/unsloth/NemoChonk-Nano-95B-A7B-Preview-GGUF) | unsloth | 340 | 1,597,000 | Unsloth's GGUF of Mistral's NemoChonk-Nano 95B preview. It is trending for making Mistral's large MoE preview runnable on consumer hardware. |
| [meta-models/Muse-Glimmer-1.5-30B-GGUF](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-GGUF) | meta-models | 273 | 600,942 | Meta's own official GGUF release of Muse-Glimmer-1.5-30B. It is notable for being a first-party GGUF, signaling labs are embracing local inference directly. |
| [LoyalAI/loyal-6gb](https://huggingface.co/LoyalAI/loyal-6gb) | LoyalAI | 631 | 265,439 | A ternary-quantized conversational GGUF model with tool-use support. It is trending for its extreme compression and focus on agentic tool-use at small sizes. |

---

## 3. Ecosystem Signal

The week's ecosystem is unmistakably **Qwen4-centric**: the 35B-A3B MoE base has become the substrate for the majority of top quantizations, uncensored forks, and coding distillations, with `unsloth` and `AtomicChat` acting as the two dominant distribution channels. **Unsloth** continues to be the de facto GGUF pipeline for every major release — Qwen4, DeepSeek-V4.1, Muse-Glimmer, and NemoChonk all have Unsloth GGUFs in the top ranks. A clear **uncensored-model economy** has emerged: `AtomicChat` and `OpenUncensored` variants pull tens of millions of downloads, indicating that unaligned open weights are a major, mainstream demand segment. On the frontier side, Mistral's **NemoChonk** and Meta's **Muse-Glimmer** lines are competing in the mid-to-large MoE space, while NVIDIA's **Nemotron** quietly builds an open-weight presence. Quantization research is advancing beyond simple GGUF — **GSQ/RCO mixed-precision** from ISTA-DASLab and **NVFP4** from NVIDIA signal a shift toward more sophisticated, hardware-aware compression. Meanwhile, **LTX-2.5** proves video generation can rival LLMs for community attention, and Apple's **MLX-native FLiTo** hints at growing platform-specific model distribution.

---

## 4. Worth Exploring

1. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — The week's top-liked model and a rare example of an open video-generation model supporting four modalities (image-to-video, text-to-video, video-to-video, image-text-to-video) in a single release. Worth studying for anyone tracking the open-video frontier, especially given its 3.4M downloads despite being a diffusion model rather than an LLM.

2. **[ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF)** — A research-grade quantization that applies mixed-precision GSQ/RCO to the week's most popular base model. It is the most interesting artifact for anyone studying post-training quantization techniques, since it demonstrates aggressive compression at scale without abandoning the Qwen4 ecosystem.

3. **[apple/FLiTo](https://huggingface.co/apple/FLiTo)** — Despite zero recorded downloads, this image-to-3D Gaussian-splatting model is built natively on Apple's **MLX** framework. It is worth studying as a signal of Apple's intent to build a first-party ML toolchain on Hugging Face, and for its potential to bring 3D generation to Apple Silicon users.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*