
# RNA-seq Data Analysis using Galaxy and DESeq2

## Project Overview

This academic project demonstrates an RNA-seq analysis workflow using public sequencing data, the Galaxy platform, and R.

The workflow covers data retrieval, quality control, read trimming, reference mapping, gene-level quantification, and differential gene expression analysis.

## 1. Dataset Retrieval

- Database: NCBI Sequence Read Archive (SRA)
- BioProject: PRJNA714667
- BioSample: SAMN18315621
- Experiment: SRX10348166
- Run: SRR13970433
- Organism: Escherichia coli BW25113
- Sequencing platform: Illumina NextSeq 500
- Library layout: Paired-end RNA-seq

## 2. Quality Control and Trimming

Tools: FastQC and fastp

- Assessed raw read quality using FastQC.
- Used fastp for quality filtering and trimming.
- Parameters recorded: -q 20 and -u 36.
- Retained 2,708,741 read pairs after trimming.
- Q20 increased from 91.89% to 93.80%.
- Q30 increased from 88.47% to 90.65%.

## 3. Reference Genome Mapping

Tool: Bowtie2 (Galaxy)

- Reference organism: Escherichia coli BW25113
- Reference accession: CP009273.1
- Reference genome length: 4,631,469 bp
- Input: Quality-trimmed paired-end reads
- Output: BAM alignment file

Mapping results:
- Reads mapped: 99.60%
- Properly paired: 99.30%

## 4. Gene-Level Quantification

Tool: featureCounts

- Input: Bowtie2 BAM alignment file
- Annotation: NCBI GFF3 (ASM75055v1)
- Assigned fragments: 2,673,577
- Total fragments: 2,708,741
- Assignment rate: 98.70%
- Generated a gene-level read count table.

## 5. Differential Gene Expression Analysis

Tools: RStudio, DESeq2 and ggplot2

The laboratory record describes a count-matrix analysis comparing Control and Treatment groups.

Workflow:
1. Imported the gene count matrix.
2. Defined three Control and three Treatment samples.
3. Created a DESeqDataSet object.
4. Performed size-factor normalization.
5. Estimated gene-wise dispersions.
6. Conducted differential expression testing.
7. Exported results as a CSV file.
8. Generated a volcano plot using ggplot2.

Recorded results:
- Genes analysed: 20
- Upregulated: 10
- Downregulated: 10
- Non-significant: 0
- Adjusted p-value threshold: 0.05

**Dataset note:** The record describes SRR13970433 as the input for the Galaxy mapping and featureCounts workflow. The DESeq2 experiment describes a separate six-sample Control/Treatment count matrix. Their relationship needs confirmation before claiming that the DESeq2 results were generated from the same E. coli dataset.

## Tools and Technologies

- Galaxy
- NCBI SRA and ENA
- FastQC
- fastp
- Bowtie2
- Samtools
- featureCounts
- R and RStudio
- DESeq2
- ggplot2

## Learning Outcomes

- Retrieved public RNA-seq datasets from NCBI.
- Performed read quality assessment and trimming.
- Mapped paired-end reads against a reference genome.
- Performed gene-level read quantification.
- Practised differential gene expression analysis using DESeq2.
- Visualized differential expression results using ggplot2.

## Project Type

Academic practical project — NGS Data Analytics Laboratory.

**Author:** Santhoshkumari S.  
M.Tech Computational Biology
