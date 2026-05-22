# Topic
Re-analysis of *Zhang et al. 2017* paper: RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant *Enterococcus faecium* during growth in human serum

# Main Aim
The aim of the project is to re-analyze the RNA-seq and genomic data, annotation, and differential expression analysis (between nutrient-rich medium/ BHI and heat-activated serum) and compare the findings with those of the paper and if it supports its claims and find out strongly differentially expressed genes.

# Research Questions
1. Which genes are differentially expressed between rich medium and human serum? What are their functions? (and compare then to what paper states)
2. How do pathways (even non-essential) involved in cell wall and membrane construction impact the survival and growth of the bacteria (fitness) in low-nutrient environments? Any other pathways involved not specified in the paper?
3. Changes in gene expression of genes during growth in serum vs rich-nutrient environment (and compare t to RNA-seq results of the paper)
4. Are all the differentially expressed genes that were identified connected to growth conditions? Why/ why not?
5. Which genes involved in purine metabolism are upregulated in serum during growth?

# Hypothesis
The findings and biological interpretation match those of the paper

# Steps 
## 1. Reads quality check (before and after)
- 10 min
- FastQC
- assessing the quality of Illumina reads
- done on Illumina reads only

## 2. Reads preprocessing trimming (then another FastQC after it): 
- 50 min/file
- Trimmomatic
- trimming adapters and quality filtering
- not for PacBio and Nanopore reads
- for RNA-seq (done already) and Illumina

## 3. Genome assembly with PacBio reads: 
- Canu
- de novo assembly of long reads

## 4. Assembly evaluation:
- QUAST

## 5. Structural and functional annotation
- 5min
- for genome annotation: Prokka (locally UPPMAX)

## 7. Synteny comparison with a closely related genome
- download the closest reference genome with BLASTn
- visualization with MUMmerplot

## 8. RNA-Seq reads alignment against the assembled genome:
- Trimming
- indexing
- alignment
- BWA and SAMtools

## 9. Differential expression analysis between rich medium and heat-inactivated serum conditions: 
- DESeq2 for differential expression
- PCA, MA, volcano, and heatmaps and plots

# Extra Analyses
## 1. SPades genome assembly using Illumina and PacBio combined
## 2. Annotation refinement: eggNOG-mapper


# Available Data
## Genome sequencing data (DNA sequencing)
- Illumina short and accurate reads (100 bp, paired-end sequencing)
- PacBio and Nanopore long reads
## RNA-seq data (transcriptomics)
- Illumina HiSeq 2500 (100 bp paired end reads)
- Used to analyze gene expression differences between two conditions
## Tn-seq data (transposon sequencing)
- Single-end on one lane of a Illumina Hiseq 2500 (50 nt)
- ~15 million reads per sample
## Annotation data
From NCBI Genbank database under accession numbers CP014529– CP014535

# Timeline
## Week1
- Metadata table
- FastQC on raw reads
- Read trimming + FastQC
- Evaluate read quality before and after trimming
- Genome assembly
- Evaluate assembly quality
- Perform additional assembly evaluation (extra analysis)
## Week2
- Genome annotation using Prokka
- Annotation refinement (eggNOG or similar)
- Synteny comparison with reference genome
- RNA-seq mapping and quantification
## Week 3
- Differential expression analysis using DESeq2
- Plots (PCA, heatmap, volcano plot)
- Identify significantly differentially expressed genes
- Biological interpretation, analysis, and comparison with paper
## Week 4
Oral presentation preparation