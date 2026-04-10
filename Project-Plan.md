# Topic
Re-analysis of *Zhang et al. 2017* paper: RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant *Enterococcus faecium* during growth in human serum

# Main Aim
The aim of the project is to re-analyze the RNA-seq and genomic data, annotation, and differential expression analysis (between nutrient-rich medium/ BHI and heat-activated serum) and compare the findings with those of the paper and if it supports its claims and find out strongly differentially expressed genes and limitations of the analysis

# Research Questions
1. Which genes are differentially expressed between rich medium and human serum? What are their functions? (and compare then to what paper states)
2. How do pathways (even non-essential) involved in cell wall and membrane construction impact the survival and growth of the bacteria (fitness) in low-nutrient environments? Any other pathways involved not specified in the paper?
3. Changes in gene expression of genes during growth in serum vs rich-nutrient environment (and compare t to RNA-seq results of the paper)
4. Are all the differentially expressed genes that were identified connected to growth conditions? Why/ why not?
5. Which genes involved in purine metabolism are upregulated in serum during growth?
6. Are _pyrK2_ and _manY2_ upregulated when environment is in low-nutrient environment such as in blood serum?
7. How is the differential expression of purL, purH, and purD impacted in serum during growth?

# Hypothesis
The findings and biological interpretation match those of the paper

# Steps 
1. Reads quality check (before and after): FastQC: 10 min
2. Reads preprocessing trimming: Trimmomatic: 50 min/file
*Should I use Pacific Biosciences RS II SMRT for above instead since we do Genome assembly with PacBio reads later?) *
3. Genome assembly with PacBio reads: Celera assembler (version 8.1) or Spades: 2h
4. Assembly evaluation: Correcting assembled contigs by aligning Illumina reads using BWA (version 0.7.9a and same settings as paper) or BUSCO or Quest UPPMAX (I don't know which one to use) ~15 min
5. Discarding contigs with low-coverage
6. Aligning the remaining contigs against the NCBI Genbank database (for plasmid detection)
7. Structural and functional annotation: Prokka locally UPPMAX: 5min
8. Synteny comparison with a closely related genome: whole genome alignment with MUMmerplot and D-Genies (for visualization) and maybe Blastn. Orthofinder can be used too (I'm not sure about this step actually)
9. RNA-Seq reads alignment against the assembled genome: BWA UPPMAX: 30 min
10. Differential expression analysis between rich medium and heat-inactivated serum conditions: HTSeq for feature reading and DESeq2 for differential expression: 2-7 hours

# Extra Analyses
1. Assembly evaluation (extra methods): Merqury UPPMAX
2. Annotation refinement: eggNOG-mapper and MUMmerplot UPPMAX: 13 hours
3. Plasmid identification: not sure about this part but my guess is to do steps 2-4, then BLAST (blastn) to identify plasmid sequences, then BWA and SAMtools (version 0.1.18) to determine the sequence coverage of chromosomal and plasmid sequences. For visualization IGV or Artemis can be used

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
- Plasmid identification
- Synteny comparison with reference genome
- RNA-seq mapping and quantification
## Week 3
- Differential expression analysis using DESeq2
- Plots (PCA, heatmap, volcano plot)
- Identify significantly differentially expressed genes
- Biological interpretation, analysis, and comparison with paper
## Week 4
Oral presentation preparation