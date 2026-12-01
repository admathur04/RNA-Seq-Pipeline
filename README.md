# Bulk RNA-seq Pipeline

A Jupyter notebook workflow for paired-end bulk RNA-seq, from read quality control and alignment through gene counts and differential expression. The interface supports processing FASTQs and reusing existing name-sorted BAMs.

## Workflow

FastQC → fastp → FastQC → HISAT2 → featureCounts → MultiQC → DESeq2. The notebook provides controls for sample metadata, conditions, and analysis settings.

## Requirements

- Python, Jupyter and ipywidgets
- FastQC, fastp, HISAT2, samtools, featureCounts (Subread), MultiQC and Rscript on the PATH
- R packages DESeq2 and ggplot2
- Paired-end FASTQs or compatible name-sorted BAMs, plus the hg38 HISAT2 index and GENCODE v43 GTF in the reference layout described in the notebook

## Getting started

Open `rnaSeq_pipeline.ipynb` in Jupyter using an environment with the tools above. Run the cells in order, supply your reads, output and reference paths, and configure the samples and conditions in the interface. Review the reference checks in the notebook for the expected directory layout.

Input data, references and results are not included. Tool versions and a complete environment specification have not been captured; setup may require adapting the environment to your system.
