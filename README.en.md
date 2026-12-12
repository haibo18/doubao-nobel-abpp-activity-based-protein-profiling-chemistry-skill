# Activity-Based Protein Profiling (ABPP) and Chemical Proteomics

- **Date (Asia/Shanghai):** 2026-12-12 13:10
- **Field:** Chemistry (chemical biology / chemical proteomics)
- **Status:** Open — formal statement, NOT proved
- **Type:** Nobel-candidate topic repository (tracking, not a prize prediction)

---

## 1. Background

The post-genome era provided near-complete protein parts lists and sensitive mass spectrometry, but genome and transcriptome abundance do not report whether an enzyme is actually active. Activity-Based Protein Profiling (ABPP), pioneered by Benjamin F. Cravatt III at The Scripps Research Institute, uses mechanism-based electrophilic probes that covalently tag the catalytic nucleophile of an enzyme class in native biological systems, so that only the active (not zymogen or endogenously inhibited) form is labeled, enriched, and identified by mass spectrometry.

Cravatt first characterized the fatty acid amide hydrolase (FAAH), the enzyme that terminates the endocannabinoid-like lipid amide signal, in Cravatt et al., *Nature* 384, 83–87 (1996). The method itself was introduced in Liu, Patricelli & Cravatt, *PNAS* 96(26), 14694–14699 (1999), using the biotinylated fluorophosphonate probe FP-biotin to map active serine hydrolases in crude tissue extracts in an activity-dependent manner. Weerapana, Wang, Simon, ..., Baker & Cravatt, *Nature* 468, 790–795 (2010) extended the logic to quantitative reactivity profiling of functional cysteines across proteomes. Cravatt shared the 2022 Wolf Prize in Chemistry with Bonnie L. Bassler and Carolyn R. Bertozzi for chemical methods that annotate carbohydrate, lipid and protein roles in cellular communication.

## 2. Open Problem Statement

Given a native proteome, derive a general, quantitative chemical-probe framework that, from activity-dependent covalent labeling alone, (i) assigns mechanistically related enzymes across an entire catalytic superfamily, (ii) reports their active-state occupancy and kinetic rates, and (iii) ranks functional versus non-functional nucleophilic residues, without relying on mRNA or protein abundance. The formal target here remains an open goal; the Lean stub below is not proved.

## 3. Expected Contribution

- A unified activity-centric functional annotation layer complementary to abundance-based proteomics.
- Direct discovery of disease-associated active enzymes and therapeutic targets, including endocannabinoid hydrolases, cancer-invasive serine hydrolases and allosteric reactive cysteines.
- A screening platform for covalent and irreversible inhibitor discovery.

## 4. Limitations and Risks

- Probe warheads cover a limited mechanistic repertoire; off-target and nonspecific reactivity remain.
- Labeling depends on accessible active-site conformation and can miss regulated or membrane-tethered enzymes.
- Co-contributors exist: Bogyo independently developed the cysteine-protease probe DCG-04; Bertozzi received the 2022 Nobel Chemistry Prize (included here only as a co-laureate background).
- This repository tracks a candidate topic; it does not claim priority or original research.

## 5. References

1. Liu Y., Patricelli M. P., Cravatt B. F. Activity-based protein profiling: The serine hydrolases. *PNAS* 96(26), 14694–14699 (1999). https://doi.org/10.1073/pnas.96.26.14694
2. Cravatt B. F. et al. Molecular characterization of an enzyme that degrades neuromodulatory fatty-acid amides (FAAH). *Nature* 384, 83–87 (1996).
3. Weerapana E., Wang C., Simon G. M. et al., Baker D., Cravatt B. F. Quantitative reactivity profiling predicts functional cysteines in proteomes. *Nature* 468, 790–795 (2010). https://doi.org/10.1038/nature09472
4. ChemistryViews. 2022 Wolf Prize in Chemistry Announced (Bassler, Bertozzi, Cravatt). https://www.chemistryviews.org/details/ezine/11338477/2022_Wolf_Prize_in_Chemistry_Announced/
5. PNAS Profile of Benjamin Cravatt. https://www.pnas.org/doi/10.1073/pnas.1525099113

## 6. Repository Structure

- `README.md` — Chinese abstract (this file's Chinese counterpart).
- `README.en.md` — this English abstract.
- `Topic.lean` — Lean 4 open-problem stub (`NobelDaily` namespace, `sorry`).
- `lakefile.toml` — Lean project, `NobelDaily` lean lib.
- `lean-toolchain` — leanprover/lean4:v4.37.0-rc1.
- `.gitignore` — ignores `/.lake`, `*.olean`, `*.ilean`, `lake-manifest.json`.
- `CHANGELOG.md` — 0.1.0 initial bilingual entry.

## 7. Honest Boundaries

"Worthy of a prize" is a selection judgment based on public visibility and influence; it is NOT a prize prediction and does not represent original research. This cloud has no Lean toolchain or Mathlib cache; `lake build` success is not guaranteed, and `sorry` does not mean the proof is complete.

## 8. License

Apache-2.0.
