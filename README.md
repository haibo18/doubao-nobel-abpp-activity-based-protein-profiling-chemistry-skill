# 活性导向蛋白谱（ABPP）与化学蛋白质组学

- **日期（Asia/Shanghai）：** 2026-12-12 13:10
- **学科：** 化学（化学生物学 / 化学蛋白质组学）
- **状态：** Open — formal statement, NOT proved
- **类型：** 诺奖候选课题追踪仓库（非获奖预测）

---

## 1. 研究背景

后基因组时代提供了近乎完整的蛋白质清单与高灵敏度质谱，但基因与转录本丰度并不能报告某个酶是否真正处于活性状态。活性导向蛋白谱（Activity-Based Protein Profiling, ABPP）由斯克利普斯研究所（Scripps Research）的 Benjamin F. Cravatt III 开创：利用基于机制的亲电探针，在原生生物体系中共价标记某一酶家族的催化亲核基团，从而只标记活性形式（酶原或被内源抑制的形式不被标记），再经富集与质谱鉴定。

Cravatt 首先表征了降解内源性大麻素样脂酰胺信号的脂肪酸酰胺水解酶（FAAH），见 Cravatt 等，*Nature* 384, 83–87 (1996)。方法本身由 Liu、Patricelli 与 Cravatt 在 *PNAS* 96(26), 14694–14699 (1999) 提出，使用生物素化氟膦酸探针 FP-biotin，以活性依赖方式在粗组织提取物中绘制活性丝氨酸水解酶。Weerapana、Wang、Simon、Baker 与 Cravatt 在 *Nature* 468, 790–795 (2010) 将该逻辑推广为跨蛋白质组的功能半胱氨酸定量反应性谱。Cravatt 与 Bonnie L. Bassler、Carolyn R. Bertozzi 共享 2022 年沃尔夫化学奖，表彰其以化学方法解析碳水化合物、脂质与蛋白质在细胞通讯中的作用。

## 2. 待解命题

给定一个原生蛋白质组，建立一个通用、定量的化学探针框架，仅由活性依赖的共价标记出发，（i）将整个催化超家族中机制相关的酶归类，（ii）报告其活性态占用率与动力学速率，（iii）对功能型与非功能型亲核残基排序，而不依赖 mRNA 或蛋白丰度。此处形式化目标仍是开放命题；下方 Lean stub 未被证明。

## 3. 预期贡献

- 与基于丰度的蛋白质组学互补的、以活性为中心的功能注释层。
- 直接发现疾病相关活性酶与治疗靶点，包括内源性大麻素水解酶、癌症侵袭相关丝氨酸水解酶与别构反应性半胱氨酸。
- 共价与不可逆抑制剂筛选平台。

## 4. 局限与风险

- 探针弹头覆盖的机制谱系有限，存在脱靶与非特异反应。
- 标记依赖可及的活性构象，可能漏掉受调控或膜锚定酶。
- 存在平行贡献：Bogyo 独立开发了半胱氨酸蛋白酶探针 DCG-04；Bertozzi 已于 2022 年获诺贝尔化学奖（此处仅作并列同奖背景）。
- 本仓库为候选课题追踪，不主张优先权或原创研究。

## 5. 关键资料 References

1. Liu Y., Patricelli M. P., Cravatt B. F. Activity-based protein profiling: The serine hydrolases. *PNAS* 96(26), 14694–14699 (1999). https://doi.org/10.1073/pnas.96.26.14694
2. Cravatt B. F. 等. Molecular characterization of an enzyme that degrades neuromodulatory fatty-acid amides (FAAH). *Nature* 384, 83–87 (1996).
3. Weerapana E., Wang C., Simon G. M. 等, Baker D., Cravatt B. F. Quantitative reactivity profiling predicts functional cysteines in proteomes. *Nature* 468, 790–795 (2010). https://doi.org/10.1038/nature09472
4. ChemistryViews. 2022 Wolf Prize in Chemistry Announced（Bassler, Bertozzi, Cravatt）. https://www.chemistryviews.org/details/ezine/11338477/2022_Wolf_Prize_in_Chemistry_Announced/
5. PNAS Profile of Benjamin Cravatt. https://www.pnas.org/doi/10.1073/pnas.1525099113

## 6. 仓库结构

- `README.md` — 中文摘要（本文件）。
- `README.en.md` — 英文摘要，与本文件逐条对齐。
- `Topic.lean` — Lean 4 开放命题 stub（`NobelDaily` 命名空间，`sorry`）。
- `lakefile.toml` — Lean 工程，`NobelDaily` lean lib。
- `lean-toolchain` — leanprover/lean4:v4.37.0-rc1。
- `.gitignore` — 忽略 `/.lake`、`*.olean`、`*.ilean`、`lake-manifest.json`。
- `CHANGELOG.md` — 0.1.0 初始中英双语条目。

## 7. 诚实边界

「有望获奖」是基于公开热度与影响力的选题判断，不构成获奖预测，不代表原创科研成果。云端无 Lean 工具链与 Mathlib 缓存，不保证 lake build 通过；`sorry` 不代表已完成证明。

## 8. 许可

Apache-2.0。
