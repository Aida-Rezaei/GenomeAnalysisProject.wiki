The main annotation was done using Prokka since our genome is bacterial DNA.
The main fetaures that the software found were CDS, tRNA, and tmRNA. The functional annotations of CDS include transposases, kinases, hydrolases, membrane proteins, and regulatory proteins. However, there are some hypothetical proteins as well.
The rpeductions for tRNA and tmRNA which are structural RNAs are very reliable because they show the highly consvered sequences and motfis. They are identified using complex models and algorithms such as covariance models and heuristic algorithms (such as the ones used in ARAGORN) https://academic.oup.com/nar/article/32/1/11/1194008 

The protein-coding genes that were nnotated using phylogneteics and alignment tools are also reliable since these tools detect sequences with high similarity and coverage.
The hypothetical proteins, which are prominent, are not reliable. It is possible that their homologous genes/ proteins are not found in the databases (or are with low confidence) or there are weak functional annotations for them. 
<img width="348" height="150" alt="image" src="https://github.com/user-attachments/assets/20c9ef56-1ca0-4bec-9857-948f7b05a29d" />
<img width="1047" height="855" alt="image" src="https://github.com/user-attachments/assets/5d212292-54e8-4a08-97de-f4a7ad17e6de" />

The quality of the functional annotations can be evaluated by:
1. Comparing with the databases such as NCBI RefSeq, etc.
2. Keeping track of the hypothetical proteins. If there are many of the genes with this label, it means that the alignment parameters are too strict or the organism's genes are not annotated well/ are unknown in the databases. If the number of hypothetical proteins is not a lot, the database contains well-annotated genes of the organism (with homology).
3. If there are housekeeping genes or a complete set of genes involved in a pathway, then the annotations are well (because if some of the genes or subunits are missing, it means they were not detected or annotated correctly).

Prokka detected 3103 CDS, 70 tRNA genes, and 1 tmRNA gene across 11 contigs with 3119082 bp. As mentioned earlier, there are various functional annotations for the genes, some of which include transposases (such as ISEf1), recombinases (XerC protein family), histidine kinases, response regulators, membrane channels and transporters, and enzymes involved in metabolic pathways. 
Rather than using the author's direct finding (since I couldn't find them in the paper or figures and I couldn't access the additional files), I used the 