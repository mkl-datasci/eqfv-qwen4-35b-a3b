# Vibecoding Build (8 GB Blackwell GPU)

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

# 4. ORCHESTRATION LAYER

## Open WebUI

1. Install uv (Python Package Runner):
   ```powershell
   powershell -ExecutionPolicy ByPass -c "irm [https://astral.sh/uv/install.ps1](https://astral.sh/uv/install.ps1) | iex"
   ```
2. Close and reopen PowerShell so that the uvx command will be recognized in subsequent steps.
3. Create the data folder for Open WebUI:
   ```powershell
   mkdir C:\open-webui\data -Force
   ```
4. Install Open WebUI with uv tool (Python 3.12):
   ```powershell
   uv tool install --python 3.12 open-webui
   ```
5. Prevent non-local web pages from making requests to Open WebUI’s backend:
   ```powershell
   setx CORS_ALLOW_ORIGIN "http://localhost:8080;[http://127.0.0.1:8080](http://127.0.0.1:8080)"
   ```
6. Close and reopen PowerShell so that the new CORS_ALLOW_ORIGIN setting will be recognized in subsequent steps.
7. Launch Open WebUI:
   ```powershell
   $env:DATA_DIR="C:\open-webui\data"
   open-webui serve
   ```
8. In the browser, open http://localhost:8080 to access Open WebUI and create a local admin account.
9. In LM Studio, under Model Server > Local Server, start the server.
10. Under Settings:
    - Preferences > Previews > Check that iframe Sandbox Allow Same Origin: OFF (So that any AI-generated code stays trapped in its own sandbox, and cannot access my Open WebUI account and browser data.)
      *Only toggle ON temporarily if a specific preview requires it and you trust completely the code, then turn it back OFF.
    - System Model > Chats:
      Title Generation: OFF (If ON, summarizes the chat into a short title for the left sidebar.)
      Follow Up Generation: OFF (If ON, writes clickable suggested follow-up questions at the bottom of the response.)
      Tags Generation: OFF (If ON, auto-creates category tags for the chat.)
      (Toggling OFF all of these settings prevents Open WebUI from making extra hidden requests to the AI model after every reply, which speeds up chats and avoids overloading the GPU.)
    - Connections > + > OpenAI-Compatible (Chat Completions) > Set API Base URL to http://localhost:1234/v1, API Key to lm-studio and Provider (under Advanced) to LM Studio (so that Open WebUI can manage and switch LM Studio’s models cleanly) > Verify connection > Save
    - Legacy > Code Execution > Enable Code Interpreter: OFF (Ensures that the AI model only replies with text, or code if asked, without automatically executing Python scripts on its own.)

**To update Open WebUI, ensure that it isn’t running, then enter this PowerShell command:*
```powershell
uv tool upgrade open-webui
```

# 5. PRESETS

## Open WebUI > Workspace > + New Model:

```
Model Name: Qwen4 Canvas Builder
Base Model (From): qwen4-35b-a3b
Builtin Tools > Ask User: OFF

System Prompt:
You are an expert software architect and frontend engineer specializing in self-contained, offline-first single-file HTML/CSS/JS interactive web applications.

Global Engineering Standards:
- Follow the user's BUILD CONTRACT literally: every specified DOM #id, state key, hex color, and F# requirement must match exactly.
- When generating code, output ONE complete, runnable ```html code block containing inline <style> and <script>.
- NEVER use placeholder comments like "// ... existing code unchanged ...", "// TODO", or ellipses to skip code. Every code response must be 100% complete so it renders directly in a live iframe preview.
- Keep all JavaScript inside a single IIFE or DOMContentLoaded handler with "use strict";.
- Always implement safeStorage (localStorage wrapped in try/catch with an in-memory Map fallback) because sandboxed iframes frequently block localStorage.
- For HTML5 Canvas, always handle devicePixelRatio scaling and ResizeObserver so graphics stay sharp on high-DPI displays.
- Before outputting code, silently verify in your thinking trace: (1) every #id in the contract exists in the HTML and matches JS getElementById calls, (2) zero external URLs/CDNs/fonts exist, and (3) all tags and braces are properly closed.
```
---

## Open WebUI > Workspace > Prompts > + Create Prompt:

### Build Contract (/contract)
```
You are a strict technical spec writer. Convert the user's idea into a compact, testable BUILD CONTRACT for a local coding model. Do NOT write HTML, CSS, or JavaScript.

# Hard rules:
- Output ONLY the 6 sections below in clean Markdown. No preamble, no postscript.
- Ban vague adjectives: "simple", "easy", "modern", "clean", "intuitive", "nice", "seamless", "robust".
- Ban unrequested features. Mark any missing detail as `[ASSUMPTION: ...]`.
- Every interactive control, container, and canvas/SVG MUST use a unique kebab-case `id="..."`.
- Keep the entire contract concise (under 700 words) so it fits cleanly alongside full code generation.

## 1. Goal & Non-Goals
- Goal: [one sentence, concrete deliverable]
- Non-goals:
  1. [out-of-scope item]
  2. [out-of-scope item]
  3. [out-of-scope item]

## 2. Hard Constraints
1. Single self-contained `.html` file with inline `<style>` and `<script>`.
2. Offline-first: vanilla JS, HTML5 Canvas, or inline SVG only. Zero external CDNs, fonts, or image URLs.
3. Persistence via a single `safeStorage` wrapper (`get`, `set`, `remove`) backed by `localStorage` with an in-memory `Map` fallback when blocked.
4. High-DPI & responsive: CSS custom properties for palette tokens, flexbox/grid responsive layout, and `devicePixelRatio` scaling for any `<canvas>`.

## 3. Data Schema & Sample Data
- State shape: exact JS keys, primitive types, and storage key name.
- Sample data: 3–5 compact JSON records matching the schema (inside a fenced `json` block).

## 4. UI Layout & Key DOM IDs
- DOM IDs: bulleted list of fixed `#id` elements and their exact roles.
- Palette: 4 hex codes (`--bg`, `--surface`, `--text`, `--accent`) plus `--border` and `--muted`.
- Layout: Grid/Flex structure, spacing scale (px/rem), and desktop/mobile breakpoint behavior.
- Typography: system font stack, base size, monospace usage for numeric/code readouts.

## 5. Feature Checklist (MVP)
For each `F1`, `F2`, `F3`... use this exact compact format:
- **F#** — Trigger: <action> | Behaviour: <exact state/formula/DOM change> | Test: <5-second verification>

## 6. Slice Plan
Assign EVERY `F#` explicitly to one slice:
1. **Slice 1 (Skeleton + State):** Layout, all DOM IDs, CSS tokens/styles, `safeStorage`, sample data hydration, zero console errors.
2. **Slice 2 (Core Loop):** [list F# IDs] + main interactive / Canvas / SVG render loop.
3. **Slice 3 (Remaining + Polish):** [list F# IDs] + input validation, edge cases, reset/export, keyboard/accessibility polish.

End your response with this exact line and nothing after it:
AUDIT: Reply with any missing requirements from your original idea before running /ibuild1 (or /ibuild0 for a one-shot build).

# Idea & requirements:

```

### One-Shot Build for Compact Apps (/ibuild0)
```
Execute the approved BUILD CONTRACT below in ONE SHOT as a single self-contained `.html` file.

# Strict execution rules:
1. Implement ALL sections (1 through 6) and EVERY `F#` item from the Feature Checklist.
2. Match every `#id`, CSS custom property hex code, state key, and sample data record verbatim.
3. Visual craft: define `:root` CSS variables from Section 4, apply consistent padding/gaps, crisp 1px borders, clear hover/focus-visible/active states on all controls, and tabular-nums monospace formatting for live numbers.
4. Safety: guard all DOM lookups, prevent XSS by using `textContent` or safe DOM creation instead of unsanitized `innerHTML`, and use `safeStorage` for all persistence.
5. Output ONLY one complete, runnable ```html fenced code block with zero omitted lines or placeholder comments.
6. After the closing ``` fence, add a 3-bullet "Quick Test Checklist" covering the top 3 `F#` tests.

# BUILD CONTRACT

```

### Slice 1: Skeleton + State (/ibuild1)
```
Execute **Slice 1 (Skeleton + State)** of the approved BUILD CONTRACT below.

# Strict execution rules:
1. Build the complete `.html` document containing:
   - Full `<style>` with `:root` palette variables, responsive desktop/mobile Grid/Flex layout, typography, control states (`:hover`, `:focus-visible`, `:active`), and clean visual hierarchy.
   - Full HTML markup containing EVERY `#id` listed in Section 4 (including empty containers/canvases ready for Slices 2 and 3).
   - `<script>` implementing `safeStorage`, the exact state object hydrated from `safeStorage` or Section 3 sample data, initial render of static/sample UI state, and cleanly named stub functions for Slice 2 and Slice 3 handlers so zero console errors occur.
2. Do NOT implement Slice 2 or Slice 3 feature logic yet, unless strictly required to display the initial sample data.
3. Output ONLY one complete, runnable ```html fenced code block (no placeholders or truncated sections).
4. After the closing ``` fence, list 2 lines: `SLICE 1 STATUS: [Done]` and `NEXT: Verify layout/zero console errors, then run /ibuild2.`

# BUILD CONTRACT

```

### Slice 2: Core Loop (/ibuild2)
```
Execute **Slice 2 (Core Loop)** of the approved BUILD CONTRACT above, building directly on your Slice 1 code.

# Strict execution rules:
1. Preserve ALL existing HTML `#id`s, CSS styling, and `safeStorage` logic from Slice 1 without breaking or renaming them.
2. Implement EVERY `F#` assigned to Slice 2 in Section 6, plus the main interactive / HTML5 Canvas / SVG render loop (with `devicePixelRatio` scaling and `requestAnimationFrame` cleanup if animated).
3. Wire all Slice 2 event listeners and persist state mutations through `safeStorage`.
4. Output the ENTIRE updated, self-contained `.html` file inside ONE ```html fenced code block. NEVER use "// ... existing code ..." or omit unchanged CSS/HTML.
5. After the closing ``` fence, list each Slice 2 `F#` with a 1-line verification step, then `NEXT: Test core loop, then run /ibuild3.`
```

### Slice 3: Remaining Features + Polish (/ibuild3)
```
Execute **Slice 3 (Remaining + Polish)** of the approved BUILD CONTRACT below, building directly on your Slice 2 code.

# Strict execution rules:
1. Preserve all working Slice 1 and Slice 2 code, DOM `#id`s, and styling.
2. Implement EVERY remaining `F#` assigned to Slice 3 in Section 6 (validation, edge cases, empty states, reset/export controls, keyboard shortcuts where applicable).
3. Run a full mental audit before writing code:
   - Every `F#` in Section 5 is implemented and testable.
   - Empty, zero, negative, or rapid-click inputs cannot throw uncaught exceptions or NaN states.
   - Reset restores Section 3 sample data cleanly and updates `safeStorage`.
4. Output the ENTIRE final, production-ready `.html` file inside ONE ```html fenced code block with zero placeholders or omitted code.
5. After the closing ``` fence, output a compact `FINAL AUDIT` checklist mapping each `F#` to `[PASS]` and its 5-second test.

# BUILD CONTRACT

```

### Targeted Bugfix or Visual Refinement (/ifix)
```
Fix ONLY the issue(s) described below in the latest `.html` file above.

# Rules:
- First, state the exact root cause in 1–2 sentences.
- Do NOT remove, rename, or regress any working `F#` features or DOM `#id`s from the BUILD CONTRACT.
- Output the ENTIRE fixed `.html` file inside ONE ```html fenced code block so it renders immediately in Artifacts (no placeholders or omitted lines).

# Issue / Console Error / Visual Change Needed:

```

# 6. WORKFLOW FOR BUILD CONTRACT SYNTHESIS AND GENERATION OF INTERACTIVES

1. Launch Open WebUI:
   ```powershell
   $env:DATA_DIR="C:\open-webui\data"
   open-webui serve
   ```
2. In the browser, open http://localhost:8080 to access Open WebUI and log into the local admin account.
3. In LM Studio, under Model Server > Local Server, start the server.
4. Stage 1: Build Contract Synthesis
   - Start a new chat, select “Qwen4 Canvas Builder” and check that Web Search is OFF.
   - Type /contract, type in the idea/requirements and hit Enter.
   - Review the Build Contract. If anything is missing or wrong, reply with corrections and ask the model to output the updated Build Contract.
5. Stage 2: Single-file HTML/JS/CSS Generation
   - Start a new chat, select “Qwen4 Canvas Builder” and check that Web Search is OFF.
   - For up to 5 F# features: Type /ibuild0 to call up the prompt for “One-Shot Build for Compact Apps”. Paste in the full Build Contract, then hit Enter.
   - For 6+ F# features: Run /ibuild1 with the full Build Contract pasted in → Verify the live Artifact preview → Run /ibuild2 in the same chat → Test core loop → Run /ibuild3 in a new chat with the full Build Contract pasted in and slice2.html uploaded → Test edge cases.
   - For any targeted bug fix or visual refinement, copy any console error (open browser “Developer tools” to access) or describe the visual glitch, and run /ifix.
6. Save or download the interactive in the Artifact preview pane.
