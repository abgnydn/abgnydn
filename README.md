<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
  <img alt="Ahmet Barış Günaydın — local-first software, browser AI and developer tools. Custom WebGPU systems, careful benchmarks, and tools that keep your work yours." src="assets/hero-light.svg" width="100%">
</picture>

<p align="center">
  <sub><samp>Senior Product Engineer · Previously Founding Engineer at Balance · Independent Researcher · Chiang Mai (UTC+7)</samp></sub>
</p>

<p align="center">
  <a href="https://barisgunaydin.com">barisgunaydin.com</a> &nbsp;·&nbsp;
  <a href="https://github.com/abgnydn?tab=repositories">repositories</a> &nbsp;·&nbsp;
  <a href="https://huggingface.co/abgunaydin">Hugging Face</a> &nbsp;·&nbsp;
  <a href="https://x.com/abgnydn_">X</a> &nbsp;·&nbsp;
  <a href="mailto:hi@barisgunaydin.com">hi@barisgunaydin.com</a>
</p>

---

## ↗ Open-source contributions

- **[google-ai-edge/LiteRT-LM #3775](https://github.com/google-ai-edge/LiteRT-LM/issues/3775)** — <sub><samp>open issue</samp></sub>  
  Profiled Gemma 4 E2B web decode (1,304 dispatches/token) and reported a 4-kernel K-split patch: **56.7 → 70.8 tok/s** measured on M2 Max (same-machine A/B, Chrome 146). Isolated kernel gains were measured separately (Chrome 131 inverts in isolation; in-model 131 untested).
- **[dreamshiftdev/dreamshift #7764](https://github.com/dreamshiftdev/dreamshift/pull/7764)** — <sub><samp>merged PR</samp></sub>  
  Fixed AI cost attribution so ChatGPT Business seats are counted as subscription-priced, not pay-per-token.
- **[dreamshiftdev/dreamshift #8519](https://github.com/dreamshiftdev/dreamshift/pull/8519)** — <sub><samp>merged PR · 27d3253</samp></sub>  
  Fixed single-user Mac “Forget phone” leaving phone pairing and computer login-key data behind on the server; cleanup now runs after Mac confirmation for the selected computer.
- **[huggingface/diffusers.js #13](https://github.com/huggingface/diffusers.js/issues/13)** — <sub><samp>open issue</samp></sub>  
  Reported lazy safetensors/GGUF opens resolving from a warm header cache after caller aborts.
- **[dreamshiftdev/dreamshift #8520](https://github.com/dreamshiftdev/dreamshift/issues/8520)** — <sub><samp>open issue</samp></sub>  
  Reproduced a `claudebin.test.ts` failure when Claude Code is installed globally. Related fix PR: [#8539](https://github.com/dreamshiftdev/dreamshift/pull/8539) by @Harsh99-ops (open, externally authored).

---

## ✦ Selected projects

<sub>Original/owned work.</sub>

### ⚡ [ZeroTVM](https://github.com/abgnydn/zero-tvm)
<sub><samp>browser AI · WebGPU · custom WGSL kernels</samp></sub>

<a href="https://zerotvm.com"><img alt="ZeroTVM live UI showing model picker (no model loaded)" src="assets/zerotvm-model-picker.png" width="520"></a>

Browser LLM inference on custom WGSL kernels — from Phi-3-mini up to a 35B sparse MoE. Same-weight measurements against WebLLM in the same session are recorded in [BENCH.md](https://github.com/abgnydn/zero-tvm/blob/main/BENCH.md) (including withdrawn claims, dated).

[demo](https://zerotvm.com) · [BENCH](https://github.com/abgnydn/zero-tvm/blob/main/BENCH.md) · [DOI](https://doi.org/10.5281/zenodo.20838918)

### 🖋️ [MarkView](https://github.com/abgnydn/markview)
<sub><samp>local-first · editor · desktop + web</samp></sub>

<a href="https://markview.ai"><img alt="MarkView editor UI with a sample local note (markview.ai, no user files)" src="assets/markview-ui.png" width="520"></a>

A local-first Markdown editor that reads like a painting. Write, render, and share on your machine; web app plus desktop builds for macOS, Windows, and Linux.

[demo](https://markview.ai) · [source](https://github.com/abgnydn/markview) · [releases](https://github.com/abgnydn/markview/releases)

### 🔬 [LiteRT Capture](https://github.com/abgnydn/litert-capture)
<sub><samp>GPU profiling · WebGPU · measurement</samp></sub>

Captured Google's LiteRT-LM web engine shaders and measured where decode time goes. A verified isolated matvec tuning improved kernel 0112 in isolated measurements (Apple M2 Max and NVIDIA T4 records); the in-model patch was measured separately. Independently reproduced in isolation only — no full-model endorsement.

- 1,304 dispatches/token profiled (Gemma 4 E2B web bundle)
- 4 matvec kernels = 48.5% of GPU time
- isolated 0112: 1.65× (M2 Max) / 1.58× (T4, f32 transcription)
- in-model patch (4 kernels): 56.7 → 70.8 tok/s, same-machine A/B (M2 Max)

[source](https://github.com/abgnydn/litert-capture) · [kernel demo](https://huggingface.co/spaces/abgunaydin/kernel-0112) · [upstream issue](https://github.com/google-ai-edge/LiteRT-LM/issues/3775)

---

## 🧪 Research & archived work

<sub>Cited work first — released, DOI-archived, and validated against an external reference where stated.</sub>

- **[webgpu-dna](https://github.com/abgnydn/webgpu-dna)** — CNRS/IN2P3 Geant4-DNA Monte Carlo toolkit in a browser. Electron track structure, Karamitros IRT radiolysis, SSB/DSB scoring on a B-DNA fibre grid — validated against a Geant4 11.4.1 ntuple across eight energies, with failed experiments committed beside passing ones.  
  [webgpudna.com](https://webgpudna.com) · [DOI](https://doi.org/10.5281/zenodo.20506339)
- **[webgpu-q](https://github.com/abgnydn/webgpu-q)** — Quantum many-body and chemistry in WebGPU/TypeScript — statevector and MPS, plus HF/UHF, DFT, MP2, CCSD, CCSD(T), EOM-CCSD. Cross-checked against PySCF, ITensor, and brute-force EOM.  
  [live](https://webgpu-q.vercel.app) · [DOI](https://doi.org/10.5281/zenodo.20494382)
- **[neuropulse](https://github.com/abgnydn/neuropulse)** — Visualizes Phi-3-mini intermediate activations read back from WebGPU in the browser. Public source and live demo; see repository for scope and limits.  
  [neuropulse.live](https://neuropulse.live) · [DOI](https://doi.org/10.5281/zenodo.20505470)
- **[webgpu-kernel-fusion](https://github.com/abgnydn/webgpu-kernel-fusion)** — Research line on single-kernel fusion for GPU compute, measured across CUDA, WebGPU, JAX/XLA, and Triton with a CI-gated equivalence check between implementations.  
  [kernelfusion.dev](https://kernelfusion.dev) · [DOI](https://doi.org/10.5281/zenodo.19331833)
- **[iz](https://github.com/abgnydn/iz)** — Per-facility CO₂ benchmark for Turkish CBAM-scope industry. Closed-form physics baseline against the EU CBAM default, validated on EUTL-verified plants under leave-one-plant-out.  
  [DOI](https://doi.org/10.5281/zenodo.20496086)
- **[gpubench](https://github.com/abgnydn/gpubench)** — WebGPU compute benchmarks on visitors' hardware. Six workloads across eight GPU vendors; run table published as a dataset.  
  [gpubench.dev](https://gpubench.dev) · [dataset](https://huggingface.co/datasets/abgunaydin/webgpu-compute-benchmarks)

## 🛠️ Products & experiments

<sub>Shipped on their own cadence, or explicitly experimental.</sub>

- **[nib](https://github.com/abgnydn/nib)** — Local-first grammar and writing assistant for macOS. Native overlay, Harper rules plus a bundled on-device model. ([source](https://github.com/abgnydn/nib))
- **[webgpu-fly](https://github.com/abgnydn/webgpu-fly)** — Realtime LIF simulation of the FlyWire fruit-fly connectome, MANC spine, and a MuJoCo body — 139,255 neurons, ~15M synaptic edges. ([live](https://webgpu-fly.pages.dev))
- **[enter-the-painting](https://huggingface.co/spaces/abgunaydin/enter-the-painting)** — Lifts any image into a 3D Gaussian-splat cloud, fully client-side. ([Space](https://huggingface.co/spaces/abgunaydin/enter-the-painting))
- **[draw-instant](https://github.com/abgnydn/draw-instant)** — Runs Stable Diffusion in the browser; the all-our-kernels path is still being extended to the U-Net. ([source](https://github.com/abgnydn/draw-instant))
- **[fused-lora](https://github.com/abgnydn/fused-lora)** — Fine-tunes BitNet b1.58 in a tab and emits ~4 MB `.flora` adapters. ([fused-lora.pages.dev](https://fused-lora.pages.dev))
- **[wgpu-adas-bench](https://github.com/abgnydn/wgpu-adas-bench)** — Fuses an ADAS sensor-fusion pipeline into one `wgpu-native` dispatch (archived). ([source](https://github.com/abgnydn/wgpu-adas-bench))
- **[dimples](https://github.com/abgnydn/oddball)** — A golf game where you are the ball. ([dimples.pages.dev](https://dimples.pages.dev))

---

## ◌ Reach

- **email** — [hi@barisgunaydin.com](mailto:hi@barisgunaydin.com)
- **site** — [barisgunaydin.com](https://barisgunaydin.com)
- **Hugging Face** — [@abgunaydin](https://huggingface.co/abgunaydin) (models, Spaces, [WebGPU compute benchmark dataset](https://huggingface.co/datasets/abgunaydin/webgpu-compute-benchmarks))
- **X** — [@abgnydn_](https://x.com/abgnydn_)
- **where** — Chiang Mai, Thailand (UTC+7)

<p align="center"><sub>built with care · measured before claimed</sub></p>
