<div align="center">

# Project Earthos · Synapse
### earthoslab | Continuous Causal Intelligence

**The Continuous Causal Computing Substrate for Autonomous Edge Intelligence**

[![Website](https://img.shields.io/badge/Website-earthoslab.com-0284c7?style=for-the-badge)](https://earthoslab.com)
[![Careers](https://img.shields.io/badge/Careers-Open_Applications-0284c7?style=for-the-badge)](https://earthoslab.com/careers)
[![Release](https://img.shields.io/badge/Release-6.0%20(Dec%202026)-0f172a?style=for-the-badge)](releases/release_6.0_embodied_intelligence/)
[![Paper](https://img.shields.io/badge/White_Paper-PDF-dc2626?style=for-the-badge)](releases/release_6.0_embodied_intelligence/PUBLIC_RELEASE_6_ANNOUNCEMENT.pdf)
[![Architecture](https://img.shields.io/badge/Architecture-Proprietary%20IP-f59e0b?style=for-the-badge)](#proprietary-technology--ip-notice)

<br/>

**Founder & Lead Architect:** Roshan Kumar Gupta  
**Laboratory:** `earthoslab` · **Contact:** [`roshan@earthoslab.com`](mailto:roshan@earthoslab.com)  
**Website:** [earthoslab.com](https://earthoslab.com)

</div>

---

## Executive Overview: Beyond Static Transformers

Modern artificial intelligence relies almost exclusively on monolithic Large Language Models (LLMs). While exceptional at natural language fluency and code generation, transformer self-attention encounters severe physical and architectural boundaries when deployed in autonomous, real-time, or edge environments:

* **Stateless Context Amnesia:** Transformers are episodic. They cannot maintain continuous lifelong memory without re-processing thousands of past tokens on every single query.
* **The Hardware & Energy Wall:** Dense full-attention scales quadratically. Pushing a leading 8B transformer across 100,000 words on a local GPU pins board power at 302 Watts, saturates 16 GB of VRAM (99.2%), and surges query latencies to over 2.5 minutes while accuracy collapses.
* **Stochastic Hallucination:** Optimizing next-token probabilities generates fluent syntax but lacks ground-truth causal invariants, leading to uncalibrated fabrications on unfamiliar domains.

### The Solution: The "Brain & The Mouth" Architecture

**earthoslab** develops **Synapse**, an autonomous, non-neural continuous cognitive substrate engineered from first principles:

| Capability Dimension | Monolithic LLMs (The "Mouth") | **Synapse (The "Brain")** |
| :--- | :--- | :--- |
| **Primary Role** | Language realization & code compilation | **Continuous causal reasoning & lifelong memory** |
| **Memory Persistence** | Stateless (Requires re-sending past context) | **Native lifelong persistence (0 past tokens re-sent)** |
| **Operational Hardware** | Massive GPU VRAM (16 GB - 80 GB+) | **Host CPU (0 MB VRAM) or Certified GPU (<6 GB VRAM @ 16k states)** |
| **Memory Footprint** | Bloats linearly with conversation history | **Flat predictable footprint (~1.1–1.9 GB RSS CPU)** |
| **Causal Grounding** | Probabilistic next-token sampling | **Deterministic causal graph proofs** |
| **Unfamiliar Queries** | High risk of stochastic hallucination | **0.0% false-positive rate (Epistemic abstention)** |
| **Edge Deployment** | Multi-hundred watt thermal limit | **Native edge execution on commodity hardware** |

> **The Sovereign Deployment Rule:** Use an LLM as the *mouth* to translate natural human dialogue into structured concepts; deploy **Synapse** as the *brain* to manage persistent world state, lifelong memory, and deterministic safety invariants locally.

---

## Proprietary Technology & IP Notice

> **Commercial Intellectual Property Policy:**  
> The core operational substrate, proprietary algorithms, and implementation source code of Synapse are **closed-source intellectual property of earthoslab**. 
> 
> As earthoslab operates as a commercial deep-tech startup, internal execution mechanics and state representations remain strictly proprietary. This public repository serves exclusively as the official archive for **executive release announcements, technical white papers, and empirical benchmark datasets**. All quantitative scorecards, model outputs, query latencies, and device telemetry logs are published in full for transparent third-party auditing and empirical validation.

---

## Empirical Release Catalog

### 🧠 [Release 6.0 (December 21, 2026) — Embodied Continual Learning, Online Sensory Compression, and Learning Without Pretraining](./releases/release_6.0_embodied_intelligence/)
* **Technical Report:** [`PUBLIC_RELEASE_6_ANNOUNCEMENT.pdf`](./releases/release_6.0_embodied_intelligence/PUBLIC_RELEASE_6_ANNOUNCEMENT.pdf) *(embedded with all `28` CSV/JSON/manifest files and full in-document SHA-256 digests)*
* **Markdown Report:** [`PUBLIC_RELEASE_6_ANNOUNCEMENT.md`](./releases/release_6.0_embodied_intelligence/PUBLIC_RELEASE_6_ANNOUNCEMENT.md) · **Scorecard:** [`MASTER_RELEASE_6_SCORECARD.md`](./releases/release_6.0_embodied_intelligence/MASTER_RELEASE_6_SCORECARD.md) · **Claims Ledger:** [`claims_ledger.csv`](./releases/release_6.0_embodied_intelligence/benchmark_data/claims_ledger.csv)
* **Verification Ledger:** [`checksums.sha256`](./releases/release_6.0_embodied_intelligence/checksums.sha256) (strict LF line endings via `.gitattributes`, `0` IP leaks, `672` core files / `0` AST violations)
* **Summary (`5` Blind SHA-256 Seeds):**
  - **Cross-Session Continual Memory (`1,000` facts / `200` revisions):** `100.0%` base recall and `100.0%` revision override after OS subprocess restart (`0.0035 ms/query` warm latency, `1,608.058 ms` cold subprocess load, `0.116 MB` on disk; BM25 RAG + `llama3.1:8b` matched `100%` at `337.7 ms/query` and `4,900 MB`; context-stuffed `1B/8B/14B` models dropped to `0%` base recall on early facts at `1,000` facts).
  - **Online Sensory Compression:** Compressed `3.17 GiB` per seed (`3,245.03 MB` mean) into `14.44 MB` persistent checkpoint (`224.8x` mean per-seed ratio; `15.8449 GiB -> 72.22 MB` cumulative over `5` seeds) across `50` waking-and-sleep cycles, retaining `100.0%` of early skills (vs. `75.0%` sleep-deprived and `0.0%` white-noise control) with `0.0` save/load difference.
  - **Language Without Pretraining:** Reached `2.4101 BPC` on `1,000,013` unsegmented `BabyLM` UTF-8 characters (`0` 8-gram overlap), outperforming matched Witten–Bell Char-Unigram (`4.2097`), Char-Bigram (`3.3047`), and Char-Trigram (`2.5184`); reached `97.0%` 4-argument `SOV/VSO` generalization (`p = 1.26e-29`).
  - **Embodied Tasks, Ablations & Hardware:** `100%` closed-loop `45°` & `90°` force-field recovery (`5/5` seeds vs. `0.10%–0.35%` frozen), `91.42%` standalone self-echo suppression (`90.95%` in 8-factor lesion), noisy-speech restoration to `-5 dB` (`p=0.0001`), `100%` occluded object recall (`100` trials, `p=0.0001`), `8/8` ablations significant (`trial p_adj = 0.0008`, `5/5` seeds `p_seed = 0.03125`), `720p` CUDA at `20.6 ms` (`48.5 FPS`, `<= 2.2e-16` parity), and `12,439 queries/Joule` (`12,438.57 Q/J`).

---

### ⚡ [Release 5.0 (December 2026) — GPU-Native Scaling, Stateful Cognition & Multi-Tenant Isolation](./releases/release_5.0_gpu_native/)
* **Technical White Paper:** [`PUBLIC_RELEASE_5_ANNOUNCEMENT.pdf`](./releases/release_5.0_gpu_native/PUBLIC_RELEASE_5_ANNOUNCEMENT.pdf) *(Official 12-page formal paper with all 10 canonical CSV/JSON datasets embedded)*
* **Executive Summary:** [`PUBLIC_RELEASE_5_ANNOUNCEMENT.md`](./releases/release_5.0_gpu_native/PUBLIC_RELEASE_5_ANNOUNCEMENT.md) · **Master Scorecard:** [`MASTER_RELEASE_5_SCORECARD.md`](./releases/release_5.0_gpu_native/MASTER_RELEASE_5_SCORECARD.md)
* **Empirical Datasets (`releases/release_5.0_gpu_native/`):**
  - Releases 1.0–4.0 CPU vs. NVIDIA RTX 5070 Ti GPU cross-substrate ledgers (`release1`–`release4`).
  - `98,304,000`-transition GPU streaming & telemetry scorecard (`release5_multi_billion_benchmark_scorecard.csv`).
  - End-to-end cognitive, parity, multi-tenant isolation, 100k-word Part C + Condition C revision, 7-condition Part D adversarial stress, and Part A spot baselines (`CLADDER-50` & `BABILong-25`) under `benchmark_data/`.
  - Cryptographic checksum ledger: [`checksums.sha256`](./releases/release_5.0_gpu_native/checksums.sha256).
* **Key Findings:**
  - **84.5x Sequential-to-Batch Scaling (`2.19x` Matched-Batch HW) & `3.96M` trans/s Streaming:** Full un-extrapolated `100,000`-word ingestion dropped from `2,038.93 ms` (CPU sequential) and `52.86 ms` (CPU batched) to **`24.13 ms` (GPU, `4.14M tok/s`)**; `98.3M` Wikipedia + domain transitions across `1,000` unclamped tokens (`16,000` states) streamed in **`24.81s`** at **`3,962,437 trans/s`**, **`45.0W` mean `pynvml` board power (`87,976 trans/J`)**, **`5,940.93 MB`** peak VRAM (**`100.00%`** surprise reduction, **`99.68%`** sparsity).
  - **100.00% Distillation Parity & Multi-Tenant Service Isolation:** Verified **`4.44e-16` max float64 delta**, **`100.00%` (`443/443`)** Release 1 CPU-GPU exact agreement, **`16.97x` real counterfactual speedup** (`6.93 ms` vs `117.62 ms` 10k-path CPU Monte Carlo; bridge `6.03 ms`), `0` cross-leaks across `10` concurrent HTTP tenants, and `653` files / `0` AST crutch violations.
  - **Cognitive & Baseline Gains:** **`100.0%` (`25/25`) BABILong-25 (`1k–4k` full distractor contexts)**, **`66.0%` (`33/50`) CLADDER-50** (zero-LLM non-neural inference), **`100.0%` (`20/20` recall + `2/2` live revision)** across `100,005` PG-19 words, and **`7/7 PASS`** on Part D boundary conditions with zero sequential carryover.

---

### 🧠 [Release 4.0 (November 2026) — Where Attention Ends: Physical Limits of Transformers & The Continuous Substrate](./releases/release_4.0_nov_2026/)
* **Technical White Paper:** [`PUBLIC_RELEASE_4_ANNOUNCEMENT.pdf`](./releases/release_4.0_nov_2026/PUBLIC_RELEASE_4_ANNOUNCEMENT.pdf) *(Official 9-page formal paper with 8 canonical CSV datasets embedded)*
* **Executive Summary:** [`PUBLIC_RELEASE_4_ANNOUNCEMENT.md`](./releases/release_4.0_nov_2026/PUBLIC_RELEASE_4_ANNOUNCEMENT.md)
* **Empirical Datasets (`releases/release_4.0_nov_2026/benchmark_data/`):**
  - Standard academic baselines across 450 traces (CLADDER, BABILong, AI2 ARC-Science, OpenAI HumanEval).
  - 100,000-word context scaling telemetry on NVIDIA RTX 5070 Ti (latency, VRAM, and power draw).
  - 100,005-word lifelong persistence and online rule revision scorecard.
  - Architectural stress battery scorecard mapping edge-case failure boundaries.
  - Cryptographic checksum ledger: [`checksums.sha256`](./releases/release_4.0_nov_2026/benchmark_data/checksums.sha256).
* **Key Findings:**
  - **Hardware Wall:** Naive dense attention on an RTX 5070 Ti consumes 15,943 MB VRAM (99.2%), pulls 302.1W power, surges to 155s latency, and collapses to 0.0% accuracy at 100k words.
  - **Zero-Stutter Persistence:** Synapse recalled 100% of causal probes in **5.29 ms** on CPU with **zero past prompt history re-sent** after ingesting 100,005 continuous words. Stateless LLMs suffered near-total amnesia (15.0% score via guessing).
  - **Epistemic Abstention:** Achieved **0.0% false-positive assertions** on unfamiliar causal DAGs.

---

### 🚀 [Release 3.0 (November 2026) — Autonomous Cognitive Organism Evaluation](./releases/release_3.0_nov_2026/)
* **Technical White Paper:** [`PUBLIC_RELEASE_3_ANNOUNCEMENT.pdf`](./releases/release_3.0_nov_2026/PUBLIC_RELEASE_3_ANNOUNCEMENT.pdf)
* **Executive Summary:** [`PUBLIC_RELEASE_3_ANNOUNCEMENT.md`](./releases/release_3.0_nov_2026/PUBLIC_RELEASE_3_ANNOUNCEMENT.md)
* **Benchmark Datasets:** 11-battery component baseline, 10-world autonomous lifecycle logs, and cryptographic audit ledger.
* **Key Findings:**
  - Demonstrated end-to-end continuous learning and causal fault recovery across 10 complex procedural environments.
  - 95.99% cumulative knowledge retention across continuous sleep cycles without catastrophic forgetting.
  - Sub-millisecond sensorimotor latency with flat 443 MB peak process memory on consumer CPU.

---

### 🌟 [Release 2.0 (November 2026) — Causal Discovery & Robustness Benchmark](./releases/release_2.0_nov_2026/)
* **Technical White Paper:** [`PUBLIC_RELEASE_2_ANNOUNCEMENT.pdf`](./releases/release_2.0_nov_2026/PUBLIC_RELEASE_2_ANNOUNCEMENT.pdf)
* **Executive Summary:** [`PUBLIC_RELEASE_2_ANNOUNCEMENT.md`](./releases/release_2.0_nov_2026/PUBLIC_RELEASE_2_ANNOUNCEMENT.md)
* **Benchmark Datasets:** Adversarial struggle battery, 30-world causal discovery logs, parallel scaling telemetry, and retention scorecards.
* **Key Findings:**
  - 93.15% confounder rejection across 30 autonomous discovery environments.
  - 100.00% delayed retention across all environments with zero catastrophic interference.
  - Concurrent deterministic execution across 32 CPU cores with zero process variance.

---

### 📦 [Release 1.0 (October 2026) — The Continuous Baseline Proof of Concept](./releases/release_1.0_oct_2026/)
* **Technical White Paper:** [`PUBLIC_RELEASE_ANNOUNCEMENT.pdf`](./releases/release_1.0_oct_2026/PUBLIC_RELEASE_ANNOUNCEMENT.pdf)
* **Executive Summary:** [`PUBLIC_RELEASE_ANNOUNCEMENT.md`](./releases/release_1.0_oct_2026/PUBLIC_RELEASE_ANNOUNCEMENT.md)
* **Evaluation Dataset:** 443 diagnostic evaluation probes dataset.
* **Key Findings:**
  - Initial proof of concept for continuous online distillation without weight overwriting.
  - +47.18 percentage point net learning gain on held-out prediction and retrodiction probes.
  - Deterministic sub-1.5 ms causal graph traversal with zero stochastic fabrication.

---

## Careers at earthoslab · Open Applications

While there are no immediate active openings today, earthoslab continuously reviews rolling and speculative applications from world-class researchers, systems engineers, and computational neuroscientists. 

Candidates committed to moving beyond brute-force transformer scaling to build the next paradigm of sovereign continuous causal intelligence are encouraged to apply:

* 🌐 **Submit Application:** [earthoslab.com/careers](https://earthoslab.com/careers)
* 🔬 **Disciplines of Interest:**
  - **Research:** Non-Autoregressive Architectures, Continuous Memory Substrates, Active Inference, and Computational Neuroscience.
  - **Systems Engineering:** High-Performance C/C++/Rust Systems, Compilers & Graph Runtimes, Embedded Edge Execution.
  - **Hardware & Silicon:** Low-Power Edge Compute, Neuromorphic & Sovereign Offline Accelerators.
* 📩 **Direct Inquiries:** Send an introduction, GitHub profile, or links to exceptional work directly to [`roshan@earthoslab.com`](mailto:roshan@earthoslab.com).

---

## Commercial Briefings & Inquiries

For technical briefings, enterprise deployment discussions, or institutional partnerships:

* **Founder & Lead Architect:** Roshan Kumar Gupta
* **Direct Email:** [`roshan@earthoslab.com`](mailto:roshan@earthoslab.com)
* **Official Website:** [earthoslab.com](https://earthoslab.com)
* **Organization:** `earthoslab`

---
<div align="center">
<small>© 2026 earthoslab. All rights reserved. Synapse and the Continuous Causal Substrate are proprietary technologies of earthoslab.</small>
</div>
