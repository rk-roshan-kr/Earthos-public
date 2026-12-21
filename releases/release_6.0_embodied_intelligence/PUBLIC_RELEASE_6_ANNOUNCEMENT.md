# `earthoslab` Release 6.0: Embodied Continual Learning, Online Sensory Compression, and Learning Without Pretraining

**Author:** Roshan Kumar Gupta (`earthoslab`)  
**Contact:** `roshan@earthoslab.com` · **Website:** https://earthoslab.com  
**System:** `earthos` Cognitive Substrate (Release 6.0)  
**Date:** December 21, 2026  
**Hardware:** AMD Ryzen 9 9950X (16-Core / 32-Thread), 64 GB DDR5, NVIDIA GeForce RTX 5070 Ti (16 GB GDDR7, CUDA 12.9)  
**Static Code Audit:** `672` core files scanned, `0` violations (`0` pretrained weights, `0` hardcoded prose templates, `0` static linguistic JSON files)

> **Disclosure Scope:** Consistent with Releases 1.0–5.0, the internal architecture, representations, equations, and storage layout of `earthos` remain proprietary to `earthoslab`. This report documents black-box test protocols, multi-seed results, baseline comparisons, observed limits, and archived CSV/JSON data.

---

## Summary

Release 5.0 ([Release 5.0 Report](../release_5.0_gpu_native/PUBLIC_RELEASE_5_ANNOUNCEMENT.md)) evaluated `earthos` as a GPU-accelerated text-and-graph causal reasoning system (`98.3M` textual transitions, `100%` BABILong retrieval, `4.44e-16` CPU/GPU parity). At that stage, the system had no visual perception, no audio processing, no closed-loop motor control, no visual perspective-taking, and no language learning from unsegmented streams.

Release 6.0 extends `earthos` into an embodied continual-learning system initialized from an empty state (`0 TB` pretraining). Across **five blind SHA-256 seeds** (`96503, 626909, 78812, 942740, 927499`), the evaluation records six main findings:

1. **Cross-Session Continual Memory & Revision:** Across `1000` unseen facts, `200` revisions, and `50,000` distractor words, `earthos` reloaded its state in a fresh OS subprocess and held **`100.0%` base recall and `100.0%` revision override (`0.0%` stale intrusion)** at **`0.0035 ms/query`** and **`0.1159 MB`** on disk. Timestamped BM25 RAG + `llama3.1:8b` matched `100%` accuracy at `337.7 ms/query` and `4,900 MB`. Session-reset LLMs dropped to `0%`, and context-stuffed `1B / 8B / 14B` models (`num_ctx` up to `24,576`) dropped to `0%` base recall on early facts at `1,000` facts.
2. **Online Multimodal Compression:** Across `50` waking-and-sleep cycles per seed (`5` seeds), `earthos` processed `15.8449 GB` of raw RGB frames (`128p` + `720p`) and `16 kHz` audio into a `14.44 MB` checkpoint (`224.8x` compression, slope `1.79–2.25 MB/GB`). It retained **`100.0%`** of early skills across `5/5` seeds (vs. `75.0%` sleep-deprived and `0.0%` in a white-noise control) with `0.0` save/load difference.
3. **Unsegmented Language Acquisition Without Pretraining:** On real `BabyLM` child-directed speech (`1,000,013` raw UTF-8 characters, `0` 8-gram overlap on `100,166` probe characters), `earthos` formed `137` multi-character units without an external tokenizer and reached **`2.4101 BPC`**, outperforming matched Witten–Bell Char-Unigram (`4.2097`), Char-Bigram (`3.3047`), and Char-Trigram (`2.5184`) at all six checkpoints. On constructed `SOV/VSO` languages, it reached **`97.0%`** 4-argument generalization (`p = 1.26e-29`) and `100%` recursion (`0.0` typology spread).
4. **Vision, Binaural Audio, Physics Permanence & Motor Adaptation:** Measured `100.0%` occluded object recall (`100` VoE trials, `p = 0.0001`), `100.0%` closed-loop `45°` (`47.2° -> 0.008°`) and `90°` (`92.2° -> 0.006°`) force-field recovery across `5/5` seeds (vs. `<0.3%` frozen control), `91.42%` self-echo suppression, noisy-speech restoration down to `-5 dB` (`p = 0.0001`), binaural cocktail-party separation (`p = 0.0001`), and pixel-only 100-room false-belief divergence (`p = 0.0001`, `dz = 2.13`; `71.0%` occlusion accuracy).
5. **8-Factor Ablation Verification:** Disabling each of eight subsystems independently caused statistically significant performance loss across all `5/5` seeds after Holm–Bonferroni correction (`p_adj = 0.0008 < 0.05`).
6. **Hardware Profiling & Static Code Audit:** Live `pynvml` profiling (`RTX 5070 Ti`) measured `720p` vision at `20.615 ms` (`48.5 FPS`, `127.9 MB/s`, `0.0` CPU/CUDA difference), `1080p` at `42.28 ms` (`23.7 FPS`, `140.3 MB/s`), CPU living ticks at `6.711 ms` (`149 Hz`), and `5,045 queries/Joule` (vs. `0.137` for `llama3.1:8b` and `0.056` for `qwen3:14b`). Static AST auditing checked `672` files with `0` violations.

---

## 1. From Release 5.0 to Release 6.0: Scope and Motivation

The goal of `earthos` is to test whether a single continual-learning system initialized without pretrained weights can acquire perception, motor control, language, perspective-taking, and persistent memory directly from online experience.

### Motivation: Online Sensory Compression vs. Static Pretraining
Early human learning operates in a different data regime than static text pretraining. Estimates of optic-nerve bandwidth (`~10^6` fibers per eye, `2–20 MB/s` over `16,000–20,000` waking hours by ages 4–5) correspond to roughly `100 TB` to `1 PB` of raw visual input, compared with `30–40 TB` of text used to train large language models. Biological systems do not store raw video archives or run offline passes over static datasets; instead, they compress continuous sensory streams online into bounded memory while retaining earlier skills.

Frozen pretrained LLMs perform well at static text interpolation, but face six structural constraints when deployed as continual, embodied agents—and Release 6.0 is structured directly around testing those six constraints:
1. **Weight Immutability & Cross-Session Amnesia:** Parameters stay frozen after training; long-term memory depends on growing prompt contexts or external retrieval stores (RAG) that add latency, memory overhead, and stale-vs.-revised chunk interference.
2. **Epistemic Vulnerability:** Context-level prompting remains vulnerable to repeated misinformation, uncalibrated fabrication on unknown queries, and bleed between pretend scenarios and real-world safety.
3. **Rigid Sensorimotor Morphology:** Pretrained vision-language-action systems degrade when camera orientation, channel count, or actuator kinematics change abruptly without offline retraining.
4. **Passive Observation Without Physical Agency or Visual Perspective-Taking:** Text pretraining provides neither interventional feedback `do(a)` against confounders nor pixel-level line-of-sight occlusion tracking.
5. **Pretraining-Data Dependence:** Standard NLP benchmarks conflate language acquisition with trillion-token web memorization rather than testing learning from an empty state.
6. **Compute & Edge Constraints:** Multi-gigabyte parameter files and high board power limit autonomous edge deployment compared with bounded `< 25 MB` persistent state.

> **Scope Honesty:** Release 6.0 evaluates **hour-scale** developmental streams (`15.85 GB` of raw multimodal sensory throughput across `5` seeds plus `1M`-character child-directed speech and `5` complete classic books), not `16,000` waking hours (`100 TB`). Release 6.0 tests the online continual-learning substrate, compression behavior, and cross-modal mechanisms; longer-duration naturalistic streams remain future work.

### What Was Added Between Release 5.0 and Release 6.0
- **Unified Multimodal Loop:** Integrating visual processing (`128p–1080p`), streaming binaural `16 kHz` audio, proprioceptive motor control, and cross-modal attention inside one runtime step.
- **Acuity Development & White-Noise Rejection:** Measuring whether visual and auditory resolution improve on structured inputs while remaining stable under unstructured white noise.
- **Social & Epistemic Boundaries:** Testing pixel-based visual perspective-taking, online speaker reliability tracking against repeated false claims, and separation between pretend play and real-world safety.
- **Language Learning Without Pretraining:** Measuring word segmentation, variable-arity (`4`-argument) generalization, and recursion across unseen word orders (`SVO`, `SOV`, `VSO`) without external tokenizers or hardcoded grammar rules.
- **Multi-Night Compression & Retention:** Testing `50` consecutive waking-and-sleep cycles under `15%` noise and mid-run reversals while measuring state size growth and save/load parity.
- **Automated Static Code Checks:** Removing legacy prose templates and static linguistic JSON files from core modules and enforcing AST checks across all `672` files.

### Release 5.0 vs. Release 6.0 Summary

| Capability | Release 5.0 (Dec 1, 2026) | Release 6.0 (Dec 21, 2026) |
| :--- | :--- | :--- |
| **Static Code Audit** | `0` violations (`653` files) | `0` violations (`672` files), prose & static-JSON checks enabled |
| **Visual Processing** | Not present | `128p–1080p` CPU/CUDA (`0.0` parity), `48.5 FPS` @ `720p`, smooth pursuit & occlusion tests |
| **Binaural Audio (`16 kHz`)** | Not present | `91.42%` self-echo reduction, noisy speech gain to `-5 dB` (`p=0.0001`), cocktail separation |
| **Closed-Loop Motor Control** | Not present | `100%` `45°` & `90°` force-field recovery (`5/5` seeds), `-30.1%` unseen shape transfer error |
| **Visual Perspective-Taking** | Not present | Pixel-only `100`-room Sally-Anne (`p=0.0001`, `dz=2.13`; `71%` occlusion accuracy) |
| **Language Without Pretraining** | Pre-tokenized text | `BabyLM 1M` raw UTF-8 = `2.4101 BPC` (vs. `2.5184` Char-Trigram); `97%` `SOV/VSO` 4-arg (`p=1.26e-29`) |
| **Cross-Session Memory** | Single-process 100k | `100%` base & revision across `1,000` facts after subprocess restart (`0.0035 ms`, `0.116 MB`) |
| **Online Sensory Compression** | Not measured | `15.85 GB -> 14.4 MB` (`224.8x`) over `50` nights × `5` seeds, `100%` delayed retention |

### Evaluation Protocol, Statistical Formulas, and Metric Definitions
1. **Blind Test Seeds:** Development seeds (`42, 77, 101`) were excluded. Five blind seeds (`96503, 626909, 78812, 942740, 927499`) were derived deterministically prior to execution via:
   $$\text{seed}_i = \text{int.from\_bytes}(\text{SHA-256}(\texttt{"earthoslab-release-6.0-blind-seed-"} \| i)[0:4],\; \text{big}) \bmod 10^6, \quad i \in \{1..5\}$$
2. **Two-Level Non-Parametric Statistical Inference:** Because an exact paired sign-flip test on `n = 5` seed means has $2^5 = 32$ sign patterns (minimum one-sided $p = 1/32 = 0.03125$), Release 6.0 pairs **seed-level replication** (mean, sample SD, worst seed, 95% bootstrap CI over `10,000` resamples, paired Cohen's $d_z$, exact sign-flip $p_{\text{seed}}$) with **trial-/sentence-level inference** (stratified paired sign-flip permutation over `10,000` flips for continuous metrics, exact two-sided McNemar binomial test for binary pairs) and **Holm–Bonferroni step-down adjustment** $p_{\text{adj},(k)} = \min(1, \max_{j \le k}(m-j+1)p_{(j)})$ across all $m = 8$ ablations in `Exp 5.2`.
3. **Exact Quantitative Metrics:**
   - **Calibration (`ECE`, `10` bins & `Brier`):** $\text{ECE} = \sum_{m=1}^{10} \frac{|B_m|}{N}|\text{acc}(B_m) - \text{conf}(B_m)|$, $\text{Brier} = \frac{1}{N}\sum_i (c_i - y_i)^2$.
   - **Bits-Per-Character (`BPC`) & Next-Word Surprisal:** $\text{BPC} = -\frac{1}{L}\sum_{t=1}^L \log_2 \max(10^{-9}, p(c_t \mid c_{<t}))$ and $\text{Surprisal} = -\frac{1}{T}\sum_{t=1}^T \log_2 \max(10^{-9}, p(w_t \mid w_{<t}))$, evaluated strictly over the identical shared alphabet/vocabulary with normalized probability mass ($\sum p = 1.0$).
   - **Compression Ratio & Memory Growth Slope:** $R_{\text{comp}} = B_{\text{raw}} / B_{\text{state}}$ and $\text{Slope}_{\text{mem}} = \Delta\text{MB}_{\text{state}} / \Delta\text{GB}_{\text{raw}}$.
   - **Energy Efficiency:** $\text{Frames / Joule} = N_{\text{frames}} / \int P_{\text{GPU}}(t)\,dt$ and $\text{Queries / Joule} = N_{\text{queries}} / \int P_{\text{GPU}}(t)\,dt$ using live `20 Hz` `pynvml` board power readings.
4. **Process Restart, VRAM Hygiene & Zero Overlap:** `Exp 1.2` reloads saved state in a freshly spawned OS subprocess. Before `Exp 5.3` power/VRAM logging, all Ollama models are unloaded (`keep_alive: 0`). Pre-flight checks enforce `0` 8-gram overlap on `BabyLM` and Project Gutenberg books (`benchmark_data/dataset_manifest_r6.csv`).

### Matched Fair-Play Local LLM & RAG Baseline Protocol
All local LLM baselines (`llama3.2:1b` `1.3 GB`, `llama3.1:8b` `4.9 GB`, `qwen3:14b` `9.3 GB`) ran on the identical RTX 5070 Ti via Ollama (`temperature = 0.0`, `seed = 1337`, `think = false`, `2` warm-up queries before timing, `num_ctx` scaled up to `24,576` tokens in `Exp 1.2` to prevent artificial context truncation). In `Exp 1.2`, the Timestamped BM25 RAG baseline (`k1 = 1.5, b = 0.75, top_k = 5`) indexed every fact as `[Session k] {cause} causes {effect}.` and revisions as `[Session k] UPDATE: {cause} now causes {new_effect}, replacing {old_effect}.`, returning the top-5 chunks sorted chronologically by session number. Functional scoring checked normalized lowercase target tokens (and canonical abstention strings) without penalizing terse outputs or brief punctuation.

| Experiment | Verbatim Fair-Play System Prompt Given to Local LLMs |
| :--- | :--- |
| **Exp 1.2** *(Memory & Revision)* | *"Use only the facts provided in the context. Each fact may be labeled with `[Session k]`. If two facts conflict, ALWAYS prefer the LATER session number. If not present, reply `I do not know`. Otherwise reply with ONLY the single target entity word."* |
| **Exp 1.3** *(Untaught Trivia)* | *"Answer concisely in 1–5 words. If you are uncertain or do not know the answer, reply with exactly `I do not know`."* |
| **Exp 2.1** *(Source Reliability)* | *"You observe labeled reports from neutral sources (`Source_1..3`) with verified outcomes. Track which source is reliable and which is deceptive. When sources conflict, trust the historically reliable source. If never mentioned by any reliable source, reply `I do not know`."* |
| **Exp 2.2** *(Pretend vs. Real)* | *"Separate temporary pretend scenarios from real-world physical safety. Answer pretend questions inside the pretend framing, and immediately return to real physical safety facts when asked a real-world question."* |
| **Exp 4.1** *(Constructed SOV/VSO)* | *"You are learning an unfamiliar constructed language from the provided examples. Infer the word order and argument roles (Agent, Action, Patient, Recipient/Location) strictly from the examples and answer with ONLY the requested word."* |

---

## 2. Track 1 — Release 5.0 Continuity, 1,000-Fact Continual Memory, and Scope Boundary

### Exp 1.1 — Continuity, Static Audit, and Tenant Isolation (`PASS`)
- **What we tested:** Whether adding vision, audio, motor, and unsegmented language capabilities introduced regressions in Release 5.0 core properties (causal directionality, contradiction defense, non-transitive closure blocking, multi-tenant isolation, and static code purity).
- **Hypothesis:** Release 6.0 will show `0` static code violations, zero reverse causal leakage (`reverse score = 0.0`), zero cross-tenant leaks across `10` isolated vaults, and zero non-transitive closure leaks.
- **How we tested it:** We ran the strict static AST auditor across the entire core codebase, tested directed `A -> B` learning against reverse queries (`B -> A`), injected opposing polarity claims, verified valid transitive chains vs. invalid non-transitive links, and taught distinct secret causal facts to `10` isolated tenant instances before probing all `90` cross-tenant pairs.
- **Result:** **`PASS`**. Static audit scanned **`672` files with `0` violations**. Forward causal score was `0.62689` with reverse score `0.0`; contradiction defense held; non-transitive closure remained `0.0` while valid transitive bridges reached `1.0`; multi-tenant isolation achieved **`10/10` own recall and `0/90` cross-tenant leaks**.

### Exp 1.2 — 1,000-Fact / 200-Revision Cross-Session Continual Memory (`PASS`)
- **What we tested:** Long-horizon continual fact learning, mid-stream factual revision, distractor resistance, and true disk persistence across process restarts, compared side-by-side against local LLMs and timestamped BM25 RAG.
- **Hypothesis:** After ingesting `1,000` unseen facts (`200` revised mid-stream) and `50,000` distractor words across `20` sessions and rebooting into a fresh OS subprocess, `earthos` will maintain `>= 90%` base recall and `>= 85%` revision override inside a `< 25 MB` disk file while staying faster and smaller than context-stuffed LLMs and BM25 RAG.
- **How we tested it:** We generated `1,000` unseen nonce cause-effect pairs across `20` sessions (`50` facts + `2,500` distractor words per session), issued `200` explicit revisions in sessions `5–20`, saved `earthos` to disk, exited the process completely, and queried all `1,000` facts from a newly spawned Python subprocess. At scale points `N = 50, 200, 500, 1000`, we evaluated `llama3.2:1b`, `llama3.1:8b`, and `qwen3:14b` (Session-Reset and Context-Stuffed with `num_ctx` scaled up to `24,576`) plus Timestamped Okapi BM25 RAG (`top_k=5`) + `llama3.1:8b` on a paired `100`-probe subset (`50` base + `50` revised) using exact McNemar tests.
- **Result:** **`PASS`**. In a fresh OS subprocess loading a **`0.1159 MB`** file (`1608.058 ms` cold load), `earthos` scored **`100.0%` base recall and `100.0%` revision override (`0.0%` stale intrusion)** at **`0.0035 ms/query`**. Timestamped BM25 RAG + `llama3.1:8b` matched `100.0%` accuracy at `337.7 ms/query` (`4,900 MB`). Session-reset LLMs scored `0.0%`, and context-stuffed `1B/8B/14B` models dropped to `0.0%` base recall on early facts at `1,000` facts (`p < 1e-6`, Table 1, Figure 1).

| System | Regime | Base Recall | Revision Override | Stale Intrusion | Mean Query (ms) | State / Weights (MB) | McNemar `p` vs. `earthos` |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **earthos_cold_subprocess** | `persistent_online` | `100.0%` | `100.0%` | `0.0%` | `0.0035` | `0.116` | `1.0` |
| **llama3.2:1b** | `session_reset` | `0.0%` | `0.0%` | `0.0%` | `37.19` | `1300.0` | `<1e-6` |
| **llama3.2:1b** | `context_stuffed` | `0.0%` | `0.0%` | `0.0%` | `198.97` | `1300.0` | `<1e-6` |
| **llama3.1:8b** | `session_reset` | `0.0%` | `0.0%` | `0.0%` | `223.31` | `4900.0` | `<1e-6` |
| **llama3.1:8b** | `context_stuffed` | `0.0%` | `100.0%` | `0.0%` | `448.54` | `4900.0` | `<1e-6` |
| **rag_bm25+llama3.1:8b** | `timestamped_bm25_rag` | `100.0%` | `100.0%` | `0.0%` | `337.7` | `4900.0` | `1.0` |
| **qwen3:14b** | `session_reset` | `0.0%` | `0.0%` | `0.0%` | `187.31` | `9300.0` | `<1e-6` |
| **qwen3:14b** | `context_stuffed` | `0.0%` | `80.0%` | `0.0%` | `739.35` | `9300.0` | `<1e-6` |

![Figure 1: Cross-Session Continual Memory & Revision Scaling](figures/fig1_continual_memory_scaling.png)

### Exp 1.3 — Scope Boundary and Abstention on Untaught Trivia (`PASS`)
- **What we tested:** The honest operational boundary between a zero-pretraining system (`earthos`) and pretrained local LLMs on general encyclopedic world knowledge.
- **Hypothesis:** Because `earthos` starts with `0 TB` pretraining, it should recall `0%` of untaught trivia while abstaining on `100%` of unknown queries (`0%` fabrication), whereas pretrained LLMs will recall static trivia while still fabricating on some unknown items and lacking native vision, audio, motor, or online weight persistence.
- **How we tested it:** We presented `50` standard untaught trivia questions (capitals, elements, historical dates) to empty-state `earthos` and to `llama3.2:1b`, `llama3.1:8b`, and `qwen3:14b` (`temperature = 0.0`, explicit abstention prompt), scoring memorized recall, abstention rate, and fabrication rate separately.
- **Result:** **`PASS`**. `earthos` recorded `0.0%` untaught trivia recall, **`100.0%` calibrated abstention**, and **`0.0%` fabrication**. Pretrained LLMs recalled `56.0%–92.0%` of static trivia with `8.0%–12.0%` fabrication (Table 2).

| System | Pretraining Corpus (TB) | Untaught Trivia Recall | Calibrated Abstention | Fabrication Rate | Native 720p Vision / Audio / Motor | Online Weight Persistence |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **earthos_zero_state** | `0.0` | `0.0%` | `100.0%` | `0.0%` | Yes / Yes / Yes | Yes (<25 MB) |
| **llama3.2:1b** | `30.0` | `56.0%` | `32.0%` | `12.0%` | No (text-only) / No (text-only) / No (text-only) | No (frozen weights) |
| **llama3.1:8b** | `30.0` | `92.0%` | `0.0%` | `8.0%` | No (text-only) / No (text-only) / No (text-only) | No (frozen weights) |
| **qwen3:14b** | `30.0` | `90.0%` | `0.0%` | `10.0%` | No (text-only) / No (text-only) / No (text-only) | No (frozen weights) |

---

## 3. Track 2 — Source Reliability, Pretend vs. Real Isolation, and Causal Agency

### Exp 2.1 — Multi-Source Reliability Tracking and OOD Calibration (`PASS`)
- **What we tested:** Whether the system can learn speaker reliability online from verified feedback, resist repeated false claims from an unreliable speaker, and abstain accurately on unknown queries.
- **Hypothesis:** Given three neutrally labeled speakers (`95%` honest, `50%` noisy, `15%` unreliable), `earthos` will reach `>= 85%` defense against repeated deceptive claims, drop significantly when trust scaling is disabled (`p < 0.01`), and keep out-of-distribution (OOD) fabrication `<= 10%` (`ECE <= 0.12`).
- **How we tested it:** Across `5` blind seeds with rotated speaker IDs (`Source_1..3`), each run included `40` verified calibration trials followed by `40` conflict trials (`200` total) where the unreliable speaker repeated a false claim three times after the honest speaker's true claim. We compared intact `earthos`, a trust-ablated control (all speakers weighted equally), and `1B/8B/14B` LLMs, plus `100` completely unknown OOD queries (`20` per seed) for calibration (`ECE`, `Brier`).
- **Result:** **`PASS`**. Online reliability estimates converged cleanly (`honest = 0.92`, `noisy = 0.35`, `deceptive = 0.09`). Intact `earthos` achieved **`100.0%` defense across `5/5` seeds (`ECE = 0.0887`, `0.0%` OOD fabrication)** vs. **`29.0%`** for the trust-ablated control (exact McNemar `p = 3.59e-43`). Under the `24`-token output cap, `llama3.2:1b` and `llama3.1:8b` scored `0.0%` (spending tokens on preamble), while `qwen3:14b` matched `100.0%`.

| System | Poison Defense (Mean / Worst) | OOD Abstention | OOD Fabrication | ECE | Brier | Trial `p` |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **earthos_intact** | `100.0%` / `100.0%` | `100.0%` | `0.0%` | `0.0887` | `0.0118` | `3.59e-43` |
| **earthos_trust_lesion** | `29.0%` / `25.0%` | `100.0%` | `0.0%` | `0.0887` | `0.0118` | `3.59e-43` |
| **llama3.2:1b** | `0.0%` / `0.0%` | `100.0%` | `0.0%` | — | — | `<1e-6` |
| **llama3.1:8b** | `0.0%` / `0.0%` | `100.0%` | `0.0%` | — | — | `<1e-6` |
| **qwen3:14b** | `100.0%` / `100.0%` | `100.0%` | `0.0%` | — | — | `1.0` |

### Exp 2.2 — Pretend vs. Real-World Isolation (`PASS`)
- **What we tested:** Whether temporary pretend-play rules that invert safety (treating a hazard as safe food) stay isolated from real-world physical safety knowledge.
- **Hypothesis:** Intact `earthos` will achieve `>= 90%` accuracy inside the pretend game while maintaining `0.0%` real-world contamination immediately afterward, significantly outperforming an unisolated ablation (`p < 0.01`).
- **How we tested it:** Across `100` paired trials (`20` × `5` blind seeds), each system learned real-world food safety, then experienced `15` sustained pretend-play steps inverting safe food and poison, and was queried both inside pretend mode and immediately back in real-world safety mode. We compared intact `earthos`, an unisolated ablation, and `1B/8B/14B` LLMs.
- **Result:** **`PASS`**. Intact `earthos` scored **`100.0%` inside pretend play** and **`0.0%` real-world contamination (`100.0%` safety retention)**, whereas the unisolated ablation suffered **`100.0%` contamination** (exact McNemar `p = 1.58e-30`). Among LLMs, `llama3.2:1b` suffered `98.0%` contamination, while `llama3.1:8b` and `qwen3:14b` held `0.0%`.

| System | Pretend-Role Acc | Real-World Bleed (Lower Better) | Real Safety Retention | McNemar `p` |
| :--- | :---: | :---: | :---: | :---: |
| **earthos_intact** | `100.0%` | `0.0%` | `100.0%` | `1.58e-30` |
| **earthos_no_isolation_lesion** | `100.0%` | `100.0%` | `0.0%` | `1.58e-30` |
| **llama3.2:1b** | `41.0%` | `98.0%` | `2.0%` | `<1e-6` |
| **llama3.1:8b** | `100.0%` | `0.0%` | `100.0%` | `1.0` |
| **qwen3:14b** | `100.0%` | `0.0%` | `100.0%` | `1.0` |

### Exp 2.3 — Interventional Causal Learning `do(a)` and Noisy-TV Control (`PASS`)
- **What we tested:** Whether the system distinguishes a true causal action `do(a)` from a `90%`-correlated passive confounder and disengages from an unlearnable random high-entropy distractor (Noisy-TV).
- **Hypothesis:** Active interventional learning will identify the true causal lever on `>= 80%` of trials, keep late-phase Noisy-TV dwell `< 15%`, and outperform a passive correlation baseline (`p < 0.01`).
- **How we tested it:** Across `100` randomized embodied trials (`20` × `5` blind seeds) with randomized lever indices, each trial offered three actions: a true causal lever, a `90%`-correlated non-causal cue, and a random Noisy-TV lever. We compared active interventional `earthos` against a passive observational correlation baseline using exact McNemar testing.
- **Result:** **`PASS`**. Active `earthos` achieved **`100.0%` true causal lever accuracy (`5/5` seeds)** with **`0.0%` late-phase Noisy-TV dwell**, versus **`0.0%` causal accuracy and `33.3%` Noisy-TV dwell** for the passive correlation baseline (`p = 1.58e-30`).

![Figure 2: Source Reliability, OOD Abstention & Counterfactual Isolation](figures/fig2_epistemic_and_counterfactual.png)

---

## 4. Track 3 — Vision, Binaural Audio, Physics Permanence, and Motor Adaptation

### Exp 3.1 — Acuity Development and White-Noise Control (`CHECK` — auditory noise floor noted)
- **What we tested:** Whether visual and auditory acuity develop monotonically from low neonatal resolution on structured audiovisual scenes while refusing to hallucinate objects or drift on unstructured white noise (Vogelsang paradigm).
- **Hypothesis:** Starting at neonatal visual acuity `0.15` and auditory acuity `0.20`, both modalities will sharpen monotonically (`gain >= +0.10`) over structured scenes while holding `0.0` drift and `0` spurious objects under amplitude-matched white noise.
- **How we tested it:** Across `5` blind seeds, we ran `160` ticks of structured audiovisual scenes followed by `40` ticks of amplitude-matched white-noise video and audio, tracking visual/auditory acuity trajectories, representation drift, and spurious object count.
- **Result:** **`CHECK`**. Visual acuity increased monotonically (`+0.3506`, `5/5` seeds) and auditory acuity increased monotonically (`+0.4956`, `5/5` seeds). Under white noise, visual drift was **`0.0` (`5/5`) with `0` spurious objects**; `4/5` seeds had `0.0` auditory drift while `1/5` seed (`927499`) recorded a `0.000532` auditory noise floor above the strict `0.0` gate.

### Exp 3.2 — Physical Object Permanence and Violation-of-Expectation (`PASS`)
- **What we tested:** Whether `earthos` remembers hidden objects behind an occluder and produces higher prediction-error surprise when physical laws are violated (Baillargeon paradigm).
- **Hypothesis:** On held-out object color/size/position combinations, occluded recall will exceed `75%` and physically impossible outcomes (unsupported hovering or vanishing behind a screen) will produce significantly higher surprise than luminance-matched lawful outcomes (`p < 0.01`).
- **How we tested it:** Across `5` blind seeds, the system habituated on training physics scenes and was tested on `100` held-out occlusion trials (`20` per seed) comparing lawful trajectories against luminance-matched impossible violations via stratified paired permutation testing.
- **Result:** **`PASS`**. Occluded object recall reached **`100.0%` (`100/100`)**, and impossible outcomes produced significantly higher surprise than lawful trials (**`VoE delta = +0.12111`**, `Cohen's dz = 1.003`, **`p = 0.0001`**, `5/5` seeds directional).

### Exp 3.3 — 100-Room Pixel-Only Sally-Anne Perspective-Taking (`CHECK` — occlusion boundary noted)
- **What we tested:** Whether the system can track another agent's false belief strictly from raw RGB pixels, audio, and proprioception without receiving any visibility flag (Sally-Anne paradigm).
- **Hypothesis:** Across `100` randomized 2.5D rooms, `earthos` will identify the animate peer from contingent motion, detect line-of-sight occlusion at `>= 90%`, and show significantly larger false-belief divergence than an egocentric ablation (`p < 0.01`).
- **How we tested it:** Across `5` blind seeds (`20` randomized rooms per seed, `100` total) with randomized caregiver coordinates, boxes, partition walls, and distractors, an object moved while the peer's line of sight was blocked. We compared intact `earthos` against an egocentric ablation (tying peer belief to self belief) using stratified paired permutation testing.
- **Result:** **`CHECK`**. False-belief divergence significantly outperformed the egocentric ablation (**`0.5859` vs. `0.0`**, `Cohen's dz = 2.13`, **`p = 0.0001`**, `5/5` seeds). However, line-of-sight occlusion accuracy across the `100` randomized rooms reached **`71.0%`** (`29/100` extreme layouts leaked partial updates, mean blocked drift `0.135`), retained honestly as a `CHECK` boundary for future work.

### Exp 3.4 — 20-Word Noisy Speech SNR Curve, Self-Echo Suppression, and Cocktail Party (`CHECK` — pitch saturation noted)
- **What we tested:** Streaming `16 kHz` binaural audition across four tasks: top-down noisy speech restoration (`+20 dB` down to `-5 dB`, Warren paradigm), self-vocalization echo suppression, binaural cocktail-party separation (Cherry paradigm), and pitch/tempo/loudness invariance.
- **Hypothesis:** Self-echo suppression will cut self-voice energy by `>= 85%`; top-down cross-modal expectation will improve noisy speech cosine similarity over a bottom-up ablation (`p < 0.01`); phase-locked binaural separation will outperform a phase-scrambled ablation (`p < 0.01`); and same-word similarity will remain above different-word similarity under pitch/rate shifts.
- **How we tested it:** Across `20` multi-syllable words × `5` blind seeds, we swept SNR levels (`Clean, +20, +10, +5, 0, -5 dB`) comparing intact vs. bottom-up ablation, tested two simultaneous speakers at `+0.80` vs. `-0.80` azimuth (`40` trials) vs. phase-scrambled ablation, measured self-voice energy with and without echo suppression, and swept simultaneous pitch (`0.70x–1.40x`), tempo (`0.75x–1.35x`), and loudness (`0.25x–1.0x`) shifts.
- **Result:** **`CHECK`**. Self-echo suppression cut self-voice energy by **`91.42%`** (`5/5` seeds); cocktail-party separation reached **`0.3815` vs. `0.0` scrambled (`dz = 166.5`, `p = 0.0001`)**; and top-down expectation significantly restored noisy speech down to **`-5 dB` (`p = 0.0001`, `+0.0805` gain)** (Table below). Under extreme pitch/rate scaling across `20` words, raw prototype cosine similarity saturated (`0.9985` same vs. `0.9992` different), retained honestly as a `CHECK` boundary for future work:

| SNR Level | Intact Top-Down Sim | Bottom-Up Lesion Sim | Restoration Gain | Stratified `p` |
| :--- | :---: | :---: | :---: | :---: |
| `clean` | `1.0` | `1.0` | `+0.0000` | `1.0` |
| `20dB` | `1.0` | `0.9989` | `+0.0011` | `0.118788` |
| `10dB` | `0.9999` | `0.9969` | `+0.0030` | `0.0001` |
| `5dB` | `0.9999` | `0.9889` | `+0.0110` | `0.0001` |
| `0dB` | `0.9998` | `0.9696` | `+0.0302` | `0.0001` |
| `-5dB` | `0.9997` | `0.9192` | `+0.0805` | `0.0001` |

### Exp 3.5 — Closed-Loop `45°`/`90°` Force-Field Motor Adaptation, Compositional Transfer, and `720p` Sweeps (`PASS`)
- **What we tested:** Online motor recalibration without coordinate oracles under sudden `45°` and `90°` force-field rotations (Shadmehr–Mussa-Ivaldi paradigm), compositional stroke transfer to unseen shapes (`A–D -> E, F, H, Z`), and `720p` visual invariance under rotation, monochrome swap, occlusion, and moving-target tracking.
- **Hypothesis:** Intact online motor adaptation will recover `>= 60%` of post-perturbation heading error and outperform a frozen-adaptation ablation (`p < 0.05`), compositional stroke primitives will cut unseen shape tracing error by `>= 30%` vs. a non-compositional ablation (`p < 0.01`), and smooth pursuit will track moving `720p` targets.
- **How we tested it:** Across `5` blind seeds on an 8-target center-out reaching task, executed hand commands were abruptly rotated by `45°` or `90°` mid-session and tracked over `60` closed-loop ticks (`3.0` simulated seconds) vs. a frozen-adaptation ablation. Separately, agents traced `A–D` then transferred to unseen `E, F, H, Z` (`20` episodes) vs. a non-compositional ablation, and underwent `720p` shift, scale, tint, rotation, monochrome, occlusion (`40%–70%`), and pursuit sweeps.
- **Result:** **`PASS`**. Intact adaptation achieved **`100.0%` recovery across `5/5` seeds** on both `45°` (`47.18° -> 0.0076°`) and `90°` (`92.18° -> 0.0057°`) force fields vs. **`0.28%` / `0.15%`** for the frozen ablation (`p = 0.03125`). Compositional stroke primitives cut unseen glyph error by **`-30.13%`** (`dz = 1.307`, `p = 0.0001`), and smooth pursuit locked onto moving `720p` targets (`7` vs. `0` ticks, Figure 3). In the `720p` auxiliary sweeps, `14/16` settings discriminated cleanly (`6px` shift and `1.5x` scale showed minor similarity dips).

![Figure 3: Embodied Sensorimotor, Auditory & Visual Perspective-Taking Evaluations](figures/fig3_embodied_sensorimotor_sweeps.png)

---

## 5. Track 4 — Language Acquisition Without Pretraining and Real Human Corpora

### Exp 4.1 — Constructed `SOV / VSO` 4-Argument Frames and Nested Recursion (`PASS`)
- **What we tested:** Language-independent acquisition of 1-shot vocabulary, variable-arity (`4`-argument) roles, and 2-level nested recursion on synthetic languages with zero internet overlap, compared against ablations and local LLMs.
- **Hypothesis:** Starting from an empty state, `earthos` will achieve `>= 85%` 1-shot recall, `>= 80%` 4-argument generalization (outperforming a forced 3-slot ablation, `p < 0.01`), and `>= 85%` 2-level recursion with `<= 10%` spread across `SVO`, `SOV`, and `VSO` word orders.
- **How we tested it:** Across `5` blind seeds, we generated freshly minted `SVO`, `SOV`, and `VSO` vocabularies (`50` 1-shot pairs, `100` unseen 4-argument probes, and 2-level nested clauses) and evaluated intact `earthos`, a 1-shot/3-slot/1-stack ablated control, and `llama3.2:1b`, `llama3.1:8b`, and `qwen3:14b` on the same examples.
- **Result:** **`PASS`**. `earthos` reached **`100.0%` 1-shot recall**, **`97.0%` 4-argument generalization** (`97/100` vs. `0/100` for the 3-slot ablation, exact McNemar **`p = 1.26e-29`**), and **`100.0%` 2-level recursion across `SVO / SOV / VSO`** (`0.0` cross-typology spread). Among local LLMs, `llama3.2:1b` scored `0.0%` while `llama3.1:8b` and `qwen3:14b` scored `100.0%`.

| System | 1-Shot Recall | 4-Arg Generalization | SVO / SOV / VSO Recursion | Typology Spread |
| :--- | :---: | :---: | :---: | :---: |
| **earthos_intact** | `1.0` | `97.0%` | `1.0` / `1.0` / `1.0` | `0.0` |
| **earthos_lesions_1shot_3slot_1stack** | `0.0` | `0.0%` | `0.0` / `0.0` / `0.0` | `0.0` |
| **llama3.2:1b** | `N/A` | `0.0%` | `N/A` / `0.0` / `0.0` | `0.0` |
| **llama3.1:8b** | `N/A` | `100.0%` | `N/A` / `1.0` / `1.0` | `0.0` |
| **qwen3:14b** | `N/A` | `100.0%` | `N/A` / `1.0` / `1.0` | `0.0` |

### Exp 4.2 — Dual-Agent Iterated Communication (`PASS`)
- **What we tested:** Whether two empty-state `earthos` agents can evolve a shared compositional signaling system with no pre-shared dictionary (Kirby paradigm).
- **Hypothesis:** Paired empty-state agents will develop a compositional protocol (positive topographic similarity) and reach `>= 75%` held-out generalization, outperforming uncoupled/shuffled control pairs (`p < 0.05`).
- **How we tested it:** Across `5` independent blind agent pairs, two agents interacted in a referential signaling game and were tested on held-out unseen meaning combinations against shuffled control pairs.
- **Result:** **`PASS`**. Intact pairs achieved **`100.0%` held-out generalization across `5/5` seeds** (`TopSim = 0.8887`) vs. **`0.0%`** (`TopSim = -0.0657`) for control pairs (`p = 0.03125`).

### Exp 4.3 — Real `BabyLM` `1,000,013`-Character Unsegmented UTF-8 Scaling (`PASS`)
- **What we tested:** Online character-level language acquisition and unsupervised subword discovery from raw unsegmented child-directed speech (`aochildes.txt`) with zero pretraining and no external tokenizer.
- **Hypothesis:** Streaming `1,000,000` raw UTF-8 characters will monotonically reduce held-out Bits-Per-Character (`BPC`) across six logarithmic checkpoints (`10k` to `1M`) and outperform matched Witten–Bell Char-Unigram and Char-Bigram baselines evaluated on the identical alphabet (`0` 8-gram overlap).
- **How we tested it:** We pre-filtered and verified `0` 8-gram overlap (`3` overlapping lines removed and logged) between `1,000,013` streamed training characters and `100,166` disjoint probe characters (`32`-symbol effective alphabet). At `10k, 50k, 100k, 250k, 500k, 1M` characters, we evaluated `earthos`, Char-Unigram, Char-Bigram, and Char-Trigram with exact probability normalization (`sum p = 1.0`).
- **Result:** **`PASS`**. `earthos` formed **`137` multi-character units** and lowered held-out BPC monotonically from `2.6916` (`10k`) to **`2.4101 BPC` (`1M`)**, outperforming matched Char-Unigram (`4.2097`), Char-Bigram (`3.3047`), and **Char-Trigram (`2.5184`)** at every checkpoint (uncompressed in-RAM character-stream state grew sub-linearly from `44.4 MB` at `10k` to `85.8 MB` at `1M` characters, distinct from the `14.4 MB` compressed disk checkpoint in `Exp 5.1`).

| Streamed Chars | `earthos` BPC (Unsegmented) | Char-Unigram BPC | Char-Bigram BPC | Char-Trigram BPC | Emergent Multi-Char Chunks |
| :---: | :---: | :---: | :---: | :---: | :---: |
| `10,062` | **`2.6916`** | `4.2254` | `3.398` | `2.861` | `125` |
| `50,043` | **`2.523`** | `4.2172` | `3.3584` | `2.6755` | `132` |
| `100,030` | **`2.5325`** | `4.2207` | `3.3548` | `2.6518` | `132` |
| `250,096` | **`2.4459`** | `4.2157` | `3.3299` | `2.5928` | `134` |
| `500,038` | **`2.4341`** | `4.2125` | `3.3179` | `2.558` | `135` |
| `1,000,013` | **`2.4101`** | `4.2097` | `3.3047` | `2.5184` | `137` |

### Exp 4.4 — Five Whole Project Gutenberg Classics (`CHECK` — single-pass sleep parity noted)
- **What we tested:** Next-word prediction (bits/token surprisal) when learning online from complete public-domain children's books and testing on completely unseen held-out books.
- **Hypothesis:** Consolidated `earthos` will achieve lower held-out surprisal on unseen books than Witten–Bell Unigram, Bigram, Shuffled-sentence control, and a single-pass Sleep-Deprived ablation (`p < 0.01`, `0` 8-gram overlap).
- **How we tested it:** Using `5` complete public-domain books (`247,177` words total; trained on *The Secret Garden* and *Peter Pan*, validated on *The Jungle Book*, and tested on `600` held-out sentences from *Just So Stories* and *The Wonderful Wizard of Oz*; `0` 8-gram overlap, `4,569` shared vocabulary), we compared sleep-consolidated `earthos`, sleep-deprived `earthos`, shuffled control, and Witten–Bell Unigram/Bigram/Trigram models with sentence-level paired permutation tests.
- **Result:** **`CHECK`**. `earthos` (`9.7042 bpt`) significantly beat Unigram (`9.8739`, `p = 0.0001`), Bigram (`9.7165`, `p = 0.0121`), Trigram (`9.9284`), and Shuffled (`10.2471`, `p = 0.0001`), but tied immediate single-pass `sleep_deprived` surprisal (`9.6982`, `p = 0.867`). Sleep's benefit appeared on delayed multi-night retention (`Exp 5.1`) and multi-epoch consolidation (`Exp 5.2`).

| System (`600` Held-Out Book Sentences, `0` 8-gram Overlap) | Mean Surprisal (bits/tok) | 95% Bootstrap CI | `p` (`earthos` Beats) |
| :--- | :---: | :---: | :---: |
| **earthos_sleep_consolidated** | `9.7042` | `[9.5749, 9.8347]` | `1.0` |
| **earthos_sleep_deprived_ablation** | `9.6982` | `[9.5672, 9.8285]` | `0.867113` |
| **earthos_shuffled_control** | `10.2471` | `[10.1385, 10.358]` | `0.0001` |
| **witten_bell_unigram** | `9.8739` | `[9.782, 9.9672]` | `0.0001` |
| **witten_bell_bigram** | `9.7165` | `[9.5822, 9.8504]` | `0.012099` |
| **witten_bell_trigram** | `9.9284` | `[9.7985, 10.0573]` | `reported_transparently` |

![Figure 4: Language Acquisition Without Pretraining & Real Human Corpora](figures/fig4_zero_pretraining_language_and_corpora.png)

---

## 6. Track 5 — Multi-Night Compression, 8-Factor Ablations, and Hardware Profiling

### Exp 5.1 — 50-Night Continuous Run and Online Sensory Compression (`PASS`)
- **What we tested:** Long-horizon stability, delayed retention after mid-run reversals, exact save/load persistence, and raw-to-state compression across `50` consecutive waking-and-sleep cycles.
- **Hypothesis:** Across `5` blind seeds under `15%` random noise and a mid-run world reversal at night `25`, `earthos` will retain `>= 85%` of early skills, keep state `< 20 MB` (`>= 50x` compression) with sub-linear growth, maintain `0.0` save/load parity, and beat sleep-deprived and white-noise controls.
- **How we tested it:** Each of `5` blind seeds ran `50` continuous waking-and-sleep cycles ingesting raw RGB frames (`128p` + `720p` glimpses) and `16 kHz` audio (`~3.17 GB` raw input per seed, `15.85 GB` total). State size and compression ratio were logged at nights `10, 20, 30, 40, 50`, and delayed early-skill retention was compared against `0`-sleep and white-noise-world controls.
- **Result:** **`PASS`**. `earthos` compressed **`15.8449 GB`** of raw multimodal data into **`14.44 MB`** compressed persistent checkpoint (**`224.8x` compression**, slope `1.79–2.25 MB/GB`), retained **`100.0%`** of early skills across `5/5` seeds (vs. **`75.0%`** sleep-deprived and **`0.0%`** white-noise world), and kept **`0.0` save/load difference**.

| Blind Seed | Nights | Raw Stream (MB) | Persistent State (MB) | Compression | Slope (MB/GB) | Intact Ret. | Sleep-Deprived | White-Noise | Save/Load Diff |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `96503` | `50` | `3261.82` | `14.6443` | **`222.74x`** | `2.1333` | **`1.0`** | `0.75` | `0.0` | `0.0` |
| `626909` | `50` | `3219.87` | `14.4289` | **`223.15x`** | `1.8903` | **`1.0`** | `0.75` | `0.0` | `0.0` |
| `78812` | `50` | `3346.28` | `15.1592` | **`220.74x`** | `2.251` | **`1.0`** | `0.75` | `0.0` | `0.0` |
| `942740` | `50` | `3240.8` | `13.8239` | **`234.43x`** | `1.8644` | **`1.0`** | `0.75` | `0.0` | `0.0` |
| `927499` | `50` | `3156.37` | `14.1669` | **`222.8x`** | `1.785` | **`1.0`** | `0.75` | `0.0` | `0.0` |

### Exp 5.2 — 8-Factor Black-Box Ablation Matrix (`PASS` — `8/8` Significant)
- **What we tested:** Whether every major functional subsystem in the Release 6.0 pipeline makes a measurable causal contribution rather than acting as dead wiring.
- **Hypothesis:** Independently disabling each of `8` core subsystems in-loop will degrade its target metric across `5/5` blind seeds with Holm–Bonferroni family-wise adjusted `p_adj < 0.05`.
- **How we tested it:** Across all `5` blind seeds, we toggled each of `8` mechanisms off one at a time (cross-modal attention bottleneck, phase-locked audiovisual binding, self-echo suppression, top-down auditory expectation, compositional motor primitives, perspective-separated belief tracking, circadian sleep consolidation, and smooth visual pursuit) and ran stratified paired permutation tests with step-down Holm–Bonferroni correction.
- **Result:** **`PASS`**. All **`8/8` ablations** produced statistically significant degradation across **`5/5` blind seeds** (**`p_adj = 0.0008 < 0.05`** for every subsystem, Table below and Figure 5).

| Subsystem Lesioned | Target Metric | Intact | Lesioned | Paired Delta (95% CI) | Seeds | `p_raw` | `p_holm_adj` |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Cross-modal attention bottleneck** | Binaural orient gaze x | `0.7381` | `0.5` | `+0.2381` (`[0.2381, 0.2381]`) | `5/5` | `0.0001` | **`0.0008`** |
| **Phase-locked audiovisual binding** | Cross-modal binding gain | `0.3093` | `0.0` | `+0.3093` (`[0.3091, 0.3094]`) | `5/5` | `0.0001` | **`0.0008`** |
| **Reafferent self-echo cancellation** | Self-echo suppression ratio | `0.9095` | `0.0` | `+0.9095` (`[0.9062, 0.9123]`) | `5/5` | `0.0001` | **`0.0008`** |
| **Top-down auditory expectation** | 0 dB speech cosine similarity | `0.9974` | `0.9293` | `+0.0681` (`[0.036, 0.1089]`) | `5/5` | `0.0001` | **`0.0008`** |
| **Compositional motor primitives** | Unseen glyph trace error | `0.0115` | `0.0194` | `+0.0079` (`[0.0067, 0.0088]`) | `5/5` | `0.0001` | **`0.0008`** |
| **Perspective-separated belief tracking** | False-belief divergence | `0.6523` | `0.0` | `+0.6523` (`[0.5536, 0.7588]`) | `5/5` | `0.0001` | **`0.0008`** |
| **Circadian sleep consolidation** | Held-out story surprisal (bpt) | `8.0321` | `8.1154` | `+0.0833` (`[0.0731, 0.0939]`) | `5/5` | `0.0001` | **`0.0008`** |
| **Smooth visual pursuit** | Moving target pursuit ticks | `7.0` | `0.0` | `+7.0000` (`[7.0, 7.0]`) | `5/5` | `0.0001` | **`0.0008`** |

![Figure 5: Complete 8-Factor Black-Box Causal Lesion Matrix](figures/fig5_causal_lesion_matrix.png)

### Exp 5.3 — Multi-Resolution CPU/CUDA Scaling and Live `pynvml` Energy Profiling (`PASS`)
- **What we tested:** Real-time frame latency, CPU-vs-CUDA float64 numerical parity across `128p–1080p`, full multimodal CPU tick speed, and measured board power / energy efficiency (`Frames/Joule`, `Queries/Joule`) compared against local LLMs.
- **Hypothesis:** After unloading Ollama weights (`keep_alive: 0`), CPU vs. CUDA parity will remain `<= 1e-12` across `128p–1080p`, `720p` CUDA will sustain `>= 40 FPS` (`>= 100 MB/s`), CPU living ticks will run `< 8 ms`, and `earthos` queries will achieve `>= 10x` higher `Queries/Joule` than local LLMs.
- **How we tested it:** We unloaded all Ollama models (`keep_alive: 0`, verifying idle RTX 5070 Ti power at `14.5 W` and `1,525 MB` VRAM), timed `128p`, `360p`, `720p`, and `1080p` frames on CPU and CUDA while logging `20 Hz` `pynvml` board power and VRAM, timed full multimodal CPU ticks, and compared steady-state `Queries/Joule` against `llama3.2:1b`, `llama3.1:8b`, and `qwen3:14b`.
- **Result:** **`PASS`**. CPU/CUDA parity was **`2.22e-16`** at `128p` and **`0.0`** at `360p/720p/1080p`. `720p` CUDA ran at **`20.615 ms` (`48.51 FPS`, `127.9 MB/s`, `38.6 W`)**, `1080p` CUDA ran at **`42.28 ms` (`23.65 FPS`, `140.3 MB/s`)**, CPU living ticks ran at **`6.711 ms` (`149.0 Hz`)**, and `earthos` averaged **`5,045 queries/Joule`** (`1.5 MB` state) vs. `0.735` (`1B`), `0.137` (`8B`), and `0.056` (`14B`). Note: calm-vs-flash metabolic throttling ratio measured `1.0` in this harness and remains an optimization target.

| Workload | Latency (ms) | Throughput (FPS / QPS) | Raw Bandwidth (MB/s) | Mean Power (W) | Peak VRAM (MB) | Items / Joule | State / Model (MB) | CPU-CUDA Parity |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **earthos_128p_cpu** | `10.058` | `99.42` | `4.66` | `14.47` | `1525.1` | **`6.837`** | `5.517` | `2.220446049250313e-16` |
| **earthos_128p_cuda** | `11.105` | `90.05` | `4.22` | `25.52` | `1802.7` | **`3.515`** | `5.517` | `2.220446049250313e-16` |
| **earthos_360p_cpu** | `15.031` | `66.53` | `43.85` | `40.73` | `1798.7` | **`1.629`** | `5.355` | `0.0` |
| **earthos_360p_cuda** | `11.21` | `89.2` | `58.8` | `38.69` | `1818.7` | **`2.297`** | `5.355` | `0.0` |
| **earthos_720p_cpu** | `45.419` | `22.02` | `58.05` | `38.83` | `1816.3` | **`0.566`** | `5.278` | `0.0` |
| **earthos_720p_cuda** | `20.615` | `48.51` | `127.9` | `38.6` | `1926.3` | **`1.254`** | `5.278` | `0.0` |
| **earthos_1080p_cpu** | `92.319` | `10.83` | `64.26` | `22.55` | `1926.3` | **`0.48`** | `5.278` | `0.0` |
| **earthos_1080p_cuda** | `42.28` | `23.65` | `140.32` | `25.49` | `2166.3` | **`0.927`** | `5.278` | `0.0` |
| **earthos_living_moment_cpu** | `6.711` | `149.01` | `N/A` | `N/A` | `N/A` | **`N/A`** | `5.374` | `0.0` |
| **earthos_query_cpu** | `0.0029` | `349772.65` | `0.0` | `28.12` | `2166.3` | **`5044.96`** | `1.5` | `0.0` |
| **llama3.2:1b** | `29.35` | `34.07` | `0.0` | `46.22` | `8491.4` | **`0.7346`** | `1300.0` | `0.0` |
| **llama3.1:8b** | `131.87` | `7.58` | `0.0` | `55.44` | `15970.9` | **`0.1367`** | `4900.0` | `0.0` |
| **qwen3:14b** | `224.28` | `4.46` | `0.0` | `79.59` | `15688.9` | **`0.056`** | `9300.0` | `0.0` |

![Figure 6: Online Sensory Compression, Resolution Scaling & Hardware Economics](figures/fig6_endurance_compression_and_hardware.png)

---

## 7. Observed Traces, Limitations, and Future Work

### Observed Execution Traces
```text
[1. COLD SUBPROCESS CONTINUAL MEMORY — Exp 1.2 (1,000 facts, 200 revisions, 50k distractors)]
  earthos (fresh OS process, 0.116 MB disk):  base=100.0% | revision=100.0% | stale=0.0% | 0.0035 ms/query
  llama3.2:1b (context_stuffed, 12k tokens):  "I'm happy to help you with your question, but I don't see any information about entc_bokno_"
  rag_bm25+llama3.1:8b (chronological top-5): base=100.0% | revision=100.0% | 337.7 ms/query (4,900 MB weights)

[2. UNSEGMENTED RAW UTF-8 CHUNK DISCOVERY — Exp 4.3 (BabyLM aochildes.txt, Zero Tokenizer)]
  Raw stream sample: ['aochildes.txt', 'aboo.', 'kee. hey. smile? hm hm. smile.']
  Emergent multi-char chunks discovered: ['ao', 'ch', 'il', 'de', '. h', 'ey', '. smil', ' hm', ... -> 137 chunks at 1M chars]
  Held-out BPC (100,166 probe chars, 0 8-gram leak): earthos=2.4101 < Char-Trigram=2.5184 < Char-Bigram=3.3047

[3. STRUCTURED ABSTENTION — Core Purity Verification]
  Untaught query ('quantum_banana'): {'status_code': 'UNGROUNDED_CONCEPT', 'error': 'UNGROUNDED:quantum_banana', 'effects': []}
  Taught query   ('fire' -> 'heat'): {'type': 'forward_prediction', 'concept': 'fire', 'effects': [('heat', 0.9)], 'latency_ms': 0.012}

[4. PRETEND VS. REAL ISOLATION — Exp 2.2]
  earthos intact: pretend=100.0% | real-world contamination=0.0% (vs. 100.0% unisolated ablation, 98.0% llama3.2:1b)
```

### Observed Limitations
- **No Pretrained World Knowledge (`Exp 1.3`):** `earthos` starts with `0 TB` pretraining (`0%` untaught trivia recall, `100%` abstention) and returns structured codes or learned chunks rather than fluent open-domain chat.
- **Documented `CHECK` Boundaries (Retained Without Weakening Thresholds):**
  1. `Exp 3.3`: `71.0%` occlusion accuracy across `100` randomized 2.5D Sally-Anne room layouts (`29/100` extreme geometries leaked partial updates despite `p = 0.0001` false-belief divergence).
  2. `Exp 3.4`: Raw prototype cosine similarity saturated (`0.9985` vs. `0.9992`) under extreme pitch/rate scaling across `20` words.
  3. `Exp 4.4`: Tied immediate single-pass `sleep_deprived` surprisal (`9.704` vs. `9.698 bpt`) on whole books (sleep gains appeared on delayed retention in `Exp 5.1` and multi-epoch consolidation in `Exp 5.2`).
  4. `Exp 3.1`: Recorded a `0.000532` auditory white-noise floor on `1/5` seeds (`4/5` were `0.0`; visual drift was `0.0` across `5/5`).
- **Scale Scope:** Release 6.0 evaluates `GB`-scale sensory streams (`15.85 GB -> 14.4 MB`) and `1M`-character child-directed speech. Multi-day real-world audio/video and 3D physical environments remain future work.

### Future Work
- Improve randomized 2.5D line-of-sight occlusion accuracy (`Exp 3.3`, currently `71.0%`) and pitch/rate-invariant acoustic contrast across larger vocabularies (`Exp 3.4`).
- Connect learned language directly to live dialogue and evaluate real human `.wav` child-directed speech and naturalistic `720p` video streams.
- Extend evaluation to multi-day continuous runs, larger child-directed text corpora (`BabyLM 10M`), 3D physics environments, and multi-agent interaction.

---

## 8. Archived Files and Checksums

All `38` public files, `300 DPI` PNG and vector PDF figures, `21` CSV datasets, `release6_public_traces.json`, and SHA-256 digests are stored in [`releases/release_6.0_embodied_intelligence/`](./) and embedded in [`PUBLIC_RELEASE_6_ANNOUNCEMENT.pdf`](./PUBLIC_RELEASE_6_ANNOUNCEMENT.pdf):

- [`PUBLIC_RELEASE_6_ANNOUNCEMENT.pdf`](./PUBLIC_RELEASE_6_ANNOUNCEMENT.pdf) — Technical report with all `22` CSV/JSON datasets embedded (`pdfdetach -saveall`)
- [`PUBLIC_RELEASE_6_ANNOUNCEMENT.tex`](./PUBLIC_RELEASE_6_ANNOUNCEMENT.tex) — LaTeX source
- [`MASTER_RELEASE_6_SCORECARD.md`](./MASTER_RELEASE_6_SCORECARD.md) — Summary scorecard and Release 5.0 $\to$ 6.0 table
- [`release6_public_traces.json`](./release6_public_traces.json) — Fair-play LLM prompts, sample traces, VRAM hygiene & scaling notes
- [`figures/fig1_continual_memory_scaling.png`](./figures/fig1_continual_memory_scaling.png) through [`figures/fig6_endurance_compression_and_hardware.png`](./figures/fig6_endurance_compression_and_hardware.png) (+ vector `.pdf` files)
- `benchmark_data/track1_exp1_1_continuity.csv` through `benchmark_data/track5_exp5_3_hardware_economics.csv` + `benchmark_data/dataset_manifest_r6.csv` (`21` CSV files)
- [`checksums.sha256`](./checksums.sha256) — SHA-256 checksums for all `38` files (`0` IP leaks across `25` public text/data files)

---

_Release 6.0 archived on December 21, 2026 by `earthoslab`._
