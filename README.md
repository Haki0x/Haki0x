<p align="center">
  <img src="assets/banner.png" alt="Haki0x" width="100%">
</p>

# Alfonso Fortunato

**AI Inference Systems · Platform Engineering & DevSecOps** — Lugano, Switzerland (remote EU / UTC+1) · [LinkedIn](https://linkedin.com/in/alfonsofortunato/)

<p align="center">
  <a href="https://huggingface.co/Haki0x"><img src="https://img.shields.io/badge/Hugging%20Face-Models-FFD21E?style=for-the-badge&amp;logo=huggingface&amp;logoColor=white" alt="Hugging Face models"></a>
  <a href="https://ko-fi.com/haki0x"><img src="https://img.shields.io/badge/Ko--fi-Support%20my%20work-FF5E5B?style=for-the-badge&amp;logo=ko-fi&amp;logoColor=white" alt="Support my work on Ko-fi"></a>
  <a href="https://x.com/Haki0x"><img src="https://img.shields.io/badge/X-%40Haki0x-000000?style=for-the-badge&amp;logo=x&amp;logoColor=white" alt="Follow @Haki0x on X"></a>
</p>

<p align="center">
  <a href="https://alfonsofortunato.com/"><img src="https://img.shields.io/badge/Website-alfonsofortunato.com-111111?style=for-the-badge&amp;logo=googlechrome&amp;logoColor=white" alt="Website of Alfonso Fortunato"></a>
  <a href="mailto:fortunato.alfonso@proton.me"><img src="https://img.shields.io/badge/Email-fortunato.alfonso%40proton.me-6D4AFF?style=for-the-badge&amp;logo=protonmail&amp;logoColor=white" alt="Email Alfonso Fortunato"></a>
</p>

---

Core contributor to [**TensorFold**](https://github.com/ashhart/TensorFold) (**[75 merged PRs](https://github.com/ashhart/TensorFold/pulls?q=is%3Apr+is%3Amerged+author%3AHaki0x)** across CUDA, Metal, Vulkan, prompt caching, tokenization, and fail-closed verification) and platform engineer with **6+ years building regulated Kubernetes and OpenShift platforms** (10+ HA clusters, >50% CVE reduction, supply-chain security).

- **Certifications:** CKA · CKAD · KCSA · KCNA · Sysdig Kraken Hunter · Snyk Certified Technical Professional
- **Hardware & Inference:** Native LLM/multimodal serving, quantization (MXFP4/NVFP4/EXL3/GGUF), and deterministic long-horizon benchmarking on NVIDIA Blackwell (`sm_121` DGX Spark) and Apple Silicon
- **Open for work:** AI Infrastructure, Inference Engineering, Platform Engineering, and DevSecOps roles (Switzerland / remote EU) — [get in touch](mailto:fortunato.alfonso@proton.me)

---

## TensorFold Core Contributions — [75 Merged PRs](https://github.com/ashhart/TensorFold/pulls?q=is%3Apr+is%3Amerged+author%3AHaki0x)

Grouped by systems impact in [`ashhart/TensorFold`](https://github.com/ashhart/TensorFold):

- **CUDA, Metal & Vulkan Backends:** Full-EXL3 dense dispatch, exactness gates, and clean-room Engram trellis reader on CUDA ([#5707](https://github.com/ashhart/TensorFold/pull/5707)); Metal FP32-metadata GGUF row projection ([#9950](https://github.com/ashhart/TensorFold/pull/9950)) and shared residency helpers across model families ([#10072](https://github.com/ashhart/TensorFold/pull/10072)); DFlash2 NVFP4 framing ([#4682](https://github.com/ashhart/TensorFold/pull/4682)), TFQ3 aligned dequant ([#5467](https://github.com/ashhart/TensorFold/pull/5467)), GLM warp reductions ([#5694](https://github.com/ashhart/TensorFold/pull/5694)), MSVC CUDA portability ([#7567](https://github.com/ashhart/TensorFold/pull/7567)), RoCE/THP fabric fix ([#2380](https://github.com/ashhart/TensorFold/pull/2380)), and Vulkan API/model admission checks ([#8064](https://github.com/ashhart/TensorFold/pull/8064), [#6325](https://github.com/ashhart/TensorFold/pull/6325)).
- **Prompt Caching, KV Memory & Scheduler:** Keep and reuse prompt-cache states at every message boundary ([#8407](https://github.com/ashhart/TensorFold/pull/8407), [#6879](https://github.com/ashhart/TensorFold/pull/6879)); warm-turn 4096-row prefill alignment ([#2824](https://github.com/ashhart/TensorFold/pull/2824)); Metal prompt-cache reservation under `--parallel auto` ([#7478](https://github.com/ashhart/TensorFold/pull/7478)); paged KV pool switches across Dory, Gemma 4, Spark2.5, Nemotron, and GLM ([#2306](https://github.com/ashhart/TensorFold/pull/2306), [#2177](https://github.com/ashhart/TensorFold/pull/2177)); load-time lane pricing ([#5990](https://github.com/ashhart/TensorFold/pull/5990)); and on-demand model switching via `POST /v1/switch` ([#5743](https://github.com/ashhart/TensorFold/pull/5743)).
- **Tokenization, Multimodal & Serving APIs:** Native SentencePiece Unigram and UMT5 prompt normalization ([#6973](https://github.com/ashhart/TensorFold/pull/6973)); shared FlowMatch/UniPC diffusion schedulers and Diffusers registry ([#7436](https://github.com/ashhart/TensorFold/pull/7436), [#6707](https://github.com/ashhart/TensorFold/pull/6707)); pure-Zig `y4m`/RGB24 video pipeline and `/v1/videos` async job store ([#6872](https://github.com/ashhart/TensorFold/pull/6872), [#6535](https://github.com/ashhart/TensorFold/pull/6535)); CUDA image generation ([#2281](https://github.com/ashhart/TensorFold/pull/2281), [#2253](https://github.com/ashhart/TensorFold/pull/2253)); Parakeet TDT host reference/mel frontend ([#6876](https://github.com/ashhart/TensorFold/pull/6876)); byte-identical vision host speedups ([#6873](https://github.com/ashhart/TensorFold/pull/6873)); and streaming/namespaced tool calls ([#3610](https://github.com/ashhart/TensorFold/pull/3610), [#2050](https://github.com/ashhart/TensorFold/pull/2050), [#2201](https://github.com/ashhart/TensorFold/pull/2201)).
- **Fail-Closed Verification & Observability:** Profile qualification tooling and fail-closed receipt verifier ([#7906](https://github.com/ashhart/TensorFold/pull/7906)); SiOQ v0.9 indexed L0 container reader ([#8404](https://github.com/ashhart/TensorFold/pull/8404)) and shared prepared-pack digest cache ([#8534](https://github.com/ashhart/TensorFold/pull/8534)); bidirectional link fuzzer ([#5932](https://github.com/ashhart/TensorFold/pull/5932)) and ReleaseSafe CI host gates ([#2249](https://github.com/ashhart/TensorFold/pull/2249)); fail-closed admission checks before headers ([#6975](https://github.com/ashhart/TensorFold/pull/6975), [#2585](https://github.com/ashhart/TensorFold/pull/2585), [#2198](https://github.com/ashhart/TensorFold/pull/2198)); and request/reply logging + `tensorfold log` ([#4918](https://github.com/ashhart/TensorFold/pull/4918), [#5246](https://github.com/ashhart/TensorFold/pull/5246)).

---

## Featured Projects

| Project | Description | Stars |
|---------|-------------|:-----:|
| [Qwen4-35B-A3B-FP8-DGX-Spark-TensorFold](https://github.com/Haki0x/Qwen4-35B-A3B-FP8-DGX-Spark-TensorFold) | One-command TensorFold recipe to serve Qwen4-35B-A3B FP8 at 1M context on a single DGX Spark (shell-free Chainguard image) | ★ 19 |
| [Sparkfire](https://github.com/Haki0x/Sparkfire) | Local-first AI workspace for one DGX Spark — OCR, speech, translation, images, video, and chat on your own models | ★ 11 |
| [Qwen3.8-Flash-Next-FP4-Local-DGX-Spark](https://github.com/Haki0x/Qwen3.8-Flash-Next-FP4-Local-DGX-Spark) | One-command vLLM recipe to serve Qwen3.8-Flash-Next FP4 on a single NVIDIA DGX Spark | ★ 9 |
| [devpod-dotfiles-chezmoi](https://github.com/Haki0x/devpod-dotfiles-chezmoi) | Cross-platform Zsh, Tmux, Neovim & Bitwarden dotfiles for workstations, DevPods, and DevContainers | ★ 27 |
| [demo-avellino-linux-day-2024](https://github.com/Haki0x/demo-avellino-linux-day-2024) | Linux Day 2024 talk demo: scanning and patching container image CVEs with Trivy and Copacetic | ★ 6 |


---

## Latest Writing

<!-- BLOG-POST-LIST:START -->
- [Token Burnout](https://alfonsofortunato.com/writing/token-burnout)
- [Fonzie: three weeks of teaching a 4B model when to look things up](https://alfonsofortunato.com/writing/fonzie-teaching-a-4b-model-when-to-look-things-up.html)
- [vLLM vs NVIDIA Flare vs myllmbox vs TensorFold on one DGX Spark: I measured six ways to serve Qwen3.8 Flash Next](https://alfonsofortunato.com/writing/six-ways-to-serve-qwen3-8-flash-next-on-one-dgx-spark.html)
- [One DGX Spark, four ways to serve Qwen3.8-Flash-Next](https://alfonsofortunato.com/writing/one-dgx-spark-four-ways-to-serve-qwen3-8-flash-next.html)
- [Why I'm Betting on Local AI (and How You Can Start)](https://alfonsofortunato.com/writing/why-im-betting-on-local-ai.html)
<!-- BLOG-POST-LIST:END -->
