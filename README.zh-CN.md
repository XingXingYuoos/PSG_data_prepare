<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-banner-light.svg">
    <img alt="PSG Data Prepare · 公开 PSG 数据集统一格式预处理脚本" src="assets/hero-banner-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <em>面向多源公开多导睡眠图（PSG）数据集的统一格式预处理脚本集合，优化日志可读性、跨格式兼容性与可复现性。</em>
</p>

<p align="center">
  <a href="README.md">English</a> &nbsp;/&nbsp; <strong>简体中文</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Cohorts-5%20Public%20PSG%20Datasets-3A3A3C?style=flat&labelColor=1D1D1F" alt="5 个公开睡眠数据集">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-3A3A3C?style=flat&labelColor=1D1D1F" alt="Apache-2.0 许可"></a>
  <a href="https://github.com/XingXingYuoos/PSGPrep"><img src="https://img.shields.io/badge/Next--Gen%20PyPI-PSGPrep%20(sleep--kit--psg)-0071E3?style=flat&labelColor=1D1D1F" alt="新一代 PyPI 仓库 PSGPrep"></a>
</p>

> **需要覆盖 22 个队列、可直接 `pip install` 的工程化流水线？** 请查阅本项目的活跃演进版 **[PSGPrep（`sleep-kit-psg`）](https://github.com/XingXingYuoos/PSGPrep)**，支持声明式 YAML profile、确定性文件配对、QC 溯源与自动化 CI。

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/divider-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
    <img src="assets/divider-light.svg" width="100%" alt="">
  </picture>
</p>

## 项目简介

本项目在现有开源睡眠数据预处理代码的基础上，针对跨数据集脚本常见的日志混乱、路径兼容与复现问题进行了定向优化，涵盖 **SHHS1、Sleep-EDF、ISRUC、HMC 与 PhysioNet 2018** 五个公开 PSG 队列，帮助研究者更顺畅地构建统一格式的睡眠分期训练集。

## 收录数据集脚本清单

| 数据集 | 目录 | 脚本文件 |
|---|---|---|
| **SHHS1** | `PSG_data_prepare/SHHS1/` | `prepare_SHHS1.py` |
| **Sleep-EDF** | `PSG_data_prepare/sleepedf/` | `prepare_sleepedf_c.py`、`prepare_sleepedf_t.py`、`sequences_split_c.py`、`sequences_split_t.py` |
| **ISRUC (1 / 2 / 3)** | `PSG_data_prepare/ISRUC/` | `prepare_ISRUC_1.py`、`prepare_ISRUC_2.py`、`prepare_ISRUC_3.py`、`sequences_split_ISRUC_1.py`、`edf.py` |
| **HMC** | `PSG_data_prepare/HMC/` | `prepare_HMC.py` |
| **PhysioNet 2018** | `PSG_data_prepare/physionet2018/` | `prepare_p2018.py`、`resample.py` |

## 使用说明与详细教程

1. 克隆仓库后，在目标队列目录 `PSG_data_prepare/<cohort>/` 中按本地数据路径调整对应脚本的输入与输出目录。
2. 依次运行 `prepare_*.py`（以及包含序列切分步骤的 `sequences_split_*.py`）生成标准格式序列与标签文件。
3. 完整环境配置与分步说明请参阅配套博客：**[CSDN 详细使用教程 ↗](https://blog.csdn.net/m0_70335361/article/details/151406787)**。

## 开源许可

本项目采用 **Apache License 2.0** 协议开源（详见 [LICENSE](LICENSE)）；各原始 PSG 数据集授权仍遵循其原始数据使用协议。
