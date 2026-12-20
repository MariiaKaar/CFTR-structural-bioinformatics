# CFTR structural bioinformatics — predicted structure, variants and phenotype

Supporting data, scripts and outputs for the ISBR Research Article:

**Confidence maps of the predicted cystic fibrosis transmembrane conductance regulator structure constrain germline variant interpretation** (Mariia Kravchenko, ITMO University, 2026).

## Contents

- `scripts/` — course scripts used for the analyses:
  - `hw3_variant.py` — transcript architecture, NMD boundary and HPO validation;
  - `hw4_cftr.py`, `hw4_cftr_2.py` — AlphaFold DB pLDDT, PAE and AlphaMissense analysis;
  - `hw5_complex.py` — AlphaFold Server (AlphaFold 3) CFTR–NHERF1 complex analysis;
  - `hw6_pvp.py` — PAE-derived packed-block protein–variant–phenotype map;
  - `plot_pae_distribution.py` — PAE histogram figure.
- `data/` — input tables for the phenotype layer (`cftr_variants.csv`, `cftr_phenotypes.csv`).
- `outputs/` — result files, tables and figures for homeworks 3–6.
- `models/` — AlphaFold DB model AF-P13569-F1 (v6) and AlphaFold Server job files (sample 0 and confidence summaries).
- `figures/` — figure source images used in the manuscript.
- `manuscript/` — manuscript source HTML and PDF.

## Data sources and access dates

- Ensembl REST, GRCh38, transcript ENST00000003084.11 (NM_000492.4): accessed 2026-10-07.
- HPO release 2026-09-01 via EBI OLS4: accessed 2026-10-07.
- AlphaFold DB AF-P13569-F1 (version 6, created 2025-08-01): accessed 2026-10-07.
- AlphaMissense: accessed 2026-10-07.
- AlphaFold Server job fold_2026_10_18_17_03 (AlphaFold 3): run 2026-10-18 (seed 639418327, five samples).
- ClinVar missense variants: accessed 2026-10-25.

## Notes

Scripts were run with Python 3.11 in the course environment using NumPy, pandas and Matplotlib. The analyses reuse and extend the author's coursework homeworks 3–6. Predicted models are computational predictions, not experimental structures.