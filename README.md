# JAK2 Inhibitor Study Using GenMol — Reproducibility Materials

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![AMBER](https://img.shields.io/badge/AMBER-22-red.svg)](https://ambermd.org/)

## Overview

This repository contains the data, inputs, and analysis scripts for our comparative study evaluating AI-driven molecular generation against classical fingerprint-based virtual screening for discovering novel JAK2 inhibitors. The study compares **GenMol** (discrete diffusion-based de novo generation) with **infiniSee Analog Hunter** (ECFP4/Tanimoto screening of 4.7 million compounds), using baricitinib (BARI) as a reference scaffold.

**GenMol is developed by NVIDIA (Lee et al. 2025) and was used as provided via the NVIDIA API.** It is not included in, or developed by, this repository; the `GenMol/` directory contains only inputs and generated outputs.

### Key Findings

- AI-generated molecules showed high drug-likeness (QED 0.52–0.88), reported as an internal generation diagnostic rather than as a comparison against classical screening
- AI-generated molecules dominated the MACCS-based ranking (11 of 13 top compounds), a direct consequence of the hard core constraint rather than evidence of superior performance
- The top AI candidate (GM1) achieved a better docking score (−8.2 kcal/mol) than the best classical hit (−6.3 kcal/mol); this reflects the hard core constraint rather than an inherent advantage of the AI method
- MD simulations revealed weaker thermodynamic stability for AI-generated candidates relative to the reference
- Constraint strategy dominated the early-stage metrics examined; rigorous biophysical validation remains essential

## Requirements

### Core Dependencies

```bash
# Python packages
pip install rdkit pandas numpy matplotlib seaborn scipy

# Docking
# AutoDock Vina 1.2.3 or higher

# Molecular Dynamics
# AMBER 22 (commercial license required)
# Alternatively: GROMACS 2023+ (open-source)

# Virtual Screening
# infiniSee Analog Hunter 6.0 (commercial)
