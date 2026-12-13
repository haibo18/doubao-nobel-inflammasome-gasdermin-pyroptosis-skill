# Changelog / 更新日志

All notable changes to this repository are documented here.
本仓库所有重要变更在此记录。

## [0.1.0] - 2026-12-13

### Added / 新增
- 初始建仓：炎症小体组装与 Gasdermin D 介导的细胞焦亡孔道（Martinon–Burns–Tschopp 2002 Mol Cell 命名 inflammasome；Shi–Shao 2015 Nature 与 Kayagaki–Dixit 2015 Nature 独立鉴定 GSDMD 为焦亡执行蛋白）。
  Initial repository: inflammasome assembly and gasdermin-D-mediated pyroptotic
  pore (Martinon-Burns-Tschopp 2002 Mol Cell coined "inflammasome"; Shi-Shao
  2015 Nature and Kayagaki-Dixit 2015 Nature independently identified GSDMD as
  the pyroptosis executioner) topic.
- 中文摘要 README.md 与英文摘要 README.en.md（章节逐条对齐）。
  Chinese README.md and English README.en.md (section-by-section aligned).
- Lean 4 开放命题占位 Topic.lean（namespace NobelDaily；sorry 为开放目标、未完成证明、云端未编译验证）。
  Lean 4 open-problem stub Topic.lean (namespace NobelDaily; `sorry` is an open goal,
  not a completed proof, and is not compiled/verified in the cloud).
- lakefile.toml（defaultTargets 与 lean_lib 名 NobelDaily）、lean-toolchain
  （leanprover/lean4:v4.37.0-rc1）、.gitignore、本 CHANGELOG。
- lakefile.toml (defaultTargets and lean_lib named NobelDaily), lean-toolchain
  (leanprover/lean4:v4.37.0-rc1), .gitignore, and this CHANGELOG.

### Honesty boundary / 诚实边界
「有望获奖」是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果；
云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过，sorry 不代表已完成证明。
The candidate label is a public-heat/influence topic judgment, not an award
prediction and not original research; the cloud has no Lean toolchain or Mathlib
cache, lake build is not guaranteed, and `sorry` is not a completed proof.
