# JAK2 Inhibitor Discovery: GenMol and Similarity-Based Screening

**An evidence-based computational case study of molecular design constraints**

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB) ![Docking](https://img.shields.io/badge/Docking-AutoDock%20Vina-087f8c) ![MD](https://img.shields.io/badge/MD-AMBER%2022-475569) ![Target](https://img.shields.io/badge/Target-JAK2-24577a)

## Overview

Reproducibility materials for a single-target computational study using baricitinib (BARI) as the reference. The study investigates how non-equivalent molecular design constraints influence candidate selection and predicted binding energetics.

| GenMol | infiniSee Analog Hunter |
|---|---|
| Fragment-based discrete diffusion | ECFP4/Tanimoto similarity search |
| Hard SMARTS core retention | Soft core-similarity query |
| QED-guided generation | Enamine Screening Collection |
| 40 unique molecules; 11 shared across three runs | 4,736,969 compounds searched |

## Computational workflow

```mermaid
flowchart TD
 A[Baricitinib reference core] --> B[GenMol: hard SMARTS constraint]
 A --> C[infiniSee: soft similarity constraint]
 B --> D[40 unique molecules; 11 shared]
 C --> E[4.7 million compounds searched]
 D --> F[MACCS analysis and candidate selection]
 E --> F
 F --> G[AutoDock Vina: GM1, GM2, IS1 and BARI]
 G --> H[GM1 and BARI only]
 I[AlphaFold full-length JAK2 model] --> J[Triplicate 200 ns MD per complex]
 H --> J
 J --> K[MM/GBSA and MM/PBSA]
 classDef gen fill:#e0f2f1,stroke:#087f8c,color:#12343b
 classDef screen fill:#e8eff8,stroke:#527ba5,color:#12343b
 class B,D gen
 class C,E screen
```

## Key results

### Molecular docking

![Docking scores for BARI, GM1, GM2 and IS1](pics/jak2-docking.png)

Docking used the JAK2 JH1 crystal structure (PDB: [6WTO](https://www.rcsb.org/structure/6WTO)). GM1 approached the reference docking score. Eleven of the thirteen candidates in the combined MACCS ranking originated from GenMol, consistent with enforced core retention.

### MD-based binding energetics

![Mean MM/GBSA and MM/PBSA binding energy estimates](pics/jak2-energetics.png)

| Method | ΔΔG (GM1 − BARI), kcal/mol | p-value |
|---|---:|---:|
| MM/GBSA | +28.76 | <0.0001 |
| MM/PBSA | +10.14 | 0.087 |

Charts show reported means only. Three independent 200 ns simulations were performed per complex (1.2 μs total). MM/GBSA favored BARI; the MM/PBSA difference was not statistically significant.

> Similar docking scores did not translate into equivalent MD-based binding energy estimates for GM1 and BARI.

## Repository structure

| Directory | Materials |
|---|---|
| `Docking/` | Docking materials |
| `GenMol/` | Generation inputs and outputs |
| `infiniSee/` | Similarity screening materials |
| `MD/` | Molecular dynamics materials |
| `Plots/` | Analysis plots |
| `Poses/` | Binding poses |
| `Software/` | Supporting software |
| `pics/` | Illustrations |
| `pymol/` | Molecular visualization |
| `scripts/` | Analysis scripts |
| `substructure/` | Substructure analysis |

## Getting started

```bash
git clone https://github.com/virtualscreenlab/JAK2-study-using-GenMol.git
cd JAK2-study-using-GenMol
pip install rdkit pandas numpy matplotlib seaborn scipy
```

External tools include GenMol, infiniSee Analog Hunter 6.0, AutoDock Vina, AMBER 22, AmberTools and PyMOL. GenMol was accessed via an external web interface; its model weights and implementation are not included. Complete reproduction may require external software licenses and access to the original compound library.

## Scientific scope

This is not a controlled head-to-head benchmark of algorithm classes. QED is an internal GenMol optimization diagnostic, and MACCS similarity is sensitive to core retention. Only GM1 and BARI underwent MD, so the simulations do not compare the two screening branches directly. Predicted binding energies do not establish experimental inhibitory potency or selectivity.

## Associated manuscript

**Scaffold Decoration and Library Screening Under Different Constraint Strategies: A Computational Case Study of Generative AI and Similarity-Based Screening for JAK2 Inhibitor Discovery**

Sergey Shityakov, Viktoria Feoktistova, Carola Y. Förster, Ekaterina V. Skorb and Thomas Dandekar.

## Research group

**[Virtual Screen Lab](https://github.com/virtualscreenlab)** — Virtual Laboratory for Rational Drug Design and Discovery at the Blood–Brain Barrier, supervised by Prof. Dr. Sergey Shityakov, MD, PhD.

Third-party software and datasets remain subject to their respective licensing terms.
