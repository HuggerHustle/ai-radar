# Hugging Face Trending Models Weekly 2026-12-14

> Source: [Hugging Face Hub](https://huggingface.co/) | 30 models | Generated: 2026-12-14 09:27 UTC

---

# 🤗 Hugging Face Trending Models Digest — 2026-12-14

## 1. Today's Highlights

The Hugging Face ecosystem this week is unmistakably dominated by **Qwen4-35B-A3B**, a Mixture-of-Experts multimodal flagship whose original release, GGUF quants, abliterated forks, and third-party fine-tunes occupy **13 of the 30 trending slots**. The single most-liked model is **Lightricks/LTX-2.5** (15,525 likes), a diffusion video model that signals continued appetite for high-fidelity image/text-to-video generation. Community quantization activity is running hotter than ever — `unsloth/Qwen4-35B-A3B-GGUF` alone has pulled **28.4M downloads** in a week, an order of magnitude above any base model. Meanwhile, smaller independent labs (thinkingmachines, weightspacelabs, SteelmanLabs) are carving out niches in looped MoE architectures, embedding foundation models, and GUI/robotics agents. Notably, classic dense 3B–9B instruct models (Nanbeige, Bilge, Ergo) still hold steady, showing that the "small but useful" tier hasn't been abandoned in the MoE era.

---

## 2. Trending Models

### 🧠 Language Models (LLMs, chat models, instruction-tuned)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Nanbeige/Nanbeige4.3-3B](https://huggingface.co/Nanbeige/Nanbeige4.3-3B) | Nanbeige | 1,485 | 10,420 | A compact 3B text-generation LLM positioned as a lightweight generalist. It's trending as a counterpoint to massive MoE releases, appealing to edge and single-GPU deployments. |
| [Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo) | Amazon-FMR | 3,149 | 51,784 | Amazon's conversational text-generation model, tagged for dialogue use cases. Its strong like-to-download ratio suggests growing enterprise interest in Amazon's open-weight LLM line. |
| [BILGEM-AI/Bilge-9B-base](https://huggingface.co/BILGEM-AI/Bilge-9B-base) | BILGEM-AI | 421 | 3,366 | A 9B base model built on the Qwen3 architecture, released by Turkey's BILGEM research institute. It's notable as a sovereign-AI contribution to the open-weight ecosystem. |
| [thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) | thinkingmachines | 4,395 | 468,384 | A conversational MoE model using the novel `inkling2_loop` architecture. Its high like count reflects curiosity about looped/iterative MoE designs as an alternative scaling axis. |
| [weightspacelabs/theta-3B](https://huggingface.co/weightspacelabs/theta-3B) | weightspacelabs | 443 | 4,009 | A 3B "foundation-model" tagged as a model-embedding system in the "other" pipeline category. It's drawing attention from researchers exploring embedding-centric foundation models. |

### 🎨 Multimodal & Generation (image, video, audio, text-to-X)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B) | Qwen | 9,408 | 290,818 | The flagship Qwen4 MoE model handling image-text-to-text under an Apache-2.0 license. It is the week's anchor release, spawning the entire fine-tune/quant ecosystem around it. |
| [ideogram-ai/Ideogram-4.6-dev](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev) | ideogram-ai | 1,035 | 6,432 | A dev preview of Ideogram's 4.6 image-editing and text-to-image model. It's trending for its strong image-to-image editing capabilities in the diffusers ecosystem. |
| [ideogram-ai/Ideogram-4.6-dev-Comfy](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev-Comfy) | ideogram-ai | 840 | 267,159 | The single-file ComfyUI variant of Ideogram 4.6, tailored for node-based workflows. Its 267k downloads dwarf the base release, underscoring ComfyUI's dominance in image-gen distribution. |
| [GensPI/Vidu-S3](https://huggingface.co/GensPI/Vidu-S3) | GensPI | 676 | 0 | An avatar-focused image-to-video model with video-editing and video-to-video tags. Zero recorded downloads alongside 676 likes suggests it's a freshly posted release with strong early interest. |
| [Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5) | Lightricks | 15,525 | 3,179,986 | The week's most-liked model overall: a diffusion video generator supporting image-to-video, text-to-video, and video-to-video. Its 15.5k likes confirm video generation as the highest-engagement modality right now. |
| [ACE-Music/ACE-Music-V1-Flash](https://huggingface.co/ACE-Music/ACE-Music-V1-Flash) | ACE-Music | 645 | 3,428 | A text-to-audio music and song-generation model. It's capturing attention as accessible full-song generation moves from research demos into shippable open weights. |
| [google/magenta-realtime-3](https://huggingface.co/google/magenta-realtime-3) | google | 468 | 14,969 | Google's realtime audio-to-audio model with text-to-audio support, shipped as TFLite. Its arxiv tag and on-device format make it notable for interactive music and audio research. |
| [baidu/Unlimited-SVG](https://huggingface.co/baidu/Unlimited-SVG) | baidu | 3,260 | 40,463 | A DeepSeek-VL-v2-based model for SVG generation and feature extraction from images. It stands out by targeting vector graphics, an underserved output modality in multimodal generation. |
| [facebook/grog3d](https://huggingface.co/facebook/grog3d) | facebook | 293 | 572 | Meta's sparse-view 3D scene reconstruction model for image-to-3D. It represents continued open research investment in 3D generation despite lower download volume. |
| [facebook/universal-brain-base](https://huggingface.co/facebook/universal-brain-base) | facebook | 381 | 35,262 | A base model for brain decoding from EEG and fMRI signals. It's a rare open neuro-AI release and is trending among neuroscience and BCI researchers. |

### 🔧 Specialized Models (code, math, medical, embeddings)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [CohereLabs/cohere-transcribe-2.0](https://huggingface.co/CohereLabs/cohere-transcribe-2.0) | CohereLabs | 987 | 26,424 | Cohere's v2 automatic-speech-recognition model. It's trending as a strong open ASR baseline with enterprise credibility behind it. |
| [CohereLabs/cohere-transcribe-2.0-nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano) | CohereLabs | 536 | 20,163 | The nano variant of Cohere's ASR v2 lineup, optimized for lightweight transcription. Its comparable downloads to the full model show strong demand for efficient ASR. |
| [SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B) | SteelmanLabs | 272 | 944 | A 0.8B robotics/VLA model for computer use, browser use, and GUI agents. It reflects the fast-growing agentic-GUI niche where tiny specialized models can outperform generalist LLMs. |

### 📦 Fine-tunes & Quantizations (community fine-tunes, GGUF, AWQ)

| Model | Author | Likes | Downloads | Summary |
| :--- | :--- | ---: | ---: | :--- |
| [unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF) | unsloth | 3,802 | 28,462,711 | Unsloth's GGUF conversion of Qwen4-35B-A3B. Its staggering 28.4M weekly downloads make it the most-consumed artifact in this entire list, powering nearly all local inference. |
| [ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF](https://huggingface.co/ISTA-DASLab/Qwen4-35B-A3B-GSQ-RCO-GGUF) | ISTA-DASLab | 2,121 | 4,099,129 | A mixed-precision GSQ/RCO quantized GGUF from an academic lab. It's trending among users chasing maximum quality-per-bit for local Qwen4 deployment. |
| [AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF](https://huggingface.co/AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF) | AtomicChat | 3,520 | 10,046,735 | An uncensored GGUF build targeting llama.cpp users. With 10M downloads, it shows uncensored variants are a mainstream, high-volume segment of the quant economy. |
| [SC117/Qwen4-35B-A3B-abliterated-UD-GGUF](https://huggingface.co/SC117/Qwen4-35B-A3B-abliterated-UD-GGUF) | SC117 | 1,169 | 5,609,525 | An abliterated, Unsloth-Dynamic quantized GGUF. It is a top choice for users wanting refusal-free local Qwen4 with aggressive quantization. |
| [sergiogmn/Qwen4-35B-A3B-Cyber-GGUF](https://huggingface.co/sergiogmn/Qwen4-35B-A3B-Cyber-GGUF) | sergiogmn | 495 | 863,786 | A cyber/security-flavored GGUF with imatrix and GSQ quantization. It illustrates how niche domain personas get spun up on top of major base models within days. |
| [strata-engine/Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) | strata-engine | 993 | 1,772,063 | A GGUF fine-tune branded "Strata" for text generation. Its 1.7M downloads show branded third-party fine-tunes can gain real traction fast. |
| [jesdga/Qwen4-35B-A3B-Basalt](https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt) | jesdga | 771 | 3,858,702 | A finetune explicitly derived from the Qwen4 base via declared base_model tags. Nearly 3.9M downloads highlight the pull of derivative fine-tunes. |
| [ukisai/Swift-Qwen4-35B-A3B](https://huggingface.co/ukisai/Swift-Qwen4-35B-A3B) | ukisai | 444 | 2,184 | A safetensors-format finetune of Qwen4-35B-A3B. Its lower download count vs. GGUF peers shows full-precision fine-tunes remain a niche interest. |
| [orcarouter/Qwen4-35B-A3B-abliterated-GGUF](https://huggingface.co/orcarouter/Qwen4-35B-A3B-abliterated-GGUF) | orcarouter | 1,656 | 428,154 | An abliterated GGUF optimized for local llama.cpp use. It competes in the crowded refusal-free Qwen4 segment with a router-branded twist. |
| [nokeepai/Qwen4-35B-A3B-Unbound-GGUF](https://huggingface.co/nokeepai/Qwen4-35B-A3B-Unbound-GGUF) | nokeepai | 510 | 1,042,437 | An "Unbound" abliterated GGUF build for llama.cpp. It confirms that multiple independent labs are profitably serving the uncensored Qwen4 niche. |
| [thinkingmachines/Inkling-2-Mini-Base](https://huggingface.co/thinkingmachines/Inkling-2-Mini-Base) | thinkingmachines | 311 | 3,052 | The base checkpoint behind Inkling-2-Mini, using the inkling2_loop MoE design. It's valuable for researchers studying the looped-MoE architecture from the ground up. |

---

## 3. Ecosystem Signal

This week's data tells a clear story: **one base model can define an entire week's ecosystem**. Qwen4-35B-A3B anchors 13 of 30 trending entries — the original weights, eight plus community fine-tunes/quants, and a spread of abliterated and domain-specialized variants. No proprietary or closed release comes close to this gravitational pull, reinforcing that **open-weight MoE models are now the default substrate for downstream innovation**. Quantization is where the real volume lives: Unsloth's GGUF conversion alone accounts for **28.4M downloads**, an order of magnitude beyond its base model's 290k — a reminder that for most users, "using a model" means "downloading someone's quant."

Two secondary signals stand out. First, **video and audio generation are the highest-engagement frontier**: LTX-2.5 leads all likes (15,525) and Google's Magenta Realtime 3 brings on-device audio-to-audio via TFLite. Second, smaller labs are differentiating through **architectural novelty** (Inkling's looped MoE, theta-3B's embedding foundation) rather than raw scale, suggesting the community is hungry for post-transformer ideas even as MoE consolidates its dominance.

---

## 4. Worth Exploring

1. **[Lightricks/LTX-2.5](https://huggingface.co/Lightricks/LTX-2.5)** — The week's most-liked model and a triple-threat video generator (image-, text-, and video-to-video). With 3.2M downloads in a single week, it's the clearest signal of where high-engagement multimodal work is heading; study it if you care about diffusion video pipelines or the ComfyUI single-file distribution pattern.

2. **[thinkingmachines/Inkling-2-Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini)** — A 4,395-like MoE using the unusual `inkling2_loop` architecture. It's the most interesting *non-Qwen4* release on the board and a great case study for whether iterative/looped MoE can compete with straightforward depth scaling.

3. **[unsloth/Qwen4-35B-A3B-GGUF](https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF)** — Not glamorous, but the single most consequential artifact this week: 28.4M downloads means this is how the vast majority of users actually experience Qwen4. Anyone studying local-inference economics or GGUF tooling should treat it as required reading.

4. **[SteelmanLabs/Dexter-1-0.8B](https://huggingface.co/SteelmanLabs/Dexter-1-0.8B)** — A tiny (0.8B) VLA model for GUI/browser/computer-use agents. Low likes but high strategic relevance: it exemplifies the emerging "small specialized agent" tier that may outrun generalist LLMs in real product deployments.

---
*This digest is auto-generated by [ai-radar](https://github.com/HuggerHustle/ai-radar).*