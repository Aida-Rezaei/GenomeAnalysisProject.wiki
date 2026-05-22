Looking at a protein like MLEICMEO_01407, which has a seed ortholog ID of 565664.EFXG_00001 is a transcriptional regulatory protein C-terminal, vanR. It has a COG ID of COG0745, which, according to NCBI (NCBI, 2025b), belongs to "DNA-binding response regulator, OmpR family, contains REC and winged-helix (wHTH) domain". There is no KO assigned for this protein by EggNOG, but after searching the KEGG database with vanR and OmpR entries, the KO that matched were: K18344, K18349, and K18352, all of which are involved in response regulation.

<img width="746" height="129" alt="image" src="https://github.com/user-attachments/assets/33efea6a-d8fb-489d-bcb5-eea358cbf5ae" />

**Fig 49.** The KEGG KO pathways involved with vanR

This protein's Pfam domains are Response_reg and Trans_reg_C. The Response_reg shows that it is involved in response regulation (as KEGG says too), and the Trans_reg_C domain might be involved in transcription regulation. 

The gene vanR encodes a regulatory protein that forms a two-component regulatory system with vanS, which is a histidine kinase. Together, this complex is involved in vancomycin resistance (Hong et al., 2008). The paper also supports the idea that vancomycin resistance is seen in E745 as one of its main properties.

Another protein ID is MLEICMEO_00015, with the seed ortholog 565664.EFXG_02644. It has a COG number COG0710 and as a COG symbol AroD (gene is aroD). It is involved in the biosynthesis of aromatic amino acids (NCBI, 2025a). The KEGG pathways in which it is involved in the 3rd step of the chorismate pathway, are involved in aromatic amino acid biosynthesis, catalyzing the cis-dehydroquinaDHQ), introducing the 1st double bond of the aromatic ring to yield 3-dehydroshikimate. The KEGG KO pathway ID it is involved in is KO3785.

<img width="1879" height="168" alt="image" src="https://github.com/user-attachments/assets/6332650e-3f29-465e-833b-bcb081f49f40" />

**Fig 50.** EggNogg annotation on MLEICMEO_00015  

The genes involved in vancomycin resistance include vanA, vanC, vanB, vanD, vanE, vanG, vanL, vanM, and vanN (Andriani et al., 2024). In the annotation file from EggNog, there are no annotations for any of the above operons, except for vanB, which has 2 annotations. This shows that our assembly is fragmented (which we have observed before) and incomplete because most of the mentioned operons are not found. To identify or study the missing operons, BLAST can be used to search for the operon sequences in E745. AMRFinderPlus can also be used because it can detect the antimicrobial resistant genes (which can include antibiotic/vancomycin resistant genes) and mutations that can happen (Feldgarden et al., 2021). 

The pathway that was chosen to study using KEGG Mapper is map00362, corresponding to Benzoate degradation. In our assembly, we don't have any of these. Instead, we have cppA, yphJ, atoB, and dmpl. 

<img width="1546" height="246" alt="image" src="https://github.com/user-attachments/assets/7fd91e7d-ed56-42cb-b115-42e44e9df669" />

**Fig 51.** KEGG Mapper KO details on Benzoate degradation

This implies that Benzoate is degraded through a different pathway with different genes. It is also possible that this pathway is different across different strains. The KEGG Mapper says atoB and ACAT are the same, though. One of the genes,praCpra, C   is found to be called xylH as well (1911705..1912910), which is found in the chromosome using Blast. The gene catE is also found in E745 chromosome (826333..827202). However, the gene pcaC was not found in this strain. The pathway is functional, but different enzymes are involved. It is also possible that the functional annotations are not correct or complete. None of the genes are found in a closely related strain such as C5848. Blastp was done over the CDS of cat,  E, which is found in the VOC family protein of Enterococcus thailandicuandmd EnterococcuhirTheThe xylHene is found orthologous to a s multiple monosaccharide ABC transporter permease in Enterococcus asini and Enterococcus casseliflavus. 

