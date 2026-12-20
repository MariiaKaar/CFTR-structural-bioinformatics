# Homework 3 — CFTR

Generated 2026-10-07 by `hw3_variant.py`. Every number below was fetched or computed at run time.

## 1. The transcript

| | |
|---|---|
| gene | *CFTR* |
| transcript | `ENST00000003084` (Ensembl canonical) |
| exons | 27 |
| coding sequence | 4443 nt = 1480 amino acids |
| 5' UTR / 3' UTR | 70 nt / 1557 nt |
| last exon-exon junction | `c.4242` |
| **NMD boundary** | **`c.4192`** (50 nt before it) |
| NMD-competent share of the CDS | **94.4 %** |

*Source: Ensembl REST, GRCh38 — accessed 2026-10-07.*

> Sanity check to do yourself: the coding length divided by three, minus the stop codon, must equal the known protein length. If it does not, something is wrong with the transcript you chose.

## 2. The variants

### c.1624G>T  p.(Gly542Ter)

- record form: substitution
- variant class: **nonsense**
- falls in exon 12 of 27
- coding position `c.1624`, codon 542, residue 542
- **NMD: NMD-COMPETENT -- the transcript is degraded**
- reasoning: The variant is at c.1624, which is 2568 nt upstream of the boundary c.4192 (itself 50 nt before the last junction at c.4242). Junction complexes remain downstream of the stop, so the transcript is degraded and this allele makes essentially no protein.
- a stop here removes about 63.4 % of the protein (the PVS1 tree asks whether this exceeds ~10 %)

## 3. Where the residue sits in the folded protein

Model `AF-P13569-F1`, 1480 residues, mean pLDDT 75.6. Median Ca neighbour count within 10 A across the chain: 16.

| residue | pLDDT | neighbours <10 A | burial percentile | environment | argue from the model? |
|---|---|---|---|---|---|
| GLY542 | 70.5 | 18 | 56th | partly buried | confident -- local geometry can be argued from |

*Source: AlphaFold DB — accessed 2026-10-07.*

> For a nonsense or frameshift variant this section is of secondary interest: if the transcript is degraded there is no protein to localise in. It matters most for missense and in-frame variants.

## 4. The phenotype, as identifiers

| term | label | parents |
|---|---|---|
| `HP:0002110` | Bronchiectasis | HP:0025426 Abnormal bronchus morphology |
| `HP:0001738` | Exocrine pancreatic insufficiency | HP:0012092 Abnormality of exocrine pancreas physiology |
| `HP:0004401` | Meconium ileus | HP:0010676 Mechanical ileus |
| `HP:0003251` | Male infertility | HP:0000789 Infertility; HP:0012041 Decreased fertility in males |
| `HP:0005425` | Recurrent sinopulmonary infections | HP:0002205 Recurrent respiratory infections |
| `HP:0011109` | Chronic sinusitis | HP:0000246 Sinusitis |
| `HP:0000007` | Autosomal recessive inheritance | HP:0034345 Mendelian inheritance |

*Source: HPO via EBI OLS4 — accessed 2026-10-07. State the release you used in your write-up.*

> Specific and true beats many. A profile padded with vague ancestors carries less information than three precise terms.

## 5. What you have to write

The script answered determinants 1, 2, 3 and part of 6. You write the argument:

1. Which **mechanism** do these variants imply — haploinsufficiency, dominant-negative, gain of function, or recessive loss of function? Justify it from the NMD call, not from the variant class alone.
2. What **inheritance pattern** follows from that mechanism, and does the gene's constraint in gnomAD agree?
3. Does the phenotype you annotated in section 4 fit the tissue in which this gene is **expressed**?
4. State the **PVS1 strength** you would assign, and which branch of the tree decided it.
