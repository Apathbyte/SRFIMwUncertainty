# Uncertainty-Aware Frequent Itemset Mining via Robust Temporal Support and Exact Pruning

Implementation and empirical evaluation of **Shift-Resilient Apriori (SR-Apriori)** and **Shift-Resilient FP-Growth (SR-FP)**—uncertainty-aware extensions of classical Apriori and FP-Growth that combine window-wise Wilson lower confidence bounds with temporal quantile aggregation and exact count-based pruning.

**Authors:** Bidhan Thapa, Vikas Saahil
**Affiliation:** Algoma University (Department of Computer Science and Mathematics / Faculty of Computer Science and Technology) & NORDIK Institute, Sault Ste. Marie, ON, Canada 
---

## Overview

Classical frequent itemset mining relies on pooled transactional support, which can mask temporal instability and finite-sample uncertainty. This framework introduces a conservative temporal support measure $R_{q,\gamma}(X)$ defined as the discrete $q$-quantile of window-wise one-sided Wilson lower confidence bounds.

Because $R_{q,\gamma}(X)$ satisfies **robust downward closure**, we derive three exact pruning mechanisms—branch pruning, a necessary global count floor ($B$), and early optimistic rejection—and integrate them directly into:

- **SR-Apriori:** Level-wise bitset-intersection mining with global count filtering and partial-window early rejection.
- **SR-FP:** Window-vector FP-tree pattern growth with header qualification and conditional-tree pruning.

Both integrated miners guarantee **exact output agreement** with complete same-objective post-filtering baselines.

---

## Key Empirical Findings

Across **2,385 primary mining executions** (553 computational, 1,216 transaction corruption, and 616 distribution-shift runs) spanning four real-world datasets and a synthetic population:

| Metric / Benchmark | Result |
| :--- | :--- |
| **Exactness** | 100% output agreement across all 59 computational configurations, 304 corruption conditions, 154 shift conditions, and 145 exhaustive oracle checks |
| **SR-Apriori Speedup** | **1.48×** geometric mean speedup over complete post-filtering (up to **5.06×** on Online Retail II) |
| **SR-FP Speedup** | **1.57×** geometric mean speedup over complete post-filtering (up to **3.22×** on Online Retail II) |
| **Memory Reduction** | ~38% lower peak RSS for SR-FP on Online Retail II (154.71 MiB vs. 249.39 MiB) |
| **Scalability** | Scales to **340,183 transactions** (Accidents dataset) within resource bounds |
| **Controlled Distribution Shift** | Full-set future persistence improves from **81.77% → 90.84%** (+9.07 pp), narrowing to **+1.70 pp** under matched discovery budgets |
| **Chronological Holdout** | Online Retail II reserved top-100 persistence: **95%** (Classical) vs. **94%** (Robust) |
| **Corruption Recovery** | No overall F1 improvement across corruption regimes; window-dependent deletion degrades robust recovery |

*Takeaway:* Integrating Wilson-quantile qualification into Apriori and FP-Growth delivers substantial exact computational gains, while improved future persistence remains distribution-dependent.

---

## Datasets

| Dataset | Reference / Max $N$ | Thresholds ($\theta / \tau$) | Max Length ($l$) | Source |
| :--- | :---: | :---: | :---: | :--- |
| **Online Retail II** | 23,575 / 23,575 (train) | 0.010 / 0.005 | 4 | UCI ML Repository |
| **FIMI Retail** | 20,000 / 88,162 | 0.020 / 0.015 | 3 | FIMI Repository |
| **Mushroom** | 8,124 / 8,124 | 0.300 / 0.250 | 3 | FIMI Repository |
| **Accidents** | 20,000 / 340,183 | 0.400 / 0.350 | 3 | FIMI Repository |
| **Synthetic** | 20,000 / 100,000 | 0.120 / 0.100 | 3 | Analytic generator |

*Note: Raw datasets are excluded from version control via `.gitignore`. Download Online Retail II from the [UCI Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii) and Retail/Mushroom/Accidents from the [FIMI Repository](https://www.cs.rpi.edu/~zaki/Workshops/FIMI/data/).*

---

## Environment & Reproduction

- **Python:** 3.13+
- **Execution:** Isolated worker processes with deterministic seeding and SHA-256 input/output manifest verification.

```bash
# 1. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate  # On Windows: .venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt
