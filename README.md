<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-banner-light.svg">
    <img alt="PSG Data Prepare — Unified Public PSG Preprocessing Pipelines" src="assets/hero-banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <em>Unified preprocessing scripts converting multi-source public polysomnography (PSG) sleep datasets into standardized deep-learning formats with clearer logging and reproducibility.</em>
</p>

<p align="center">
  <strong>English</strong> &nbsp;/&nbsp; <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cohorts-5%20Public%20PSG%20Datasets-3A3A3C?style=flat&labelColor=1D1D1F" alt="5 Public PSG Datasets">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-3A3A3C?style=flat&labelColor=1D1D1F" alt="Apache-2.0 License"></a>
  <a href="https://github.com/XingXingYuoos/PSGPrep"><img src="https://img.shields.io/badge/Next--Gen%20PyPI-PSGPrep%20(sleep--kit--psg)-0071E3?style=flat&labelColor=1D1D1F" alt="Next-Gen PyPI PSGPrep"></a>
</p>

> **Looking for a packaged PyPI pipeline covering 22 cohorts?** See the actively maintained successor **[PSGPrep (`sleep-kit-psg`)](https://github.com/XingXingYuoos/PSGPrep)** featuring YAML dataset profiles, deterministic pairing, QC provenance, and automated CI.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
    <img src="assets/divider-light.svg" width="100%" alt="">
  </picture>
</p>

## Overview

Building on existing open-source PSG preparation workflows, this repository addresses common cross-cohort friction points with targeted optimizations: clearer structured logging, improved format compatibility and reproducibility, and clean per-cohort preprocessing &amp; sequence-splitting scripts.

## Included Cohort Pipelines

| Cohort | Directory | Scripts |
|---|---|---|
| **SHHS1** | `PSG_data_prepare/SHHS1/` | `prepare_SHHS1.py` |
| **Sleep-EDF** | `PSG_data_prepare/sleepedf/` | `prepare_sleepedf_c.py`, `prepare_sleepedf_t.py`, `sequences_split_c.py`, `sequences_split_t.py` |
| **ISRUC (1 / 2 / 3)** | `PSG_data_prepare/ISRUC/` | `prepare_ISRUC_1.py`, `prepare_ISRUC_2.py`, `prepare_ISRUC_3.py`, `sequences_split_ISRUC_1.py`, `edf.py` |
| **HMC** | `PSG_data_prepare/HMC/` | `prepare_HMC.py` |
| **PhysioNet 2018** | `PSG_data_prepare/physionet2018/` | `prepare_p2018.py`, `resample.py` |

## Usage &amp; Walkthrough

1. Clone the repository and configure your local input/output dataset roots inside the target cohort script under `PSG_data_prepare/<cohort>/`.
2. Run the corresponding `prepare_*.py` script (and `sequences_split_*.py` where provided) to generate standardized sequence and label arrays.
3. For step-by-step setup notes and environment details, see the companion Chinese tutorial: **[CSDN Usage Walkthrough ↗](https://blog.csdn.net/m0_70335361/article/details/151406787)**.

## License

Licensed under the **Apache License 2.0** — see [LICENSE](LICENSE). Source PSG datasets remain subject to their respective data-use agreements.
