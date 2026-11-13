# Lewis · FISH 546 project

> I aim to characterize the fish community along the primary Chinook salmon outmigration corridors in the Chehalis River, WA. To accomplish this, filtered water samples were collected along the riverscape, DNA was extracted, and samples were run through an Illumina sequencer. I will be using FASTQ files generated from the sequencer as my data source. The final figure will show the relative read abundance of the fish community.

**Course:** FISH 546, Bioinformatics for Environmental Sciences, Autumn 2026 · [course site](https://sr320.github.io/course-fish546-2026/) · [my Project Proposal issue](https://github.com/sr320/course-fish546-2026/issues/<number>)

## Endpoint

By Week 10 I will have: a figure showing the relative read abundance of the Chehalis River fish community.

## Repository map

| Path | What |
|---|---|
| `code/` | Scripts and functions that turn data into output |
| `data/raw/` | Raw inputs. **Never committed.** Source and checksums recorded in `data/README.md` |
| `data/reference/` | Reference database downloaded from Gold et al. 2023 (https://zenodo.org/records/7908865) |
| `output/` | Tables and figures written by code, one subfolder per week or code file (`output/week03/`) |
| `notebooks/` | One Quarto entry per week: `week01.qmd`, `week02.qmd`, … (start from `_template.qmd`) |
| `docs/` | Final report |
| `presentations/` | Slides for presentations given during the course |
| `Lewis-546.Rproj` | RStudio project file. Open it (**File → Open Project…**) every time you start work |

## Reproducing

Project analyses and plotting require QIIME2 and R Tidyverse. Running `code/02.1-eDNA_workflow.qmd` will produce the final figure after QC and filtering steps. You may run `code/01-data-qc.qmd` as a preliminary step to confirm data look as you expect them to, but it is not necessary to produce the final figure.

## Data availability

Raw data live in `data/raw`, reference database lives in `data/reference`. Checksums live in `data/checksums`

<Where the raw data live, how they were named, and where the checksums are.>
