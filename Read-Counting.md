<img width="600" height="371" alt="Log-transformed Average Counts Per Gene" src="https://github.com/user-attachments/assets/7cc2faf5-dc1a-48b3-b8b8-d7d72a08215d" />

**Fig 38.** Log-transformed Average Counts Per Gene for both BH and Serum combined

<img width="600" height="371" alt="Log-transformed BH Counts Per Gene" src="https://github.com/user-attachments/assets/8538c698-1b72-429d-b4e5-b4b1092520bb" />

**Fig 39.** Log-transformed Average Counts Per Gene for BH

<img width="600" height="371" alt="Log-transformed Average Serum Counts Per Gene" src="https://github.com/user-attachments/assets/644936c2-9043-494b-9bd0-eb0c76b0ca7c" />

**Fig 40.** Log-transformed Average Counts Per Gene for Serum

The read counts per gene had a very high skewed distribution without taking the log, and the graph was really hard to read, so they were normalized using log. The graph is still skewed, but a little less. The shows that there are many genes whose expression is low, and there are a few genes that have really high expression. This is expected from bacterial RNAseq results since housekeeping genes and genes involved in prominent metabolic pathways or pathways important for survival. The graphs for BH and serum look very similar, meaning that there are genes that are expressed highly in both conditions and under-expressed under both conditions. 

In addition, the summary of the counts shows that there are millions of reads assigned to the genes. This indicates there is a high coverage:

<img width="929" height="383" alt="image" src="https://github.com/user-attachments/assets/5c4a6d4d-9c7b-4aca-b88a-db05b65f0939" />

**Fig 41.** the summary of the count. the columns are the conditions BH1-3 and Serum 1-3, but they had long names, so not included here

Since there are also many unassigned and no feature reads, it means that these reads are from untranslated (introns and intergenic) regions or they didn't have annotations.