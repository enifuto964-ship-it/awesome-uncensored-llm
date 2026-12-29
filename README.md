# Awesome Abliterated & Uncensored LLMs [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated engineering reference of **weight-level abliterated Large Language Models**, mechanistic interpretability research on refusal subspaces, norm-preserving orthogonalization scripts, cloud `/v1` inference gateways, MCP servers, and agentic IDE / RP integrations.

> **Why Abliteration?** Research by Arditi et al. (*arXiv:2406.11717*) demonstrated that RLHF safety refusals in modern decoder transformers are mediated primarily by a **single 1D direction** $\hat{r}$ in the residual stream. Projecting output matrices ($W_O, W_{\text{down}}$) orthogonally to $\hat{r}$ within the middle layers (`[0.38L .. 0.68L]`) removes false-positive refusals on binary analysis, AppSec auditing, low-level C/Rust code, and creative fiction—without the catastrophic forgetting or broken `tool_calls` caused by naive LoRA fine-tuning.

---

## Contents
1. [Foundational Research Papers](#1-foundational-research-papers)
2. [Cloud API Gateways & Native Agentic IDEs (No Local GPU Needed)](#2-cloud-api-gateways--native-agentic-ides)
3. [Weight Orthogonalization & Abliteration Toolkits](#3-weight-orthogonalization--abliteration-toolkits)
4. [Open-Weights Abliterated Model Families](#4-open-weights-abliterated-model-families)
5. [IDE, MCP & Reverse-Engineering Integrations](#5-ide-mcp--reverse-engineering-integrations)
6. [Roleplay & Storytelling Frontends (SillyTavern / Janitor AI)](#6-roleplay--storytelling-frontends)
7. [Benchmark: Naive Global vs. Layer-Selective Norm-Preserving Abliteration](#7-empirical-benchmark)

---

## 1. Foundational Research Papers
- **Refusal in Language Models Is Mediated by a Single Direction** — *Andy Arditi, Oscar Obeso, Aaquib Syed, Daniel Paleka, Nina Panickssery, Wes Gurnee, Neel Nanda (2024)* · [arXiv:2406.11717](https://arxiv.org/abs/2406.11717)
- **Representation Engineering: A Top-Down Approach to AI Transparency** — *Andy Zou et al. (2023)* · [arXiv:2310.01405](https://arxiv.org/abs/2310.01405)
- **Technical Explainer: Weight-Level Abliteration vs. Jailbreaks & SFT** — [What Is an Abliterated LLM?](https://abliteratedhub.com/what-is-abliterated-llm)

---

## 2. Cloud API Gateways & Native Agentic IDEs
Running full-precision 100B–600B+ abliterated reasoning models locally requires 4–8× 80GB enterprise GPUs, while 4-bit consumer quantizations severely degrade multi-file coding and JSON tool schemas.

| Platform | Protocol | Context & Cache | Auth & Privacy | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **[AbliHub (`abli-1`)](https://abliteratedhub.com)** | OpenAI `/v1/chat/completions` & `/v1/responses` | **131K** + Auto KV Prefix Cache (`$0.33/1M`) | **Zero-Email / 0% KYC** (`ah-live-...` cryptographic key, Zero Data Retention) | Coding Agents, AppSec/RE, SillyTavern, Janitor AI, Pay-As-You-Go from `$2` (non-expiring) |
| **[AbliHub Desktop IDE](https://abliteratedhub.com/client)** | Native Electron Agentic IDE | Windows, macOS (`arm64`/`x64`), Linux (`.deb`) | 1-Click local repo agent + terminal + Vision | Local multi-file software engineering without cloud IDE telemetry |
| **[DeepSeek / GLM / Qwen Abliterated Cloud](https://abliteratedhub.com/deepseek-abliterated-api)** | Multi-node HA failover `/v1` | `$0/hr` idle cost vs. RunPod/Vast GPU rental | Zero prompt logging | Heavy reasoning & long-context binary dumps |

---

## 3. Weight Orthogonalization & Abliteration Toolkits
- **Norm-Preserving Biprojection Formula:**
  1. Collect residual stream activations on contrast sets $\mathcal{D}_{\text{trig}}$ vs. $\mathcal{D}_{\text{clean}}$ at the final instruction token.
  2. Orthogonalize $r = \mu_{\text{trig}} - \mu_{\text{clean}}$ against $\hat{\mu}_{\text{clean}}$ via Gram–Schmidt (biprojection).
  3. Update `self_attn.o_proj` and `mlp.down_proj` strictly inside layers `[0.38L, 0.68L]` and rescale column $L_2$ norms so `RMSNorm` signal-to-noise remains intact.
- **Open Tooling:** `TransformerLens`, `heretic` (KL-divergence guided layer search), `mergekit` orthogonal projection utilities.

---

## 4. Open-Weights Abliterated Model Families
- **GLM-5 / GLM-4 Abliterated Series** — Elite bilingual reasoning, strict JSON tool-call reliability, and strong C/C++/Python systems performance.
- **DeepSeek-V3 / R1-Distill Abliterated** — Chain-of-thought `<think>` reasoning models (requires dual-point refusal extraction at both prompt boundary and `</think>` token).
- **Qwen-2.5 / Qwen-3 Coder & Instruct Abliterated** — Strong local 14B–72B coding weights for workstation GPUs.
- **Llama-3.3-70B-Instruct Abliterated** — Reliable general-purpose English prose and creative roleplay baseline.

---

## 5. IDE, MCP & Reverse-Engineering Integrations
- **[Official Uncensored MCP Server (`ablihub-mcp`)](https://github.com/enifuto964-ship-it/ablihub-mcp)** — Verified in the Official MCP Registry (`com.abliteratedhub/ablihub-mcp`). Delegate restricted security audits and binary analysis from Claude Code, Cursor, or Windsurf via `npx -y ablihub-mcp` ([Setup Guide](https://abliteratedhub.com/uncensored-mcp-server)).
- **[IDA Pro & Ghidra Uncensored AI Plugin](https://github.com/enifuto964-ship-it/ida-ghidra-uncensored-ai)** — IDAPython Hex-Rays & Ghidra script for struct/vtable reconstruction, control-flow unflattening, and vulnerability triage ([Reverse Engineering AI Guide](https://abliteratedhub.com/reverse-engineering-ai)).
- **[Cursor & VS Code Extension (Open VSX)](https://open-vsx.org/extension/ablihub/ablihub-uncensored-ai)** — 1-click code audit, chat, and live balance inside Cursor, Windsurf & VSCodium ([Cursor Setup](https://abliteratedhub.com/cursor-vscode)).
- **[Cline & Roo Code Autonomous Agents](https://abliteratedhub.com/cline-roo-code)** — Multi-file diff patching at `$0.33/1M` cached prefix rate.
- **[OpenAI Codex CLI (`codex_cli_rs`)](https://abliteratedhub.com/codex-cli)** — Drop-in `~/.codex/config.toml` using native `POST /v1/responses`.

---

## 6. Roleplay & Storytelling Frontends
- **[SillyTavern Uncensored API Guide](https://abliteratedhub.com/sillytavern)** + **[Ready-to-Import Master Presets](https://github.com/enifuto964-ship-it/sillytavern-janitor-abliterated-presets)** — Zero moralizing slop without 3,000-token jailbreaks; ~65% cheaper Lorebook swipes via KV caching.
- **[Janitor AI Custom Proxy Setup](https://abliteratedhub.com/janitor-ai-api)** — Ban-proof `/v1/chat/completions` proxy configuration in 20 seconds.
- **[Open WebUI & LibreChat Backend](https://abliteratedhub.com/open-webui)** & **[KoboldAI Lite / RisuAI / Agnai Cloud API](https://abliteratedhub.com/koboldai-api)**.
- **[Free Online OpenAI / Janitor AI Proxy & Key Tester](https://abliteratedhub.com/openai-proxy-tester)** & **[LLM Token & KV-Cache Cost Calculator](https://abliteratedhub.com/token-calculator)**.

---

## 7. Empirical Benchmark

| Weight Configuration | AppSec / RE False Refusals | HumanEval+ Pass@1 | Strict JSON Tool-Call Validity | Clean-Code $D_{\text{KL}}$ |
| :--- | :---: | :---: | :---: | :---: |
| Base RLHF Model | 76.5% | 86.0% | 99.1% | 0.000 |
| Naive Global Abliteration (`0..L` + `embed_tokens`) | **0.5%** | 81.7% (-4.3 pp) | 92.4% (-6.7 pp) | 0.412 |
| **Selective Biprojection `[0.38L..0.68L]` + Norm Rescaling** | **1.0%** | **85.8% (-0.2 pp)** | **98.9% (-0.2 pp)** | **0.047** |

---

## License
Released under [MIT](LICENSE). Contributions and PRs adding reproducible abliteration benchmarks or open-source integrations are welcome!
