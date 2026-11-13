# code/

01-data-qc.qmd performs a preliminary QC check on a 3 replicates at one site. This step is to confirm what we expect the data to look like. It is not necessary as formal QC and cleaning occur in 02.1-eDNA_workflow.qmd

02.1-eDNA_workflow.qmd loads data, filters out low quality reads, trims primers, loads reference database, assigns ASVs to reference sequences, and creates a barplot of relative read frequency. It uses cutadapt, DADA2, VSEARCH in the QIIME2 environment. Subsequently it uses R tidyverse for plotting.

Raw data are pulled from 'data/' and written to 'output/'. Folder names in 'output/' correspond to code file name in 'code/'. 
