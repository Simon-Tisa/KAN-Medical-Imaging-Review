<a href="https://simon-tisa.github.io/KAN-Medical-Imaging-Review/"><img src="assets/figures/hero_banner.svg" width="100%" alt="KAN-MedIA Evidence Atlas · 138 medical imaging studies" /></a>

**[Open the interactive atlas ↗](https://simon-tisa.github.io/KAN-Medical-Imaging-Review/)** · [Paper](https://doi.org/10.1016/j.compmedimag.2026.102827) · [Tables S1–S4](data/) · [Study catalog](docs/CATALOG_138_STUDIES.md) · [简体中文](README_zh.md)

## A review of Kolmogorov–Arnold networks for medical image analysis

**Jieyun Bai**<sup>1,&#42;</sup> · **Zhongguo Cai**<sup>1</sup> · Rongshun Yang · Karim Lekadir · Shuo Li<sup>&#42;</sup><br>
¹ Jieyun Bai and Zhongguo Cai contributed equally. &#42; Corresponding authors.<br>
*Computerized Medical Imaging and Graphics* · 136 (2026) 102827 · [doi:10.1016/j.compmedimag.2026.102827](https://doi.org/10.1016/j.compmedimag.2026.102827)

**How much of a model’s improvement comes from the KAN itself?** Of 138 studies, 68 reported better overall performance. Only **28 of those 68** provided moderate evidence for the contribution of the KAN component. The remaining 40 changed other components at the same time or lacked a suitable control. No study met our strictest standard for isolating the effect.

| Research question | Explore the atlas |
| :--- | :--- |
| What supports each evidence grade? | [Filter 138 studies, inspect comparisons and export records](https://simon-tisa.github.io/KAN-Medical-Imaging-Review/#explorer) |
| How do KAN edge functions behave? | [Vary five basis families and compare them with fixed activations](https://simon-tisa.github.io/KAN-Medical-Imaging-Review/#sandbox) |
| What would a controlled study need? | [Plan comparisons and export a 16-item reporting checklist](https://simon-tisa.github.io/KAN-Medical-Imaging-Review/#advisor) |

<details>
<summary>View Figure 4 and the evidence synthesis</summary>

<div align="center">
  <img src="assets/paper_figures/fig4_review_overview.png" alt="Fig. 4 — KANs in medical imaging: from representation theory to modular integration, evaluation, and future roadmap" width="100%" />
  <p><em><strong>Fig. 4 (Overview):</strong> Five core pillars of this review—from representation theory and modular KAN integration (A–D) to task-level evidence, normative evaluation/interpretability/deployment criteria, and testable research priorities. Illustrative thumbnails adapted from public datasets BreastMNIST/MedMNIST (CC BY 4.0), BUSI (CC BY 4.0), and Brain Tumor MRI (CC0). Reproduced from Bai et al., Comput. Med. Imaging Graph. 136 (2026) 102827, © 2026 Elsevier Ltd.</em></p>
</div>

### Evidence synthesis

- **Auditable Evidence Reconstruction (`5,108 → 138`)**: From `5,108` raw records across Crossref, Europe PMC, arXiv, and OpenAlex (`3,029` unique records screened in [`Table S4`](data/S4_title_abstract_screening_ledger.csv); `162` reports tracked in [`Table S2`](data/S2_report_level_screening_ledger.csv)), **`138` independent studies** met strict medical-imaging eligibility (`127` **Tier A** direct image/volume/signal inputs; `11` **Tier B** image-derived quantitative/graph representations).
- **Headline Claims ≠ Isolated KAN Effect**: While `68 / 138` studies reported favorable whole-model outcomes (`30` mixed/trade-off, `4` unfavorable/null, `36` indeterminate), **zero (`0 / 138`) satisfied Category A** (complete resource-controlled factorial comparison). Only `48` provided **Moderate (`Cat. B`)** KAN-specific evidence, while `46` were confounded by simultaneous attention/Mamba/loss co-modifications (**`Cat. C`**) and `44` lacked defensible attribution (**`Cat. D`**).
- **Bounded Module > Full Backbone Replacement**: Current empirical evidence supports KAN **chiefly as a task-dependent functional module** for controlled testing within established CNN, Transformer, state-space, or physics-informed pipelines—rather than as a universally superior replacement for mature backbones.
- **Inspectable Curves ≠ Clinical Explainability**: Learnable 1D edge functions provide *functional transparency*, but *model interpretability* and *clinical explainability* require empirical proof of numerical fidelity, multi-seed stability, calibration, and workflow utility.

</details>

## Run locally

Open `docs/index.html` directly or run `python3 -m http.server 8000 -d docs` from the repository root and visit `http://localhost:8000`. The bilingual atlas works offline with light and dark themes. The checklist tracks reporting completeness. Evidence grades require a separate review of each study’s methods and results.

---

## 1. Evidence Reconstruction & Quantitative Synthesis (`n = 138`)

<table>
  <tr>
    <td width="52%" align="center">
      <img src="assets/paper_figures/fig3_evidence_composition.png" alt="Fig. 3 — Composition of the 138-study strict evidence set" width="100%" />
      <br /><sub><strong>Fig. 3:</strong> Inner ring: input-scope tiers (Tier A 127, Tier B 11); outer ring: primary medical imaging tasks.</sub>
    </td>
    <td width="48%" align="center">
      <img src="assets/paper_figures/fig2_publication_trend.png" alt="Fig. 2 — Included KAN medical-imaging studies by publication year" width="100%" />
      <br /><sub><strong>Fig. 2:</strong> First eligible public report year (2024: 14, 2025: 107, 2026 through Feb 28: 17).</sub>
    </td>
  </tr>
</table>

<div align="center">
  <img src="assets/figures/attribution_synthesis.svg" alt="Cross-Tabulated Audit Synthesis from Supplementary Table S1" width="100%" />
</div>

<details>
<summary><strong>Click to expand Fig. 1 — Complete PRISMA-Style Retrospective Evidence Reconstruction Flow (5,108 → 138)</strong></summary>
<br />
<div align="center">
  <img src="assets/paper_figures/fig1_prisma_flow.png" alt="Fig. 1 — PRISMA-style flow diagram" width="82%" />
</div>
</details>

### Two-Axis Evidence Evaluation Rules

To prevent favorable full-model metrics from being misread as causal proof that KAN caused the gain, every study in [`data/S1_study_level_evidence_matrix.csv`](data/S1_study_level_evidence_matrix.csv) is coded along **two orthogonal axes**:

| KAN-Specific Contribution Evidence | Count | Operational Criterion |
| :--- | :---: | :--- |
| **Category A — Strong** | **`0`** | Factorial or strictly parameter- & compute-matched repeated comparison isolating the KAN component. |
| **Category B — Moderate** | **`48`** | Matched component replacement or focused KAN removal ablation within the same host scaffold (incomplete budget matching permitted). |
| **Category C — Weak / Compound** | **`46`** | KAN introduced alongside material co-modifications (attention, Mamba/SSM blocks, multiscale fusion, or loss changes) without isolating KAN. |
| **Category D — Insufficient** | **`44`** | No defensible KAN-specific contrast recoverable, non-equivalent baselines, or unresolved reporting inconsistencies. |

---

## 2. Foundations & Four Modular Integration Paradigms (`A–D`)

<div align="center">
  <img src="assets/paper_figures/fig7_pipeline_integration.png" alt="Fig. 7 — Schematic KAN integration points in medical-imaging pipelines" width="100%" />
  <p><em><strong>Fig. 7:</strong> Schematic insertion points (A–D) of KAN modules across an end-to-end medical-imaging pipeline.</em></p>
</div>

<table>
  <tr>
    <td width="46%" align="center">
      <img src="assets/paper_figures/fig5_mlp_vs_kan.png" alt="Fig. 5 — Conceptual comparison between MLP and KAN" width="100%" />
      <br /><sub><strong>Fig. 5:</strong> Node-wise fixed activations (MLP) vs. edge-wise learnable 1D basis functions φ(x) (KAN).</sub>
    </td>
    <td width="54%" align="center">
      <img src="assets/paper_figures/fig6_kan_variants_streams.png" alt="Fig. 6 — Representative KAN variants and medical-imaging application streams" width="100%" />
      <br /><sub><strong>Fig. 6:</strong> Methodological streams (efficiency, basis design, vision hybrids) bridging to medical application streams A–D.</sub>
    </td>
  </tr>
</table>

| Code | Modular Integration Mechanism | Studies (`n=138`) | Dominant Medical Tasks | Representative Architectures | Primary Methodological Caution |
| :---: | :--- | :---: | :--- | :--- | :--- |
| **A** | **Backbone-Level Fusion** | `33` (`23.9%`) | Segmentation (`20`), Classification (`9`), Recon (`3`), Reg (`1`) | `MedViT V2`, `MedKAN`, `KACNet`, `MSFKAN`, `DEQ-KAN`, `GhostKMNet` | Repeated high-res basis evaluations inflate memory/latency; requires compute-matched controls. |
| **B** | **Bottleneck / Token-Level Fusion** | `84` (`60.9%`) | Segmentation (`48`), Classification (`25`), Recon (`6`), Other (`5`) | `U-KAN`, `KM-UNet`, `KEU-Net`, `UKAN-EP`, `MedVKAN`, `Semi-KAN`, `UNETVL` | Most tractable testbed, but compound Mamba/attention hybrids must ablate KAN separately. |
| **C** | **Physics-Informed & INR Modules** | `6` (`4.3%`) | Registration (`2`), Recon (`2`), CEST Quantification (`2`) | `CEST-LKAN`, `KAN-INR`, `KAN-IDIR`, `TC-KANRecon`, `Chebyshev-KAN` | Test domain-specific bases (e.g., Lorentzian/Jacobi) against both generic splines and MLP-INRs. |
| **D** | **Task-Specific Functional Heads** | `15` (`10.9%`) | Classification (`11`), Outcome/Survival (`2`), Fusion/Quant (`2`) | `CoxKAN`, `SBTAYLOR-KAN`, `KACQ-DCNN` | Symbolic/edge curves on latent features are hypothesis-generating, not clinically validated explanations. |

👉 **Browse all 138 studies with clickable DOIs/arXiv links, modalities, directions, and evidence grades in [`docs/CATALOG_138_STUDIES.md`](docs/CATALOG_138_STUDIES.md).**

---

## 3. Experimental Design & Normative Reporting Framework

<div align="center">
  <img src="assets/paper_figures/fig8_hypothesis_selection_map.png" alt="Fig. 8 — Hypothesis-selection map for controlled KAN studies in medical imaging" width="96%" />
  <p><em><strong>Fig. 8:</strong> Hypothesis-selection map guiding controlled study design and baseline selection across data regimes and transparency priorities.</em></p>
</div>

### Four-Part Minimum Reporting Standard for Future Medical-Imaging KAN Studies

1. **Data & Patient-Level Task Performance**: Disclose patient, volume/image, and center counts; enforce patient-level splits; report uncertainty intervals (multi-seed SD or CIs); include external-center validation when claiming generalization.
2. **Isolated KAN-Specific Contribution**: Include a fixed-activation control (`MLP`/`CNN`) and a KAN-only replacement under matched channels, depth, training schedule, and parameter/FLOP budgets; report basis family, grid/knots $G$, order $p$, initialization, and regularization.
3. **Reliability, Calibration & Curve Stability**: Report a proper scoring rule (Brier score) + Expected Calibration Error (`ECE`); evaluate uncertainty against observed errors; test extracted edge curves or symbolic formulas for numerical fidelity and cross-seed stability.
4. **Hardware Resources & Reproducibility**: Separate trainable parameters, FLOPs/MACs, peak training/inference VRAM, and warmed-up latency/throughput on specified hardware and numerical precision; release code, split manifests, and seeds.

---

## Repository structure and reproducibility

With Python 3.9 or later, the command below rebuilds portal data, the catalog and SVGs from Tables S1–S4. The public build reuses the included PNGs for published figures. Re-rendering those figures requires the original `LATEX_SOURCE_FLAT.zip` archive (not distributed here) and Swift with PDFKit on macOS. See the [figure renderer](scripts/render_paper_figures.py).

```text
├── README.md                        # English documentation
├── README_zh.md                     # Chinese companion documentation (中文版说明)
├── CITATION.cff                     # Native GitHub "Cite this repository" metadata
├── assets/
│   ├── paper_figures/               # High-DPI Retina PNGs rendered from original vector figures (Figs. 1–8)
│   └── figures/                     # GitHub banner & complementary Table S1 cross-tabulation SVGs
├── data/                            # Extracted auditable supplementary ledgers (Tables S1–S4)
│   ├── README.md                    # Column-level codebook for S1–S4
│   ├── S1_study_level_evidence_matrix.csv        # 138 independent studies (25 fields)
│   ├── S2_report_level_screening_ledger.csv      # 162 full-text/report audit decisions
│   ├── S3_exact_search_strategies.csv            # 7 reproducible API queries (5,108 records)
│   └── S4_title_abstract_screening_ledger.csv    # 3,029 unique records screened at T/A
├── docs/                            # Zero-dependency GitHub Pages interactive portal
│   ├── index.html                   # Bilingual (EN/中文) interactive web application
│   ├── CATALOG_138_STUDIES.md       # Complete Markdown index of all 138 included studies
│   └── assets/                      # Self-contained CSS, vanilla JS, figures, and built JSON/JS data
└── scripts/                         # Build scripts
    ├── build_portal_data.py         # Builds docs/assets/data/* and CATALOG_138_STUDIES.md
    ├── render_paper_figures.py      # Renders vector PDFs -> high-DPI PNGs via macOS PDFKit
    ├── generate_figures.py          # Generates GitHub banner & Table S1 cross-tabulation SVGs
    └── build_all.py                 # Rebuilds data and SVGs, then syncs paper figures
```

```bash
python3 scripts/build_all.py
```

---

## Citation

If this review, modular taxonomy, auditable evidence matrix (`S1–S4`), or reporting checklist is useful for your research, please cite our paper:

```bibtex
@article{bai2026kan_review,
  title   = {A review of {Kolmogorov--Arnold} networks for medical image analysis},
  author  = {Bai, Jieyun and Cai, Zhongguo and Yang, Rongshun and Lekadir, Karim and Li, Shuo},
  journal = {Computerized Medical Imaging and Graphics},
  volume  = {136},
  pages   = {102827},
  year    = {2026},
  issn    = {0895-6111},
  doi     = {10.1016/j.compmedimag.2026.102827},
  url     = {https://doi.org/10.1016/j.compmedimag.2026.102827}
}
```

---

## Acknowledgments & Rights Notice

Supported by the National Natural Science Foundation of China (Grant No. `62671274`), the Natural Science Foundation of Guangdong Province (`2025A1515220071`), the Guangzhou Science and Technology Planning Project (`2025B03J0127`), and the European Research Council (ERC) under the Horizon Europe AIMIX Project (Grant Agreement No. `101044779`).

- **License & Copyright Scope**: Portal source code, scripts, and custom SVG charts are released under the [MIT License](LICENSE). Underlying screening and evidence ledgers (`data/S1–S4`) are shared openly in accordance with the article's Data Availability statement. Article figures in `assets/paper_figures/` (`Figs. 1–8`) are reproduced from [Bai et al., *Computerized Medical Imaging and Graphics* 136 (2026) 102827](https://doi.org/10.1016/j.compmedimag.2026.102827) (`© 2026 Published by Elsevier Ltd. All rights reserved.`) for non-commercial scholarly introduction and are **excluded** from the MIT License; illustrative public-dataset thumbnails in Figs. 4 & 7 credit BreastMNIST/MedMNIST (Yang et al., 2023, CC BY 4.0), BUSI (Al-Dhabyani et al., 2020, CC BY 4.0), and Brain Tumor MRI (Bhuvaji et al., 2020, CC0).
- **Correspondence**: Please refer to the [official ScienceDirect article page](https://doi.org/10.1016/j.compmedimag.2026.102827) for corresponding author contact details.
