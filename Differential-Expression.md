The results are different from what the paper presents. The paper uses a q-value < 0.001 and a fold-change threshold>2 or < 0.5 for differential analysis. However, in our analysis, the adjusted p-value < 0.05 is used. Therefore, the differentially expressed gene set is different. The normalization methods are also different. In addition, the paper used the E745 reference genome for both chromosomes and plasmids. There are differences in the prior steps (trimming, assembly, annotation, and mapping methods), which can lead to different gene counts. The paper didn't mention which tools were used for RNAseq, but I used DESeq2. They could have used other tools that can use different algorithms, leading to different outcomes. Also, the parameters that are used might be different than what the paper used. Moreover, the paper uses Celera, but we used Canu. Even though they use the same algorithm, OLC, Canu is much more refined and accurate. 

The PCA plot and heatmap show clear clusters for both conditions. In the PCA plot, the clusters are distinct from each other along the PC1 axis, which mainly explains most of the variance between different conditions. Since the clusters are distinct from each other and the replicates/ nodes are close to one another in a cluster, it shows the contamination does not much affect the clusters and the nodes are correctly classified and sampled. The PC2 axis represents much less variation, meaning that the three replicates in each condition are very close to each other because there is less variation between them (expected because the experiment was repeated/ sampled three times, unless sampling or lab error happened!) The reason that BH samples look less close might be because of sampling error in the lab or contamination!

<img width="1000" height="800" alt="PCA_plot" src="https://github.com/user-attachments/assets/a5c22b13-fec4-4edc-93ff-3e5078ad0e42" />

**Fig 42.** PCA plot

The heatmap confirms the PCA results, because the clusters of BH and serum replicates are distinct from the other conditions. By looking at the dendograms on the histogram edges, the length of the branches between the conditions is larger than the length of the branches between the replicates of the same condition, meaning that the difference in the condition leads to different gene expressions. 

<img width="1000" height="800" alt="88888Volcano_plot" src="https://github.com/user-attachments/assets/e47a274d-867c-4d08-98ae-edd9025eacc0" />

**Fig 43.** Heatmap of differentially expressed genes

The MA plot and volcano plot also show that some gene expressions have a log fold change of 0, but many gene expressions increased or decreased significantly at the serum level. 

<img width="1000" height="800" alt="MA_plot" src="https://github.com/user-attachments/assets/17fabc92-e12f-4852-9d9b-092071fb139e" />

**Fig 44.** MA plot of gene expressions

<img width="1200" height="1000" alt="Sample_clustering_heatmap" src="https://github.com/user-attachments/assets/2d368ff2-2cce-47df-92e4-c3cad7b1336a" />

**Fig 45.** Volcano plot of gene expressions

We sorted the differential expression results using adjusted p-value results and log2 fold changes. Adjusted p-values were used in ascending order because the smaller the value, the more statistically significant the result is. The log2 fold changes are also considered, but in descending order, because the larger the log2 fold (taking absolute-value-wise!), the more differentially the gene is expressed comparing Bh and serum conditions. Therefore, we are interested in genes that have the lowest adjusted p-values yet the highest log2 fold changes (absolute value because negative means downregulation).

