# Changelog / 变更记录

本仓库遵循语义化版本（Semantic Versioning）。
This repository adheres to Semantic Versioning.

## 0.1.0 - 2026-12-06

### Added / 新增

- 中文 README：量子反常霍尔效应（QAHE）实验观测课题摘要，含研究背景、待解命题、预期贡献、局限与风险、References、仓库结构与诚实边界。
- English README: abstract of the quantum anomalous Hall effect (QAHE) experimental-observation topic, aligned section by section with the Chinese version.
- Topic.lean: Lean 4 open conjecture stub in namespace NobelDaily, with candidateStatement and a sorry-terminated candidate theorem.
- lakefile.toml and lean-toolchain: Lean 4 project pinned to leanprover/lean4:v4.37.0-rc1, lean_lib NobelDaily.
- .gitignore: ignore build artifacts (.lake, *.olean, *.ilean, lake-manifest.json, .lakebuild).

### Notes / 说明

- The sorry marks an open goal; this is not a completed proof and the cloud runtime does not verify against Mathlib.
- 本版本为初始建仓；“有望获奖”为选题判断，不构成获奖预测。
