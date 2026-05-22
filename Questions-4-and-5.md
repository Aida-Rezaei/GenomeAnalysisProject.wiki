# Questions for grade 4
## Reads quality control 
### 1. How is the quality of your data?
The data is of high quality since it passed all the tests. There are no adapters, overrepresented sequences, not much duplication sequences (82.79% of the reads remain if deduplicated), uniform read lengths, no undetermined sequence at any base, not contaminated or with non-random sequences such as adapters (GC content is normally distributed and no waring/ fail but since it is a bit skewed there is a systmetoc error which is independent of the base sequence so it is not flagged as error or warning). 

Based on the per-base sequence content graph, there is little to no difference between the bases, so we have a random library since the lines are parallel with each other, except for the first part, which is a little biased sequence composition there (which is usual for most libraries), especially for RNAseq libraries, random hexamers, or fragmented using transposases. This is a technical bias, and it can be corrected by trimming; it usually doesn’t impact downstream analysis much. The Phred score for the Per sequence quality scores is pretty high, so there is a very low probability that the sequence is being misread, and the reads are of high quality. 

### 2. What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?

Per base sequence quality (Bioinformatics Babraham, 2021e)

- The quality decreases over long runs because the sequencing chemistry (the actual chemicals and biological process the machine uses to read DNA) degrades when the length of the read increases/ when the sequence machine keeps reading for a long time. We see an error or error if the quality of the run gets in the red/ poor quality zone. usually, simultaneously, the adapter read0though problem often happens with this issue. 
    - When this issue happens, trimming can be done, which means that the reads are truncated based on their average quality. Because of the adapters, a combined adapter and quality trimming is often done.
- Quality is lost for a short time in the run, but then it is recovered, which results in good quality. If this problem happens, there is a problem with the run, such as bubbles in the floecell. If this problem arises, on the “Per tile sequence quality” graph, we detect this type of error as well. 
    - Trimming should NOT be used since it can remove the good sequences that come later
    - Instead, mask bases during the mapping and assembly steps that you do later
- The library has reads with many different lengths because it shows that there is low coverage.
    - Before taking any action, check how many sequences are responsible for this error by looking at the “Sequence Length Distribution” plot.

Per tile sequence quality (Bioinformatics Babraham, 2021g)
- Transient ptobelms such as bubbles in the flowcell or more serious problems such as smudges or droplets in the flowcell. 
- Overload flowcell: too much DNA is loaded or the machine is crowded. The bad tiles would be gathered in one place rather than being scattered
- If bad tiles are seen over many tiles, that is problematic as well. 
- Any tile with a phred score that is at least 2 units for warning or 5 units for error, lower than the average phred score.

Per sequence quality scores (Bioinformatics Babraham, 2023)
- Warning: The most common average score falls below 27.
- Fail: The most common average score falls below 20
- Why does it drop?
    - The chemistry and the machine's lasers can get tired over long runs
    - A specific subset of sequences gets poorly imaged and gets stuck on the edge of the camera's field of view on the flowcell glass
- Solution: 
    - If you see two peaks (second reason), check the Per Tile Quality graph to see if those poor reads are all due to the machine
    - Trimming to remove the low-quality ends or bad reads, the main analysis

Per Base Sequence Content (Bioinformatics Babraham, 2021d)
- a  sudden, sharp spike: contaminants such as adapter dimers and rRNA at that position
- Some libraries are inherently biased in their sequence composition, such as a library that has been treated with sodium bisulfite, which will then have converted most of the cytosines to thymines, meaning that the base composition has almost no cytosines
- If the adapter sequences are removed aggressively, the ends of the reads might look unbalanced (composition bias), because accidentally,y the reads that look very similar to the adapter were removed.
- solution: trim the adapters or rRNA 

Per sequence GC content (Bioinformatics Babraham, 2021f)
- Warning: The total difference between the data and the perfect curve is seen in more than 15% of the reads.
- Failure: The total difference between the data and the perfect curve is seen in more than 30% of the reads.
- Why?
    - An unusual graph means contamination, meaning that there might be DNA from multiple organisms
    - A sharp peak out of a smooth bell curve shows that there is a technical contamination, such as adapter dimers. 
    - If there are multiple peaks, it means there are biological contaminations where there is DNA from multiple species, since they have different GC contents
- solution
    - check for adapters and trim them
    - Use tools to detect the genome based on different GC content if there are multiple peaks

Per base N content (Bioinformatics Babraham, 2021c)
- Warning: The N content at any position is above 5%.
- Failure: The N content at any position is above 20%.
- Sometimes, there is a small, gradual increase in N percentages at the end of treads because the chemistry gets lowered
- If there is a huge spike at the beginning of the graph, it means the library lacks genetic diversity (all DNA fragments start with the same sequence). The machine camera is calibrated by seeing a mix of different colors, so when a single fragment flashes the same color at the same time, the machine gets blinded and gives up, calling them all "N".
- solution
    - trimming if it is the first scenario, to remove the low-quality reads at the end
    - adjust the library preparation and re-run the sample to recalibrate the camera (also using Per Base Sequence Content graph)

Sequence Length Distribution (Bioinformatics Babraham, 2020b)
- Warning: there are reads with different lengths. Even if just one read has a different length, FastQC would show an error.
- Failure: At least one sequence has a length of 0 (empty).
- The data might already be preprocessed and trimmed, and running FastQC again can get more trimming at the end, so some sequences can have different lengths.
- If the reads are from PacBio or Nanopore, they have different lengths, so a graph with multiple peaks can be seen.
- solution: remove the empty reads (manually using a text editor or trimming) since the cautionary error in alignment.

Sequence Duplication Levels (Bioinformatics Babraham, 2020a)
- Warning: more than 20% of reads are duplicated sequences.
- Failure: more than 50% of reads are duplicated sequences. When overamplifying or starting with too little D, A: the machine will accidentally sequence the same PCR copies over and over
- You try to sequence genes that are not rare or have low RNA copies to detect the rare ones.
- if you target a specific genomic region or small RNA fragments, all fragments start and end aexacte exact samepositions antheyey look like duplicates.
- solution: flag or remove them before m, applying otherwise they affect the results

Overrepresented sequences (Bioinformatics Babraham, 2021b)
- Warning: more than 0.1% of reads are unique sequences.
- Failure: more than 1% of reads are unique sequences.
- Adapter dimers
- small RNA/ miRNA molecules because they aren’t randomly trimmed, many cells yield the same molecule. If a specific viral region or small DNA sequence is targeted, the reads look identical
- If the rRNA is not cleared out, since it makes up the majority of a cell’s RNA, it can dominate the sequencing and lead to overrepresented peaks.
- solution
    - trimming the adapters
    - ignoring if due to small RNA or targeted regions

Adapter Content (Bioinformatics Babraham, 2021a)
- Warning: more than 5% of reads have adapters.
- Failure: more than 10% of reads have adapters.
- The DNA fragments are too short, so the sequencing machine also includes adapters to reach its read length. 
- solution: trimming

## Reads preprocessing 

Illumina reads didn't need trimming since FastQC reports showed passing on all tests. RNAseq samples were trimmed nd these questions were about this.

### 3. How many reads have been discarded after trimming?
<img width="887" height="362" alt="image" src="https://github.com/user-attachments/assets/394d9f10-39f7-4289-9b2d-57304382dc58" />

Figure 1. Screenshot from Google Docs. A table of discarded read numbers

### 4. How can this affect your future analyses and results? 

trimming removes the low-quality bases, adapters, and other contaminations because they can break the alignment and assembly. It can also lower the risk of false positives. Therefore, the next steps would be done more accurately.

### 5. How is the quality of your data after trimming?

Good because most of the reads were not trimmed, and the DE results in later steps showed clear clustering

### 6. What quality threshold did you choose for the leading/trailing/sliding window parameters, and why? (Bolger et al., 2014)

For both BH and serum, leading = 3, trailing = 3, slidingwindow = 4:15, and minlen=36, which are the default settings. The leading and trailing remove any base and the ends and beginnings that have a Phred score of less than 3, which are the low-quality reads. sliding window of 4:15 means the sliding window that is used is 4 bases and stops when the Phred score is below 15. The minlen:36 shows that the reads shorter than 36 are trimmed off. 

## Genome and Metagenome Assembly
### 7. What information can you get from the plots and reports given by the assembler (if you get any)? 

Initially, there are more than 100000 reads with 534 million bases, and 193× coverage. This means that the assembler had enough data to read every base on average 193 times, which is very high, so the sequencing is accurate. After trimming, there were 94 million bases with 34x coverage. Even though the coverage decreased, it is still high enough to build a strong assembly. The assembler categorizes the DNA sequences into unique reads, repeat-containing reads, and repeat-spanning reads. The unique reads include sequences that are found only once. The repeat-containing reads are reads with repetitive regions that are found in other gene regions as well. The repeat-spanning reads are the very long regions that cover a repetitive sequence and show the unique reads on either side of it. The assembler assembles 11 contigs together successfully, where the total length of all pieces combined is 3.12 Mbp. The biggest single piece is 2.76 Mbp, which is almost as large as the chromosome. The other ten fragments are much smaller and plasmids.

### 8. What intermediate steps generate informative output about the assembly? (Phillippy et al., 2021)

1. Correction: The assembler lines up the overlaps and corrects the sequencing errors. The output is the histogram of read lengths and k-mers in raw and corrected reads and the summary of the corrected data, overlaps, and contig lengths.
2. trimming: the low-quality and short reads and chimeric regions were removed. In our case, 89274 reads were removed because they didn't overlap well, and the more confident reads that overlapped were kept.
3. unitigging: the assembler connects the overlapping regions into an assembly graph. The overlap analysis showed that most of the reads were classified as unique. The report also described the repeat structures, overlap confidence, coverage variation, and singleton reads.
4. consensus: the assembler adjusts and proofreads the aligned reads to ensure the bases in the final assembled sequence are accurate.

### 9. How many contigs do you expect? How many do you obtain?

The E.faecium bacteria have one circular chromosome and ten smaller plasmids, which aligns well with what we expected and found: 11 contigs were found. Since the largest contig is 2.76 Mbp, and it is almost the same size as the chromosome, the assembly is successful. There are also 48 small unassembled sequences.

### 10. Do you expect the same result between different assemblers, for the same data? If you tried different assemblers, what differences do you see in the result, and why do you think that is? (Bankevich et al., 2012)

Different assemblers give different results because they use different parameters and algorithms. For instance, Canu is specifically used for PacBio and Nanopore long reads and uses OLC (overlapped-layout consensus). It compares full reads to find the overlaps and results in longer and fewer contigs (more time-consuming, though). SPAdes, on the other hand, is mainly used for a combination of short and long reads and breaks down the reads into k-mers and builds a de Bruijn graph.

Differences:

1. One assembler results in continuous contigs, and the other results in N50 (50 fragmented contigs)
2. The total length of the assembly can be different because one assembly  can remove the assembly while another won’t
3. One assembler is faster but less accurate, but another assembly can be slower but more accurate.

### 11. What are the k-mers? What are the problems and benefits of choosing a small or a large k-mer?

A k-mer is a substring of a DNA sequence with length k. They are used to find the connections and the k-mers overlap with one another.

choosing a small k-mer:
- Pros: high sensitivity since you can find the overlaps easily, even with low coverage
- cons: repetitive regions look identical, and the assembler gets confused since the same pattern is detected at multiple regions

choosing a large k-mer
- Pros: high specificity since you detect more unique sequences and fewer redundant sequences.
- cons: requires a high coverage, and a single sequencing error can lead to a false overlap,p and the assembly can break.

### 12. Some assemblers can include a read-correction step before doing the assembly. What is this step doing?

Since long-read technologies produce errors, read correction is needed. First, the assembler aligns multiple reads from the same genomic region. It detects the most frequently appearing base at a position and corrects the machine error for a base at that specific position for other genomes.

This step is important since the machine errors are cleared before assembly and annotating the genome, so the overlaps can be confidently detected. Otherwise, the machine errors can be confusing, fragmented,e d and incorrect assembly.

## Assembly evaluation 

### 13. How does your assembly compare with the reference assembly? What could have caused the differences?

Our assembly is an almost-complete genome reconstruction with high continuity, but it is more fragmented than the reference assembly. Our assembly has 11 contigs (>= 500 bp) with a total length of 3119082 bp. The largest contig has a length of 2762476 bp, which is close to the size of the chromosome of the bacteria. This indicates that the main chromosome was successfully assembled into a single scaffold, while the other ten contigs are much smaller and are the plasmids (based on the paper).

The differences could have been caused by:

1. Repetitive or highly identical regions (such as rRNA, operons, or transposons) that can increase the read length beyond what the machine sets as the threshold.
2. Sequencing errors that remain even after trimming can still affect the overlap accuracy
3. The plasmids have different copy numbers and high variations, which lead to uneven coverage that can make the assembly inconsistent.

### 14. Do you think your assembly is better/worse than the public one? 

The assembly is a good assembly, but not as good as a reference one since it is more fragmented. 

This assembly has 

1. High continuity: N50 of 2762476
2. L50 is 1, meaning that one contig covers at least half of the genome
3. There are no N bases (based on the FastQC reports), so there are no ambiguities in the assembly
4. The genome size is close to what the paper suggested.

However, our assembly is more fragmented since it has 11 contigs and 48 unassembled sequences, so many of the fragments are not assembled, so ours has a lower quality than the reference assembly.

## Annotation

### 15. What types of features are detected by the software? Would you trust the prediction of some features over others, and why? 

The main features that the software found were CDS, tRNA, and tmRNA. The functional annotations of CDS include transposases, kinases, hydrolases, membrane proteins, and regulatory proteins. However, there are some hypothetical proteins as well.

The rpeductions for tRNA and tmRNA, which are structural RNAs, are very reliable because they show the highly conserved sequences and motifs. They are identified using complex models and algorithms such as covariance models and heuristic algorithms (such as the ones used in ARAGORN) (Laslett, 2004).

The protein-coding genes that were annotated using phylogenetics and alignment tools are also reliable since these tools detect sequences with high similarity and coverage.

The hypothetical proteins, which are prominent, are not reliable. It is possible that their homologous genes/ proteins are not found in the databases (or are with low confidence), or there are weak functional annotations for them.

### 16. How can you evaluate the quality of the obtained functional annotation? 

The quality of the functional annotations can be evaluated by:

1. Comparing with the databases such as NCBI RefSeq, etc.
2. Keeping track of the hypothetical proteins. If there are many of the genes with this label, it means that the alignment parameters are too strict or the organism's genes are not annotated well/ are unknown in the databases. If the number of hypothetical proteins is not a lot, the database contains well-annotated genes of the organism (with homology).
3. If there are housekeeping genes or a complete set of genes involved in a pathway, then the annotations are well (because if some of the genes or subunits are missing, it means they were not detected or annotated correctly).

### 17. How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ?
 
Rather than using the author's direct finding (since I couldn't find them in the paper or figures, and I couldn't access the additional files), I used the "Enterococcus faecium strain E745, complete genome" from NCBI as a reference. According to NCBI, there are 2686 CDS, 72 tRNA genes, and 1tmRNA. The reason for these differences might be that NCBI provides a reference genome that is complete and highly confident, and it is based on numerous alignments, while Prokka is used for a de novo assembly

### 18. How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem?

There are 726 hypothetical proteins in our data (E745.tsv file). Prokka uses an ab initio prediction (Prodigal software) method to predict open reading frames (ORFs) (Elghraoui et al., 2022), but it is difficult to assign functional annotations to them, because their proteins don't match well in protein databases. We would see more hypothetical proteins in bacteria whose genes mutate rapidly or contain many unique genes (because it is hard to annotate them reliably). As seen before, our data contains many fragmented sequences/ contigs as well, so they are categorized as "hypothetical proteins". To resolve this issue, protein databases such as Pfam can be used, since they use a hidden Markov model (HMM) to find the conserved motifs (Triant & Pearson, 2015). We can also use AlphaFold2 to predict their 3D structures and then look for proteins with similar structures and sequences, since if both of these are similar, the functions are similar.

## Mapping 
### 19. What percentage of your reads map back to your contigs? Why do you think that is? 

Overall, RNAseq reads were mapped well to the assembly. This means that our assembly is accurate and represents the coding regions well. 

In the BH samples
- ERR1797972: 97.74% of the reads were mapped accurately
- ERR1797973: 98.06% of the reads were mapped accurately
- ERR1797974: 97.48% of the reads were mapped accurately

In the serum samples:
- ERR1797969: 95.92% of the reads were mapped accurately
- ERR1797970: 95.58% of the reads were mapped accurately
- ERR1797971: 94.80% of the reads were mapped accurately

The mapping is lower in the human serum than in the BH samples because the conditions in the serum can cause stress that can repress the expression of certain genes. It is also possible that these conditions caused a contamination.   

### 20. What do you interpret from your read coverage differences across the genome?

The regions that have high coverage include genes that have an essential function; they are expressed more. some of these genes we have functional annotations of from earlier steps and according to the paper, some of these genes are involved in the growth and survival of the bacteria under BH and serum conditions.

The regions that have low coverage contain genes that are only highly expressed (or repressed) when the bacteria are cultured in either BH or serum conditions because they might be linked to pathways that are regulated under/ without the presence of stress or nutrient-level conditions. 

### 21.  Do you see big differences between replicates?

There are insignificant differences between the mapping percentages of the replicates under each condition, which means that the sampling under each condition was unbiased and the experiment is reproducible, so the quality of the reads and sequences was not only high (because of high percentages) but also almost equal, which prevents error in the upcoming steps.

## Read counting
### 22. What is the distribution of the counts per gene (plot a histogram of read counts per gene)? Are most genes expressed? How many counts would indicate that a gene is expressed?

The read counts per gene had a very high skewed distribution without taking the log, and the graph was really hard to read, so they were normalized using log. The graph is still skewed, but a little less. The shows that there are many genes whose expression is low, and there are a few genes that have really high expression. This is expected from bacterial RNAseq results since housekeeping genes and genes involved in prominent metabolic pathways or pathways important for survival. The graphs for BH and serum look very similar, meaning that there are genes that are expressed highly in both conditions and under-expressed under both conditions. 

In addition, the summary of the counts shows that there are millions of reads assigned to the genes (the columns are the conditions BH1-3 and Serum 1-3, but they had long names, so not included here). This indicates there is a high coverage. Since there are also many unassigned and no feature reads, it means that these reads are from untranslated (introns and intergenic) regions, or they didn't have annotations. Usually, a count of at least 10 shows the gene is expressed for RNA-seq data (Hart et al., 2013).

## Expression analyses  
### 23. If your expression results differ from those in the published article, why could it be? 

The results are different from what the paper presents. The paper uses a q-value < 0.001 and a fold-change threshold>2 or < 0.5 for differential analysis. However, in our analysis, the adjusted p-value < 0.05 is used. Therefore, the differentially expressed gene set is different. The normalization methods are also different. In addition, the paper used the E745 reference genome for both chromosomes and plasmids. There are differences in the prior steps (trimming, assembly, annotation, and mapping methods), which can lead to different gene counts. The paper didn't mention which tools were used for RNAseq, but I used DESeq2. They could have used other tools that can use different algorithms, leading to different outcomes. Also, the parameters that are used might be different than what the paper used. Moreover, the paper uses Celera, but we used Canu. Even though they use the same algorithm, OLC, Canu is much more refined and accurate. 

### 24. How do the different samples and replicates cluster together? 

The PCA plot and heatmap show clear clusters for both conditions. In the PCA plot, the clusters are distinct from each other along the PC1 axis, which mainly explains most of the variance between different conditions. Since the clusters are distinct from each other and the replicates/ nodes are close to one another in a cluster, it shows that the contamination does not affect the clusters and the nodes are correctly classified and sampled. The PC2 axis represents much less variation, meaning that the three replicates in each condition are very close to each other because there is less variation between them (expected because the experiment was repeated/ sampled three times, unless sampling or lab error happened!) The reason that BH samples look less close might be because of sampling error in the lab or contamination!

The heatmap confirms the PCA results, because the clusters of BH and serum replicates are distinct from the other conditions. By looking at the dendograms on the histogram edges, the length of the branches between the conditions is larger than the length of the branches between the replicates of the same condition, meaning that the difference in the condition leads to different gene expressions. 

The MA plot also shows that some gene expressions have a log fold change of 0, but many gene expressions increased or decreased significantly at the serum level. The paper mentions there are 860 DE genes (we don't have an exact number, but that is a large number and consistent with our graph).

### 25. How did you sort your differential expression results? Why?

We sorted the differential expression results using adjusted p-value results and log2 fold changes. Adjusted p-values were used in ascending order because the smaller the value, the more statistically significant the result is. The log2 fold changes are also considered, but in descending order, because the larger the log2 fold (taking absolute-value-wise!), the more differentially the gene is expressed comparing Bh and serum conditions. Therefore, we are interested in genes that have the lowest adjusted p-values yet the highest log2 fold changes (absolute value because negative means downregulation).

### 26. Do you need a normalization step? What would you normalize against? Does DESeq do it?

Normalization is necessary. As seen in the gene count histogram, the raw numbers can give abnormal graphs and skewness, so the expression of many genes would be masked. The normalization of the gene expressions for each condition and replicate that was done here is a log transformation, as it was evident from the graphs, since DESeq already does it. 

### 27. What would you do to increase the statistical power of your expression analysis?

To increase the statistical power, the number of replicates for each condition can increase because the uncertainty would decrease. Other libraries, such as limma,  can be used instead of DESeq2, which are more accurate in differential expression since they use a different algorithm and filtering. Some genes have a very low expression, so they are masked during analysis; it would be useful to increase their coverage or abundance to make them easier to study. 

# Questions for grade 5: paper 1
## Genome assembly with Nanopore and Illumina reads
### 1. Which assembly is more suitable for downstream analyses? Why?

Between the contigs and scaffold assemblies, the scaffold assembly is much larger, with 1043984 reads (with the contig being 653079 bp), even though the total lengths of both assemblies are almost the same. The scaffold assembly is much better for downstream analysis because it is less fragmented, is more continuous, and has a larger maximum length. Therefore, it can give us a more accurate assembly.

### 2. What is the size of the largest contig of each assembly?

The scaffold assembly is 1043984, and the contig assembly is 653079 bp.

### 3. Which assembly do you think is more accurate?

The scaffolds assembly might be more accurate than contig scaffolds because it is less fragmented and more continuous, but maybe it is a better idea to evaluate them, do DE analysis, and compare the results (time-consuming, but it is more accurate).

### 4. Compare total assembly length to known/expected genome size. 

The assembly length is nearly equal for both assemblies (3136909 bp for the contig assembly and 3143299 for the scaffold assembly). However, the chromosome is 2.77 Mb, which is much shorter than both assemblies. This can be because our assemblies include the plasmids and small, fragmented sequences as well.

## Annotation refinement
### 6. Pick one protein annotated by EggNOG and further investigate its predicted function. Use the available information, such as the orthologous group (OG) assignment, associated KEGG pathways, and KEGG reactions, to better understand its possible biological role. Pick a few of the IDs, explain what they represent, and whether they contribute in some way to the functional classification of the protein.

 Looking at a protein like MLEICMEO_01407, which has a seed ortholog ID of 565664.EFXG_00001 is a transcriptional regulatory protein C-terminal, vanR. It has a COG ID of COG0745, which, according to NCBI (NCBI, 2025b), belongs to "DNA-binding response regulator, OmpR family, contains REC and winged-helix (wHTH) domain". There is no KO assigned for this protein by EggNOG, but after searching the KEGG database with vanR and OmpR entries, the KO that matched were: K18344, K18349, and K18352, all of which are involved in response regulation. This protein's Pfam domains are Response_reg and Trans_reg_C. The Response_reg shows that it is involved in response regulation (as KEGG says too), and the Trans_reg_C domain might be involved in transcription regulation. 

The gene vanR encodes for a regulatory protein that forms a two-component regulatory system with va,n, S, which is a histidine kinase. Together, this complex is involved in vancomycin resistance. The paper also supports the idea that vancomycin resistance is seen in E745 as one of its main properties.

Another protein ID is MLEICMEO_00015, with the seed ortholog 565664.EFXG_02644. It has a COG number COG0710 and as a COG symbol AroD (gene is aroD). It is involved in the biosynthesis of aromatic amino acids (NCBI, 2025a). The KEGG pathways in which it is involved in the 3rd step of the chorismate pathway, involved in aromatic aminobiosynthesis,s and catalyzes the cis-dehydroquinate (DHQ) and introduces the 1st double bond of the aromatic ring to yield 3-dehydroshikimate. The KEGG KO pathway ID it is involved in is KO3785.

### 7. The strain of E. faecium that is studied in this paper is predicted to be resistant to vancomycin. How many of the genes that belong to the operon that confers resistance to vancomycin can be found in the annotation provided by eggnog? If you could not find all of them, which other resources could you use to do it?

The genes involved in vancomycin resistance include vanA, vanC, vanB, vanD, vanE, vanG, vanL, vanM, and vanN (Andriani et al., 2024). In the annotation file from EggNog, there are no annotations for any of the above operons, except for vanB,  which has 2 annotations. This shows that our assembly is fragmented (which we have observed before) and incomplete because most of the mentioned operons are not found. To identify or study the missing operons, BLAST can be used to search for the operon sequences in E745. AMRFinderPlus can also be used because it can detect the antimicrobial resistant genes (which can include antibiotic/vancomycin-resistant genes) and mutations that can happen (Feldgarden et al., 2021). 

### 8. Use KEGG Mapper to evaluate the completeness of relevant metabolic pathways, focus on one that seems to be partially incomplete (missing one or a few genes), and see if the gene/genes missing can be found by other methods (blast…). Do you think the pathway could still be functional? Has this absence been reported in closely related strains or species?

This implies that Benzoate is degraded through a different pathway with different genes. It is also possible that this pathway is different across different strains. The KEGG Mapper says atoB and ACAT are the same, though. One of the genes,praC, is found to be called xylH as well (1911705..1912910), which is found in the chromosome using Blast. The gene catE is also found in E745 chromosome (826333..827202). However, the gene pcaC was not found in this strain. The pathway is functional, but different enzymes are involved. It is also possible that the functional annotations are not correct or complete. None of the genes are found in a closely related strain such as C5848. Blastp was done over the CDS of catE, which is found in the VOC family protein of Enterococcus thailandicus and Enterococcus hirae. The xylH gene is found orthologously as a multiple monosaccharide ABC transporter permease in Enterococcus asini and Enterococcus casseliflavus.
