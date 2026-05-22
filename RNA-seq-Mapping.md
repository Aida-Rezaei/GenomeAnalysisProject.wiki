Overall, RNAseq reads were mapped well to the assembly. This means that our assembly is accurate and represents the coding regions well. 

In the BH samples
- ERR1797972: 97.74% of the reads were mapped accurately
- ERR1797973: 98.06% of the reads were mapped accurately
- ERR1797974: 97.48% of the reads were mapped accurately

<img width="1118" height="474" alt="image" src="https://github.com/user-attachments/assets/74ce77ab-ab1e-4b1a-99d0-f7de800d03ad" />

**Fig 35.** RNAseq BWA and SAMtools results for BH conditions

In the serum samples:
- ERR1797969: 95.92% of the reads were mapped accurately
- ERR1797970: 95.58% of the reads were mapped accurately
- ERR1797971: 94.80% of the reads were mapped accurately

<img width="1198" height="485" alt="image" src="https://github.com/user-attachments/assets/fdd103e7-16f2-4171-8705-0612d31cfd35" />

**Fig 36.** RNAseq BWA and SAMtools results for Serum conditions

The mapping is lower in the human serum than in the BH samples because the conditions in the serum can cause a stress that can repress the expression of certain genes. It is also possible that these conditions caused a contamination.   

There are insignificant differences between the mapping percentages of the replicates under each condition, which means that the sampling under each condition was unbiased and the experiment is reproducible, so the quality of the reads and sequences were not only high (because of high percentages) but also almost equal which prevents error in the upcoming steps.