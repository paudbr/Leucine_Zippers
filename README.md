# LeuZip Analysis

A bioinformatics pipeline for studying amino acid substitutions in **leucine zipper** protein motifs, developed at the Chemistry Department of the University of Navarra (UNAV). The tool generates permutations of target residues, scores them using multiple substitution matrices, and submits top candidates to **ColabFold** (AlphaFold v2) for structure prediction.

---

## Table of Contents

- [Biological Background](#biological-background)
- [Project Motivation](#project-motivation)
- [Repository Structure](#repository-structure)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [Scoring Methodology](#scoring-methodology)
- [Input Files](#input-files)
- [Output](#output)
- [Additional Notebook](#additional-notebook)
- [References](#references)
- [Author](#author)

---

## Biological Background

Leucine zippers are structural motifs found in many transcription factors that regulate gene expression. Each monomer adopts an **alpha-helix** conformation, with leucine (or another hydrophobic residue) appearing at every seventh position. Two monomers associate through hydrophobic interactions between their aligned leucines, forming a stable **coiled-coil dimer** — the namesake "zipper" structure. This dimer typically serves as a platform for downstream DNA-binding via associated basic domains.

## Project Motivation

As part of a research project at UNAV aimed at engineering new functionalities into leucine zipper proteins, there is interest in studying how amino acid substitutions in the individual monomers affect the structure and intermolecular interactions of the dimer. This project provides an automated bioinformatics workflow to:

1. **Generate substitution variants** via combinatorial permutations at target positions.
2. **Score each variant** using:
   - Alpha-helix propensity (via PyAgadir)
   - Amino acid exchangeability (from the exchangeability matrix)
   - Globin-derived substitution scores
   - McLachlan physicochemical similarity scores
3. **Rank variants** by alpha-helix propensity and mutability score.
4. **Submit top-ranked sequences** to ColabFold for structure prediction, producing PDB files for further analysis (e.g., interface energy calculations).

---

## Repository Structure

```
Colab Notebooks/
├── LeuZip_analysis.ipynb        # Main analysis notebook
├── run_iteratively_AF.ipynb     # (Bonus) Iterative ColabFold submission
├── exchangeability_matrix.txt   # Amino acid exchangeability matrix
├── globins_matrix.csv           # Globin-derived substitution matrix
└── McLachan.csv                 # McLachlan physicochemical similarity matrix
```

> **Important:** Upload the entire `Colab Notebooks/` folder to your Google Drive before running. The expected path is:
> ```
> /content/drive/MyDrive/Colab Notebooks/LeuZip_analysis.ipynb
> ```

---

## Requirements

- Python 3.x (Google Colab environment recommended)
- [ColabFold](https://github.com/sokrypton/ColabFold)
- [PyAgadir](https://pypi.org/project/pyagadir/)
- pandas == 2.2.2
- dm-haiku == 0.0.13
- numpy
- jax / jaxlib

> **Note:** The specific versions of `pandas` and `dm-haiku` are required for ColabFold compatibility.

---

## Installation

Run the following cells at the start of the notebook (already included):

```python
!pip install dm-haiku==0.0.13
!pip install -q pandas==2.2.2
!pip install -q git+https://github.com/sokrypton/ColabFold.git
!pip install -q "colabfold[alphafold]" --no-cache-dir
!pip install -q --upgrade jax jaxlib
!pip install pyagadir
```

---

## Usage

The notebook supports two operating modes:

### Monomer Mode (`m`)
Perform calculations on a single monomer and submit the chosen sequence directly to ColabFold.

### Dimer Mode (`d`)
Input sequences for both Monomer A and Monomer B, evaluate each independently, and then select a combination of the top sequences to submit to ColabFold as a dimer.

### Interactive prompts guide:
- Selection of operating mode
- Definition of the monomer sequence
- Number of top results to display
- Number of sequences to submit to ColabFold
- (Dimer mode) Selection of which sequence combination to submit

---

## Scoring Methodology

The pipeline uses a `Monomer` class with the following design:

### Monomer A
- **Target residues:** Lysines (`K`) — goal is to increase negative charge
- **Substitution candidates:** `K`, `Q`, `D`, `A`

### Monomer B
- **Target residues:** Glutamic acid (`E`) and Aspartic acid (`D`) — goal is to increase positive charge
- **Substitution candidates:** `T`, `A`, `S`, `Q`, `N`

### Validity filters
Sequences are filtered out if they:
- Contain more than 5 alanines (either monomer type)
- Contain more than 2 lysines (Monomer A only)
- Have a lysine directly adjacent to an aspartic acid (Monomer A only)

### Scores computed per variant
| Score | Description |
|---|---|
| **% Alpha-helix** | Predicted using PyAgadir (thermodynamic model) |
| **Exchangeability** | From `exchangeability_matrix.txt`, normalised [0,1] |
| **Globin score** | From `globins_matrix.csv`, normalised [0,1] |
| **Mutability score** | Mean of exchangeability + globin score over all mutations |
| **McLachlan score** | From `McLachan.csv`, normalised [0,1] — informational only |

Variants are **ranked primarily by % alpha-helix**, with mutability score as a tiebreaker.

---

## Input Files

| File | Description |
|---|---|
| `exchangeability_matrix.txt` | 20×20 amino acid exchangeability matrix (comma-separated, `.` for undefined values) |
| `globins_matrix.csv` | Substitution matrix derived from 700 globin sequences (semicolon-separated) |
| `McLachan.csv` | Physicochemical similarity matrix from McLachlan (1971) (semicolon-separated) |

All matrices are normalised by their maximum value before use, so scores are in the range [0, 1] and can be meaningfully combined.

---

## Output

- **Ranked table** of the top N sequences with:
  - Sequence string
  - % predicted alpha-helix
  - Mutability score (exchangeability + globin, normalised)
  - McLachlan score (informational)
- **ColabFold structure predictions** (PDB files) for the selected top sequences, suitable for downstream analysis such as interface energy calculations.

---

## Additional Notebook

`run_iteratively_AF.ipynb` is a companion notebook (independent of the main project) that enables **iterative ColabFold submission** for any list of protein sequences. Developed at the request of Department's Principal Investigator.

---

## Seminar Presentation

A 1-hour seminar covering the biological background, methodology, and results of this project is available as a PDF in this repository:

📄 [Leucine_Zippers_EN.pdf](./Leucine_Zippers_EN.pdf)

---

## References

1. Kapp OH, Moens L, Vanfleteren J, Trotman CN, Suzuki T, Vinogradov SN. *Alignment of 700 globin sequences: extent of amino acid substitution and its correlation with variation in volume.* Protein Sci. 1995;4(10):2179–90. [doi:10.1002/pro.5560041024](https://doi.org/10.1002/pro.5560041024)
2. McLachlan AD. *The similarity of pairs of amino acids.* J Mol Biol. 1971.
3. Mirdita M, et al. *ColabFold: making protein folding accessible to all.* Nat Methods. 2022. [doi:10.1038/s41592-022-01488-1](https://doi.org/10.1038/s41592-022-01488-1)

---

## Author

**Paula de Blas Rioja**, 2025  

