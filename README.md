# 1. HARDWARE
- **Processor:** Intel(R) Core(TM) Ultra 9 285HX (2.80 GHz)
- **Installed RAM:** 64.0 GB (63.4 GB usable)
- **Graphics card:** NVIDIA RTX PRO 2000 Blackwell Generation Laptop GPU (8 GB)
- **Graphics card:** Intel(R) Graphics (128 MB)
- **Storage:** 785 GB of 954 GB used
- **System type:** 64-bit operating system, x64-based processor

# 2. MODEL

## MODEL

| Parameter | Type/Value | Rationale |
| :--- | :--- | :--- |
| Build/Format | unsloth/Qwen4-35B-A3B-GGUF | Top local model for Build Contract synthesis and one-shot coding of single-file HTML/JS/CSS apps based on hardware specs. Is a sparse Mixture-of-Experts (MoE) model that activates only 3B parameters per token - can keep its attention layers and KV cache on the 8 GB Blackwell GPU and thus runs relatively fast. Compared to Gemma 4 26B-A4B, more literal and task-focussed on code generation without wandering/looping; fewer active weights per token (A3B vs A4B) and thus faster; higher context ceiling of 1.05M (vs 262K) and better long context cell for code. |
| Quantization | UD-Q4_K_XL | ^ |
| Size | ~35.4 GB | ^ |

## LOAD PARAMETERS

| Parameter | Type/Value | Rationale |
| :--- | :--- | :--- |
| Engine Override | CUDA 12 llama.cpp (Windows) | |
| Context Length | 32768 (Max 65536) | 32K is plenty for a full Build Contract + 1000-line single-file app. Up to 64K can fit comfortably within the 8 GB VRAM as only 10-40 layers use standard KV attention. |
| GPU Offload | 41 (Max) | Keeps attention, shared experts and embeddings (~3.5–4.5 GB) on the faster 8 GB VRAM, while routed experts and the n-gram table sit in the slower 64 GB DDR5 RAM. Partial layer offload bottlenecks prompt ingestion. |
| Max Concurrent Predictions | 1 | Allocates VRAM only for active requests, rather than reserving huge chunks of memory upfront for simultaneous requests that aren’t being run. |
| Offload KV Cache to GPU Memory | ON | |
| Number of layers for which to force MoE layers into CPU | 41 (Max) | Offloads all routed experts to the slower CPU (64 GB RAM), while keeping attention and KV cache on the faster GPU (8 GB VRAM). |
| MoE Expert Cache (MiB) | 1536 (Can test up to 2048) | Uses the spare ~1.5–2 GB of VRAM to cache the hottest experts across all 40 layers. |
| Speculative Decoding | MTP (Multi-Token Prediction) | Built into Qwen4. Gives a ~20–30% speed boost, especially for repetitive HTML/CSS/JS syntax. |
| Max draft tokens | 2 | Caps lookahead guesses at 2 tokens per step - short drafts prevent wasted memory bandwidth on rejected guesses. |
| Min draft tokens | 0 | Skips drafting whenever confidence is low, rather than forcing a bad guess. |
| Draft probability | 0.75 | Only drafts when the MTP head is at least 70–75% confident. |
| Flash Attention | ON | Natively accelerated on a Blackwell GPU. Reduces VRAM overhead and speeds up long-context prompt processing. |
| K Cache Quantization Type | Q8_0 | Halves KV cache size with negligible quality loss. Avoid Q4_0 for coding as it degrades attention precision over long HTML/JS files, causing mismatched #ids or missed contract rules. |
| V Cache Quantization Type | Q8_0 | ^ |

## INFERENCE PARAMETERS

| Parameter | Type/Value | Rationale |
| :--- | :--- | :--- |
| Enable Thinking | ON | To verify every F# requirement, DOM #id and edge case from the Build Contract before outputting code. |
| Temperature | 1 (Default) | Qwen4's thinking mode is calibrated for a temperature of 1.0. Dropping it near 0.0–0.2 causes thinking models to stall or loop. Nudge to 0.6–0.7 only if code drifts. |
| Top K Sampling | 20 (Default) | Prunes low-probability syntax errors without choking reasoning diversity. |
| Repeat Penalty | 1 (Disabled) | If above 1.0, actively breaks HTML closing tags, repeated CSS rules and JS boilerplate. |
| Presence Penalty | 0 (Disabled) | Keeping it off in Thinking mode avoids disrupting structured code. |
| Top P Sampling | 0.95 (Default) | Matches Qwen4's official calibration. |
| Min P Sampling | 0 (Disabled) | Official default for 4-bit+ quants (Q4). 0.01 is only needed on 1–2 bit quants (Q1-2). |

**Press Ctrl + Shift + H in LM Studio to verify that the RTX PRO 2000 Blackwell GPU is enabled. If LM Studio ignores it, go to Windows Settings → System → Display → Graphics, add LM Studio and set it to High Performance.*

## CODE AREA | WEBDEV RANKING (DEC 2026)

| Category | Qwen4-35B-A3B | Gemma 4 26B-A4B | What It Means for Canvas-Style Interactives |
| :--- | :--- | :--- | :--- |
| Overall WebDev | 1,564 (#64 of 173) | 1,358 (#138 of 172) | A ~206-point Elo gap translates to Qwen4 winning roughly 3 out of 4 blind UI/app battles. |
| Frontend | 1,581 (#63) | #140 | Much stronger visual hierarchy, spacing and interactive polish out of the box. |
| HTML | 1,565 (#59) | #139 | Fewer broken tags, cleaner single-file structure and more reliable DOM wiring. |
| Simulations | 1,581 (#64) | #145 | Huge gap for Canvas/SVG physics, animations and reactive state loops. |
| Gaming / 3D | #57 Gaming / #58 3D | #140 Gaming | Qwen4 was explicitly post-trained for visual/creative coding (frontend, 3D, games). |
| Reference-Based Design | 1,588 (#61) | 1,359 (#137) | Better at matching a strict layout spec or translating a UI screenshot into code. |

# 3. INFERENCE ENGINE

**LM Studio** – From [https://lmstudio.ai/download](https://lmstudio.ai/download) | Windows installer (x86)
- Developer Mode: **OFF**
- Start Local LLM Service on Login: **OFF**

## Under Model Server > Local Server > Server Settings:
- **Server Port:** `1234` (Default)
- **Serve on Local Network:** **OFF** *(Restricts my LM Studio server to local programs on my PC – like Open WebUI, keeping it completely invisible to other devices on the same Wi-Fi network so that strangers can't hijack my GPU.)*
- **Allow per-request MCPs:** **OFF**
- **Allow calling servers from mcp.json:** **OFF**
  *(Ensures no client or script talking to LM Studio's local server can trigger MCP tool integrations.)*
- **Enable CORS:** **OFF** *(Blocks random websites from secretly sending requests to `http://127.0.0.1:1234` in the background.)*
- **Just-in-Time Model Loading:** **ON** *(So that Open WebUI's model dropdown can automatically load whichever model is selected without having to manual swap them in LM Studio first.)*
- **Only Keep Last JIT Loaded Model:** **ON** *(Unloads previous model so that at most 1 model is loaded via JIT at any given time and multiple models don’t compete for the 6 GB VRAM.)*
