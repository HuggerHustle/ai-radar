# Hugging Face Trending Models Weekly 2026-12-07

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-07 02:26 UTC

---

# 🤗 Hugging Face Trending Models Digest — 2026-12-07

## 1. Today's Highlights

The Qwen4 family is absolutely dominating the Hub this week — the flagship **Qwen/Qwen4-35B-A3B** MoE model holds the top spot with 5,887 likes, and its ecosystem derivatives (quantizations, abliterations, and community fine-tunes) account for roughly a third of the entire trending list. **Lightricks/LTX-2.5** stands out as the week's biggest breakout by far, racking up 14,483 likes and over 3.1M downloads for image-to-video generation. Meanwhile, **Qwen/Qwen3.8-27B** shows that the previous-generation dense line remains enormously popular with 21,082 likes and 4.3M downloads. A strong wave of "uncensored"/"abliterated" community variants and aggressive low-bit quantization experiments (ternary, GSQ-RCO, 2-bit) signals continued demand for locally runnable, unconstrained models.

---

## 2. Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon-FMR | 2,493 | 22,534 | A conversational text-generation model from Amazon-FMR built on the new "ergo" architecture. It's trending as a fresh proprietary-lab entry into the open-weight chat space. |
| [openbmb/MiniCPM5-15B-A2.5B](https://huggingface.co/openbmb/MiniCPM5-15B-A2.5B) | openbmb | 878 | 11,332 | A sparse MoE model (15B total, 2.5B active) from OpenBMB's MiniCPM5 line. Its high efficiency-to-size ratio makes it attractive for edge and cost-sensitive deployments. |
| [black-forest-labs/flung-8b](https://huggingface.co/black-forest-labs/flung-8b) | black-forest-labs | 266 | 1,456 | An 8B "language-flow" model tagged for feature-extraction from Black Forest Labs (best known for image models). It's notable as the lab's first text-centric release. |
| [Qwen/Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B) | Qwen | 21,082 | 4,305,162 | The dense 27B flagship of the Qwen3.8 line, natively multimodal and conversational. It dominates the list by likes and downloads, showing the previous-gen Qwen line retains massive mindshare. |
| [LumineResearch/Lumine2](https://huggingface.co/LumineResearch/Lumine2) | LumineResearch | 466 | 3,086 | A generalist game-agent model built on qwen3_5 that operates via keyboard-and-mouse control. It's trending as an early example of an open embodied/gaming agent. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 5,887 | 102,783 | The flagship Qwen4 MoE multimodal model (35B total, 3B active) for image-text-to-text under Apache-2.0. It tops the entire trending list and is the gravitational center of this week's ecosystem. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,030 | 350,195 | A compact conversational multimodal model using the novel "inkling2_loop" architecture. Strong early traction suggests it's a favored lightweight alternative for vision-language tasks. |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 2,497 | 25,432 | A Baidu model built on deepseek_vl_v2 targeting SVG generation/feature-extraction. It's trending for its unusual focused capability in vector graphics generation. |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 14,483 | 3,151,674 | A diffusion-based video model supporting image-to-video, text-to-video, and video-to-video. With 14K+ likes and 3.1M downloads, it's the week's most explosively adopted release. |
| [Qwen/Qwen4-35B-A3B-FP8](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8) | Qwen | 554 | 62,978 | The official FP8 quantized release of Qwen4-35B-A3B for efficient inference. It's trending as the go-to production-grade variant of the flagship. |
| [google/medgemma-2-26B-A4B-it](https://huggingface.co/google/medgemma-2-26B-A4B-it) | google | 465 | 5,446 | A 26B MoE (4B active) instruction-tuned medical multimodal Gemma variant. It brings Google's medical AI line into the MoE era for clinical image-text tasks. |
| [google/medgemma-2-E4B-it](https://huggingface.co/google/medgemma-2-E4B-it) | google | 324 | 4,575 | A smaller "any-to-any" medical Gemma variant alongside its 26B sibling. Its flexible modality handling makes it notable for medical triage and multimodal Q&A. |
| [kandinskylab/Kandinsky-ImageSR-2.0](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0) | kandinskylab | 1,147 | 10,023 | A diffusers-based image super-resolution model (Kandinsky 2.0 line). It's trending for high-quality upscaling at a time when restoration tooling is in high demand. |
| [PaddlePaddle/PaddleOCR-VL-1.8](https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.8) | PaddlePaddle | 498 | 19,160 | A vision-language OCR model built on ERNIE4.5 within the PaddleOCR ecosystem. It's a strong open alternative for document and scene-text recognition. |
| [OBLITERATUS/Qwen4-35B-A3B-OBLITERATED](https://huggingface.co/OBLITERATUS/Qwen4-35B-A3B-OBLITERATED) | OBLITERATUS | 345 | 88,533 | A community multimodal remix of Qwen4-35B-A3B with safety alignment removed. High download counts show sustained appetite for unrestrained multimodal chat models. |
| [OpenUncensored/Qwen4-35B-A3B-Uncensored](https://huggingface.co/OpenUncensored/Qwen4-35B-A3B-Uncensored) | OpenUncensored | 378 | 4,712 | An uncensored safetensors release of the Qwen4 MoE flagship. It's part of the fast-growing family of community alignment-stripped variants. |

### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [google/cellgemma-e4b](https://huggingface.co/google/cellgemma-e4b) | google | 636 | 14,517 | A biology-oriented text-generation Gemma variant (gemma4_text) aimed at cellular/scientific work. It's notable as a domain-specialized release from Google's Gemma line. |
| [ibm-granite/granite-docling-v2-2b](https://huggingface.co/ibm-granite/granite-docling-v2-2b) | ibm-granite | 693 | 12,872 | IBM's compact 2B document-understanding multimodal model (Granite Docling v2). It's popular for efficient document parsing and layout-aware extraction. |
| [mistralai/Mistral-Multimodal-Embed-1B](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B) | mistralai | 715 | 7,498 | A 1B multimodal embedding model supporting video-text and text-to-video retrieval. It's trending as a rare open multimodal retrieval encoder from Mistral. |
| [poseljacob/Inkling-2-Mini-tweet-v5](https://huggingface.co/poseljacob/Inkling-2-Mini-tweet-v5) | poseljacob | 547 | 0 | A LoRA adapter on Inkling-2-Mini for Twitter-centric AI-detection. Zero downloads but high likes suggest strong community interest in the niche task. |

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 2,143 | 11,246,009 | Unsloth's GGUF quantization of the Qwen4 MoE flagship, optimized for local inference. Its staggering 11.2M downloads make it the single most-downloaded model on this list. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 1,101 | 1,876,298 | An abliterated GGUF build of Qwen4-35B-A3B for llama.cpp users. It combines two of the biggest trends this week: Qwen4 quantizations and uncensored variants. |
| [prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF) | prism-ml | 1,328 | 1,163,594 | A ternary (2-bit) GGUF model for extreme memory efficiency via llama.cpp. It's a leading example of the push toward ultra-low-bit inference. |
| [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | orcarouter | 726 | 228,587 | An abliterated, local-first GGUF of the Qwen4 MoE flagship. It caters to users wanting uncensored local inference with llama.cpp tooling. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 555 | 0 | A research-grade mixed-precision GSQ/RCO quantized GGUF of Qwen4-35B-A3B. Zero downloads but notable likes reflect academic interest in novel quantization schemes. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 250 | 777,324 | An abliterated GGUF of Qwen4-35B-A3B with UD (Unsloth Dynamic) quantization. Its 777K downloads show it's a popular local uncensored option. |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 303 | 593,545 | A GGUF/MoE community build of Qwen4-35B-A3B under the Strata engine. It's a widely downloaded alternative quantization for local MoE inference. |
| [sliderforthewin/Looped-Qwen4-35B-A3B](https://huggingface.co/sliderforthewin/Looped-Qwen4-35B-A3B) | sliderforthewin | 243 | 0 | A looped-transformer/recurrent-depth experiment on the Qwen4 MoE base. Zero downloads but notable as an architectural research curiosity. |
| [alesha-pro/Looped-Qwen3.8-Flash-Next](https://huggingface.co/alesha-pro/Looped-Qwen3.8-Flash-Next) | alesha-pro | 365 | 0 | A looped-transformer variant of Qwen3.8 Flash with vLLM/Strata/CUDA tags. It signals growing experimentation with recurrent-depth architectures. |
| [OpenUncensored/Ergo-Uncensored](https://huggingface.co/OpenUncensored/Ergo-Uncensored) | OpenUncensored | 373 | 3,420 | An uncensored community remix of Amazon-FMR's Ergo chat model. It extends the uncensored-variant trend to a brand-new base architecture. |

---

## 3. Ecosystem Signal

Three dynamics define this week's Hub. First, **Qwen is the ecosystem's center of gravity**: the Qwen4-35B-A3B MoE base, its FP8 sibling, and the Qwen3.8-27B dense line together appear 15+ times across quantizations, abliterations, and community remixes — a level of derivative activity rarely seen around a single base. Second, **open-weight momentum is overwhelming**; almost every entry is openly downloadable, and the few proprietary-lab models (Amazon-FMR, Black Forest Labs, Thinking Machines) are themselves released as open weights. Third, **quantization and alignment-stripping dominate community activity**. Unsloth's GGUF alone hit 11.2M downloads, and "uncensored"/"abliterated" variants span four different bases (Qwen4, Ergo, Inkling). Research into extreme low-bit formats — ternary 2-bit and GSQ/RCO mixed precision — shows the frontier of local inference is shifting from 4-bit toward 2-bit and below.

---

## 4. Worth Exploring

1. **[Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)** — The defining model of the week. A 3B-active MoE that claims flagship-level multimodal performance under Apache-2.0 is a landmark for efficient open models, and understanding it unlocks most of this list's derivatives.

2. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — With 14K likes and 3.1M downloads in a single week, this is the clearest signal of where generative video is heading. Its unified image/text/video-to-video pipeline is worth studying for anyone in media generation.

3. **[prism-ml/Ternary-Bonsai-2.5-27B-GGUF](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)** — A 27B model at 2-bit ternary precision is a genuine technical curiosity. If it holds quality, it points to a future where large models run on consumer hardware — worth benchmarking against 4-bit baselines.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*