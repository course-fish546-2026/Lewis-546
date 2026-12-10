# Lewis · FISH 546 Project · Chehalis River Metabarcoding

> This repository contains data and workflows for FISH 546 coursework and final project. The final project takes raw sequences and performs species assignments using a custom reference database. Sequences were obtained from filtered water samples on the Chehalis River where DNA was extracted and the hypervariable region 12S rRNA gene region (forward: 5′-GTCGGTAAAACTCGTGCCAGC-3′; reverse: 5′-CATAGTGGGGTATCTAATCCCAGTTTG-3′; Miya et al. 2015) was amplified and subsequently sequenced using an Illumina NextSeq™ 1000.

**Course:** FISH 546, Bioinformatics for Environmental Sciences, Autumn 2026 · [course site](https://sr320.github.io/course-fish546-2026/)

## Final Compendium: [click here](https://course-fish546-2026.github.io/Lewis-546/docs/final_compendium.html)

## Repository map

| Path              | What                                                                                       |
|------------------------------------|------------------------------------|
| `code/`           | Scripts and functions that turn data into output                                           |
| `data/raw/`       | Raw inputs. **Never committed.** Checksums recorded in `data/checksums`                    |
| `data/reference/` | Reference database downloaded from Gold et al. 2023 (https://zenodo.org/records/7908865)   |
| `output/`         | Tables and figures written by code, one subfolder per week or code file (`output/week03/`) |
| `notebooks/`      | One Quarto entry per week: `week01.qmd`, `week02.qmd`, ... (start from `_template.qmd`)    |
| `docs/`           | Final report                                                                               |
| `presentations/`  | Slides for presentations given during the course                                           |
| `Lewis-546.Rproj` | RStudio project file. Open it (**File → Open Project...**) every time you start work       |

## Reproducing

Project analyses and plotting require QIIME2 and R tidyverse, readr, and readxl packages. Running `code/02.1-eDNA_workflow.qmd` performs bioinformatics analyses, taking raw sequences and assigning species. `02.2-eDNA_workflow.qmd` then tidies data and visualizes. DO NOT RUN `code/01-data-qc.qmd`. This performs initial checksums and will overwrite in your repo. `02.1-eDNA_workflow.qmd` contains a checksum confirmation step.

## Data availability

Raw data live in `data/raw`, reference database lives in `data/reference`. Checksums live in `data/checksums`.
