# `earthoslab` Release 6.1 Evaluation Scorecard (Full 5-Blind-Seed Evaluation)

## Overview
- **Generated (UTC):** `2026-12-25T05:10:33Z`
- **System:** `earthos` Release 6.1 (`earthoslab`)
- **Reproducible Test Seeds:** `[975363, 772691, 379039, 105238, 333091]` (fixed SHA-256-derived from literal string, disjoint from dev & Release 6.0; plus historical regression seed `927499`)
- **Experiments:** `24` (`20` confirmatory, `1` continuity, `3` exploratory naturalistic media)
- **Disclosure Scope:** Black-box empirical evaluation; headline claims are sentence-bound to exact `(file, column, filter, agg)` while remaining numerals are corpus-matched against `benchmark_data/*.csv`.

## 1. Summary Empirical Outcomes

| Experiment | Primary Metric (Mean Across 5 Seeds Unless Noted) | Bound / Control |
| :--- | :---: | :---: |
| **Exp 1.2 Continual Memory (1,000 facts, single seed `975363`)** | base=`1.0`, rev=`1.0`, stale=`0.0` | `0.0034 ms`, `0.117 MB` |
| **Exp 1.3 Scope Boundary (R6.0 table carried over)** | fabrication=`0.0`, abstention=`1.0` | `per_probe_raw` (empty graph) |
| **Exp 2.1 Epistemic Trust** | defense=`1.0000`, ECE=`0.09` | lesion=`0.29` |
| **Exp 2.2 Counterfactual Isolation** | bleed=`0.0` | lesion=`1.0` |
| **Exp 2.3 Causal Agency** | lever_acc=`1.0` | Noisy-TV=`0.0` |
| **Exp 3.1 White-Noise Floor** | aud_drift=`0.0000`, vis_drift=`0.0000` | seed 927499=`0.0` |
| **Exp 3.2 Physical VoE** | voe_delta=`0.0493` | occluded=`1.0000` |
| **Exp 3.3 2.5D Occlusion** | 128p=`1.0000`, 256p=`1.0000`, HD=`1.0000` | ablated=`0.0400` (`n=5`/seed), dz=`6.7884` |
| **Exp 3.4.1 Auditory SNR & VTLN** | -5dB=`0.9924` vs `0.3518`, echo=`0.9142` | vtln_gap=`0.082` vs `0.0019` |
| **Exp 3.4.2 Real Human `.wav` (Exploratory)** | gap=`-0.0002`, top-1=`0.1258`, open-set=`-0.0059` | dsp_gap=`0.0066`, dsp_top-1=`0.2080` |
| **Exp 3.5 Motor Force-Field** | recovery=`1.0000` | frozen=`0.0021` |
| **Exp 4.1 Constructed Languages** | SVO/SOV/VSO=`1.0` (`8B`/`14B` also `1.0`) | TOST=`True` |
| **Exp 4.2 Kirby Dyad** | held_out=`1.0000`, TopSim=`0.8881` | control=`0.0000` |
| **Exp 4.3 BabyLM 1M Stream** | BPC=`2.4101` | trigram=`2.5184` |
| **Exp 4.4.2 Book Interference (`k=1`, `5/15` rows)** | B1 sleep=`7.0993` vs nosleep=`7.1221`, wake=`7.1353` | unseen B3 sleep=`6.9369` (all 15 rows B1=`7.3362`, spec<0 in `7/15`) |
| **Exp 4.5.1 Unified Neural Dialogue** | oov_abstain=`1.0000`, id=`0.9000`, babylm=`1.0000` | AURC=`0.232772`, ECE=`0.03` |
| **Exp 4.5.2 Cross-Modal Zero-Bigram (Diagnostic, FAIL)** | 1-hop=`0.3500`, 2-hop=`0.7000`, bouton=`0.1000` | ablated=`0.0500` |
| **Exp 5.1 50-Night Compression** | ratio=`229.01`, state=`13.9950 MB`, ret=`1.0000` | deprived=`0.7500`, noise=`0.0000` |
| **Exp 5.2 13-Factor Lesion Matrix** | **`8/13` significant** (gate=`FAIL`) | `5` non-sig (3 at `5/5` floor, 2 at `4/5` & `3/5`) |
| **Exp 5.3.1 Calm Step Ratio & Hardware** | step_ratio=`5.0000`, calm=`1.0000`, Q/GPU-board-J=`11980.3988` | `1080p_cuda`=`22.69 FPS`, `1080p_cpu`=`10.21 FPS` |
| **Exp 5.3.2 Real 720p/1080p `.mp4` (Exploratory)** | same=`0.9605`, diff=`0.9608`, top1=`0.1250` | rgb_top1=`1.0000` (degenerate) |
| **Exp 5.3.3 Real AV Binding (Exploratory)** | in_sync=`0.3764`, shifted=`0.4172` | reversed=`0.4740` |

## 2. Complete 13-Factor Black-Box Causal Lesion Matrix (`Exp 5.2`)

| Subsystem | Target Metric | Intact | Lesioned | Delta | `p_holm_adj` | Sig |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Cross-modal attention bottleneck** | Binaural orient gaze x | `0.7381` | `0.5` | `0.2381` | `0.0013` | `True` |
| **Phase-locked audiovisual binding** | Cross-modal binding gain | `0.3093` | `0.0` | `0.3093` | `0.0013` | `True` |
| **Reafferent self-echo cancellation** | Self-echo suppression ratio | `0.9095` | `0.0` | `0.9095` | `0.0013` | `True` |
| **Top-down auditory expectation** | 0 dB speech cosine similarity | `0.917` | `0.2689` | `0.6481` | `0.0013` | `True` |
| **Compositional motor primitives** | Unseen glyph trace error | `0.0134` | `0.0195` | `0.0062` | `0.0013` | `True` |
| **Perspective-separated belief tracking** | False-belief divergence | `0.6167` | `0.0` | `0.6167` | `0.0013` | `True` |
| **Circadian sleep consolidation** | Held-out story surprisal (bpt) | `8.0371` | `8.1154` | `0.0784` | `0.0013` | `True` |
| **Smooth visual pursuit** | Moving target pursuit ticks | `7.0` | `0.0` | `7.0` | `0.0013` | `True` |
| **Peripheral boundary completion** | 256x256 occlusion accuracy | `1.0` | `0.0333` | `0.9667` | `0.15625` | `False` |
| **Scale-covariant auditory contrast** | Same vs. diff word cosine gap | `0.0663` | `0.0019` | `0.0644` | `0.1875` | `False` |
| **Lateral cortical thought projection** | Zero-bigram cross-modal recall | `1.0` | `0.4` | `0.6` | `0.1875` | `False` |
| **Episode-boundary stop competition** | Clause-stop F1-surrogate score (len 4.0 vs 13.0, eps 0.000 vs 0.000) | `0.9143` | `0.3092` | `0.6051` | `0.15625` | `False` |
| **Phonological corollary-discharge anti-echo** | Multi-stem echo-free novel continuation rate | `1.0` | `0.0667` | `0.9333` | `0.15625` | `False` |
