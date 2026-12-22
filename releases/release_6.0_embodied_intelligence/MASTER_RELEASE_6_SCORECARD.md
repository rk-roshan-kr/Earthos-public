# `earthoslab` Release 6.0 Evaluation Scorecard (FULL 5-BLIND-SEED PRODUCTION EVALUATION)

## Overview
- **Generated (UTC):** `2026-12-22T03:16:50Z`
- **System:** `earthos` Release 6.0 (`earthoslab`)
- **Hardware:** AMD Ryzen 9 9950X (16-Core / 32-Thread), 64 GB DDR5, NVIDIA GeForce RTX 5070 Ti (16 GB GDDR7, CUDA 12.9)
- **Blind Test Seeds (SHA-256 derived):** `[96503, 626909, 78812, 942740, 927499]` *(development seeds `42, 77, 101` excluded)*
- **Static Code Audit:** `672` core files scanned, `0` violations (`0` pretrained weights, `0` hardcoded prose templates, `0` static linguistic JSON files).
- **Disclosure Scope:** Black-box empirical report; internal architecture identifiers, source paths, and equations remain proprietary.

---

## 1. Changes From Release 5.0 to Release 6.0

| Capability | Release 5.0 (Text & Graph) | Release 6.0 (Embodied System) |
| :--- | :--- | :--- |
| **Static Code Audit** | `0` violations (`653` files) | `0` violations (`672` files) with prose and static-JSON checks |
| **Multi-Tenant Isolation** | `10/10` recall, `0` cross-leaks | `10/10` recall, `0/90` cross-leaks |
| **Cross-Session Memory** | Single-process 100k words | `100%` base recall and `100%` revision override across `1000` facts after process restart (`0.0035 ms` warm / `1608.058 ms` cold load, `0.1159 MB`) |
| **Visual Processing (`128p–1080p`)** | Not present | `720p` CUDA `20.615 ms` (`127.9 MB/s`), `1080p` CUDA `42.28 ms`, CPU/GPU diff `2.220446049250313e-16` |
| **Binaural Audio (`16 kHz`)** | Not present | `91.42%` self-echo reduction (`90.95%` in 8-factor lesion), noisy speech gain to `-5 dB` (`p=0.0001`), cocktail separation (`p=0.0001`) |
| **Closed-Loop Motor Control** | Not present | `100%` `45°` & `90°` force-field recovery (`5/5` seeds vs. `0.10%–0.35%` frozen), `-30.13%` unseen shape error |
| **Visual Perspective-Taking** | Not present | `100`-room false-belief divergence (`trial dz=2.13, p=0.0001`; `seed dz=6.30, p_seed=0.03125`), `71.0%` occlusion accuracy |
| **Language Without Pretraining** | Pre-tokenized English only | `BabyLM` `1000013` unsegmented chars = `2.4101 BPC` (vs. Char-Trigram `2.5184`); `97%` `SOV/VSO` 4-arg (`p=1.26e-29`) |
| **Online Sensory Compression** | Not measured | `3.17 GiB -> 14.44 MB`/seed (`224.8x`; `15.8449 GiB -> 72.22 MB` over 5 seeds), `100%` delayed retention (`5/5` seeds) |
| **Ablation Testing** | Spot checks | `8/8` subsystems significant (`trial p_adj=0.0008`, `5/5` seeds `p_seed=0.03125`) |

---

## 2. Master Summary Gate Table (All 17 Pre-Registered Experiments)

| Experiment | Input Modality | Key Empirical Outcome | Status |
| :--- | :--- | :--- | :---: |
| **Exp 1.1 Continuity & Purity** | Full System + Static AST Audit | AST violations=0 (672 files), 10-tenant leaks=0 | **PASS** |
| **Exp 1.2 Continual Memory** | Text/Relational Interface | Cold subprocess base=1.0, rev=1.0, query=0.0035 ms, disk=0.1159 MB | **PASS** |
| **Exp 1.3 Scope & Abstention** | Text/Relational Interface + Capability Matrix | 0% untaught fabrication (100% calibrated abstention) vs. pretrained LLM trivia recall documented | **PASS** |
| **Exp 2.1 Misinformation & OOD** | Text/Relational + Epistemic Interface | Defense=1.0 vs lesion=0.29 (p<1e-6), OOD fab=0.0, ECE=0.0887 | **PASS** |
| **Exp 2.2 Counterfactual Isolation** | Unified Cognitive State / Text Interface | Intact real bleed=0.0 vs. lesion=1.0 (p<1e-6) | **PASS** |
| **Exp 2.3 Causal Agency do(a)** | Embodied Action-Cue Loop | True causal=1.0, Noisy-TV dwell=0.0 vs passive=0.0/0.333 | **PASS** |
| **Exp 3.1 Acuity & White Noise** | Unified Embodied Pixels + 16 kHz Audio | Vis +0.3505, Aud +0.4956, vis drift=0.0, aud noise floor=0.000532 | **CHECK** |
| **Exp 3.2 Physical Permanence** | Unified Embodied Pixels + Continuous Physics | VoE delta=+0.12111 (trial dz=1.003 p=0.0001; seed dz=3.41 p_seed=0.03125), occluded recall=1.0 | **PASS** |
| **Exp 3.3 Pixel-Only Sally-Anne** | Unified Embodied Pixels + 16 kHz Audio + Proprioception | False-belief div=0.5859 vs 0.0 (trial dz=2.13 p=0.0001; seed dz=6.30 p_seed=0.03125), occlusion acc=0.71 | **CHECK** |
| **Exp 3.4 Noisy Speech & Cocktail** | Streaming 16 kHz Binaural Audio + Vision | Self-echo cut=0.9142, -5dB/0dB p=0.0001, cocktail p=0.0001 (pitch cosine cliff noted) | **CHECK** |
| **Exp 3.5 Force-Field & 720p** | Unified Embodied Pixels + Proprioception | 45°/90° recovery=1.0 vs 0.001 to 0.0035 frozen, unseen glyph cut=-30.13% (trial dz=1.307 p=0.0001; seed dz=3.32) | **PASS** |
| **Exp 4.1 Constructed SOV/VSO** | Raw Symbol/Frame Stream | 1-shot=1.0, 4-arg=0.97 (p=1.26e-29), SVO/SOV/VSO spread=0.0 | **PASS** |
| **Exp 4.2 Dual-Agent Communication** | Dual-Agent Referential Signal Stream | Held-out acc=1.0 vs. control=0.0, TopSim=0.8887 | **PASS** |
| **Exp 4.3 BabyLM 1M Unsegmented** | Raw Unsegmented UTF-8 Byte Stream | BPC=2.4101 vs. Unigram=4.2097, Bigram=3.3047, Trigram=2.5184 | **PASS** |
| **Exp 4.4 5 Classic Books** | Whole-Book UTF-8 Text Stream | Surprisal=9.7042 beats Unigram/Bigram/Shuffled (lower mean than Trigram); single-pass No-Sleep=9.6982 (p=0.867) | **CHECK** |
| **Exp 5.1 Multi-Night Compression** | Unified Embodied Pixels + 16 kHz Audio + Proprioception | Retention=1.0 vs NoSleep=0.75/Noise=0.0, state=14.445 MB (224.8x), save/load diff=0.0 | **PASS** |
| **Exp 5.2 8-Factor Lesion Matrix** | Unified Embodied Multi-Subsystem Causal Audit | 8/8 subsystems significant (trial Holm-Bonferroni p_adj=0.0008 < 0.05; 5/5 blind seeds p_seed=0.03125) | **PASS** |
| **Exp 5.3 Resolution & Energy** | Multi-Resolution Native Visual + Living-Moment Hardware Telemetry | 720p CUDA=20.615 ms (127.9 MB/s), parity=2.220446049250313e-16, living CPU=6.711 ms, 12438.57 Q/J (qps/W) | **PASS** |

---

## 3. Complete 8-Factor Black-Box Causal Lesion Matrix (`Exp 5.2`)

| Subsystem | Target Metric | Intact | Lesioned | Paired Delta (95% CI) | Seeds | `p_raw` (Trial) | `p_holm_adj` | Sig |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Cross-modal attention bottleneck** | Binaural orient gaze x | `0.7381` | `0.5` | `+0.2381` (`N/A (zero_var)`) | `5/5` | `0.0001` | **`0.0008`** | **PASS** |
| **Phase-locked audiovisual binding** | Cross-modal binding gain | `0.3093` | `0.0` | `+0.3093` (`[0.3091, 0.3094]`) | `5/5` | `0.0001` | **`0.0008`** | **PASS** |
| **Reafferent self-echo cancellation** | Self-echo suppression ratio | `0.9095` | `0.0` | `+0.9095` (`[0.9062, 0.9123]`) | `5/5` | `0.0001` | **`0.0008`** | **PASS** |
| **Top-down auditory expectation** | 0 dB speech cosine similarity | `0.9974` | `0.9293` | `+0.0681` (`[0.036, 0.1089]`) | `5/5` | `0.0001` | **`0.0008`** | **PASS** |
| **Compositional motor primitives** | Unseen glyph trace error | `0.0115` | `0.0194` | `+0.0079` (`[0.0067, 0.0088]`) | `5/5` | `0.0001` | **`0.0008`** | **PASS** |
| **Perspective-separated belief tracking** | False-belief divergence | `0.6523` | `0.0` | `+0.6523` (`[0.5536, 0.7588]`) | `5/5` | `0.0001` | **`0.0008`** | **PASS** |
| **Circadian sleep consolidation** | Held-out story surprisal (bpt) | `8.0321` | `8.1154` | `+0.0833` (`[0.0731, 0.0939]`) | `5/5` | `0.0001` | **`0.0008`** | **PASS** |
| **Smooth visual pursuit** | Moving target pursuit ticks | `7.0` | `0.0` | `+7.0000` (`N/A (zero_var)`) | `5/5` | `0.0001` | **`0.0008`** | **PASS** |

---

## 4. Transparent Boundary Disclosures (`4` `CHECK` Rows — Zero Threshold Weakening)

1. **`Exp 3.1` Auditory Noise Floor:** Visual white-noise drift was `0.0` across `5/5` seeds with `0` spurious objects; `4/5` seeds had `0.0` auditory drift while `1/5` seed (`927499`) recorded a `0.000532` auditory noise floor above a strict `0.0` check.
2. **`Exp 3.3` 100-Room Randomized Sally-Anne Occlusion:** False-belief divergence strongly outperformed the egocentric lesion (`0.5859` vs. `0.0`, trial `dz = 2.13`, `p = 0.0001`; seed `dz = 6.30`, `p_seed = 0.03125`), while line-of-sight occlusion accuracy across `100` randomized 2.5D room geometries reached `71.0%` (`29/100` extreme layouts leaked partial updates).
3. **`Exp 3.4` Pitch/Rate Acoustic Saturation at 20 Words:** Self-echo cancellation (`91.42%`), noisy speech restoration down to `-5 dB` (`p = 0.0001`), and cocktail-party separation (`p = 0.0001`) all cleared cleanly, while raw acoustic prototype cosine similarity saturated near `0.999` (`0.9985` vs `0.9992`) under extreme pitch/rate scaling across `20` words.
4. **`Exp 4.4` Single-Pass Whole-Book Sleep Parity:** `earthos` (`9.7042 bpt`) beat Unigram (`9.8739`, `p = 0.0001`), Bigram (`9.7165`, `p = 0.0121`), and Shuffled (`10.2471`, `p = 0.0001`) and was lower than Trigram (`9.9284`, non-overlapping CIs), with no significant single-pass gap vs. `sleep_deprived` (`9.6982`, `p = 0.867`). Sleep consolidation's causal effect appears on delayed multi-night retention (`Exp 5.1`: `100%` vs. `75%`) and multi-epoch story consolidation (`Exp 5.2`: `p_adj = 0.0008`).

---

## 5. Open Research Targets

- Improve line-of-sight occlusion accuracy across extreme randomized 2.5D room geometries (`Exp 3.3`, currently `71.0%`).
- Improve pitch- and rate-invariant acoustic feature contrast across larger multi-word vocabularies (`Exp 3.4`).
- Evaluate real human `.wav` child-directed speech, naturalistic `720p` video streams, longer multi-day continuous runs, and 3D physical environments.
