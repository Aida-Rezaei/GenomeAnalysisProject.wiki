The main annotation was done using Prokka since our genome is bacterial DNA.

The main fetaures that the software found were CDS, tRNA, and tmRNA. Some of the functional annotations of CDS include transposases, kinases, hydrolases, membrane proteins, and regulatory proteins. However, there are some hypothetical proteins as well.

The rpeductions for tRNA and tmRNA which are structural RNAs are very reliable because they show the highly consvered sequences and motfis. They are identified using complex models and algorithms such as covariance models and heuristic algorithms (such as the ones used in ARAGORN) (Laslett, 2004).

The protein-coding genes that were annotated using phylogenetics and alignment tools are also reliable since these tools detect sequences with high similarity and coverage.

The hypothetical proteins, which are prominent, are not reliable. It is possible that their homologous genes/ proteins are not found in the databases (or are with low confidence) or there are weak functional annotations for them. 

<img width="348" height="150" alt="image" src="https://github.com/user-attachments/assets/20c9ef56-1ca0-4bec-9857-948f7b05a29d" />

**Fig.34** Prokka Annotation Summary

<img width="1047" height="855" alt="image" src="https://github.com/user-attachments/assets/5d212292-54e8-4a08-97de-f4a7ad17e6de" />

**Fig.35** Detailed genomic annotation of Prokka

The quality of the functional annotations can be evaluated by:
1. Comparing with the databases such as NCBI RefSeq, etc.
2. Keeping track of the hypothetical proteins. If there are many of the genes with this label, it means that the alignment parameters are too strict or the organism's genes are not annotated well/ are unknown in the databases. If the number of hypothetical proteins is not a lot, the database contains well-annotated genes of the organism (with homology).
3. If there are housekeeping genes or a complete set of genes involved in a pathway, then the annotations are well (because if some of the genes or subunits are missing, it means they were not detected or annotated correctly).

Prokka detected 3103 CDS, 70 tRNA genes, and 1 tmRNA gene across 11 contigs with 3119082 bp. As mentioned earlier, there are various functional annotations for the genes, some of which include transposases (such as ISEf1), recombinases (XerC protein family), histidine kinases, response regulators, membrane channels and transporters, and enzymes involved in metabolic pathways. 

Rather than using the author's direct finding (since I couldn't find them in the paper or figures and I couldn't access the additional files), I used the "Enterococcus faecium strain E745, complete genome" from NCBI as a reference. According to NCBI, there are 2686 CDS, 72 tRNA genes, and 1tmRNA. The reason for these differences might be because NCBI provides a reference genome which is complete and highly confident and it is based on numerous alignemnts while Prokka is used for a de novo

There are 726 hypothetical proteins in our data (E745.tsv file). Prokka uses an ab initio prediction (Prodigal software) method to predict open reading frames (ORFs) (Elghraoui et al., 2022), but it is difficult to assign functional annotations to them, because their proteins don't match well in protein databases. We would see more hypothetical proteins in bacteria whose genes mutate rapidly or contain many unique genes (because it is hard to annotate them reliably). As seen before, our data contains many fragmented sequences/ contigs as well, so they are categorized as "hypothetical proteins". To resolve this issue, protein databases such as Pfam can be used, since they use a hidden Markov model (HMM) to find the conserved motifs (Triant & Pearson, 2015). We can also use AlphaFold2 to predict their 3D structures and then look for proteins with similar structures and sequences, since if both of these are similar, the functions are similar.
