# code/

01-data-qc.qmd performs checksums. Do not run. 02.1-eDNA_workflow.qmd contains a checksum confirmation step to ensure checksums are the same.

02.1-eDNA_workflow.qmd loads data, filters out low quality reads, trims primers, loads reference database, assigns ASVs to reference sequences, and creates an R friendly output for subsequent tidying and plotting in 02.2-eDNA_workflow. It uses cutadapt, DADA2, VSEARCH in the QIIME2 environment. Subsequently it uses R tidyverse for plotting.

02.2-eDNA_workflow.qmd loads output from 02.1-eDNA_workflow. It tidies data and develops plots for visual interpretation.

Raw data are pulled from `data/` and written to `output/`. Folder names in `output/` correspond to code file name in `code/`. 
