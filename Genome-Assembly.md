The genome assembly was done using Canu on PacBio reads.

<img width="529" height="152" alt="image" src="https://github.com/user-attachments/assets/5058e0b0-cf17-4500-ac88-904f5bd804da" />

**Fig.19** Correction reads on Canu assembly with PacBio

Initially, there are more than 100000 reads with 534 million bases, and 193× coverage. This means that the assembler had enough data to read every base on average 193 times, which is very high, so the sequencing is accurate.

<img width="619" height="644" alt="image" src="https://github.com/user-attachments/assets/165369e8-fb4b-49f1-b910-d3ef7059c82f" />

**Fig.20** Histogram of raw reads

The distribution of the length of raw reads shows that most reads fall between 1,000 bp and 12,000 bp, meaning that the reads have different sizes (as seen in the FastQC reports section Sequence Length Distribution).

<img width="743" height="764" alt="image" src="https://github.com/user-attachments/assets/69d281b5-84b6-45a8-be7e-0b67300a270b" />

**Fig.21** Correction/MERs 

The k-mer analysis before trimming shows that there is a highly repetitive structure since no unique k-mers were detected, so there is an extensive repeat structure and content present in the genome.

<img width="461" height="124" alt="image" src="https://github.com/user-attachments/assets/b03ca583-653d-4887-b71c-6c0506255184" />

**Fig.22** Trimming reads 

<img width="652" height="152" alt="image" src="https://github.com/user-attachments/assets/cf8bc59d-d491-414d-b5f6-067df6c7b5a5" />

**Fig.23** Trimming reads output

After trimming, there were 98 million bases with 35.71x coverage. Even though the coverage decreased and a large portion of the reads (89274 low-quality reads) were trimmed, it is still high enough to build a strong assembly. 

<img width="849" height="512" alt="image" src="https://github.com/user-attachments/assets/d36b111b-50db-48f3-97ae-f2d56b44223c" />

**Fig.24** Untigging/contigs

<img width="834" height="511" alt="image" src="https://github.com/user-attachments/assets/c885d4b5-59ec-4918-9d27-e3887992bf9d" />

**Fig.25** Untigging/ consensus

The assembler categorizes the DNA sequences into unique reads, repeat-containing reads, and repeat-spanning reads. The unique reads include sequences that are found only once. The repeat-containing reads are reads with repetitive regions that are found in other gene regions as well. The repeat-spanning reads are the very long regions that cover a repetitive sequence and show the unique reads on either side of it. The assembler successfully assembles 11 contigs, with a total length of 3.12 Mbp. The biggest single piece is 2.76 Mbp, which is almost as large as the chromosome. Of the other ten, six of the fragments are much smaller and plasmids, according to the paper.

The intermediate steps involve:

1. Correction

<img width="823" height="602" alt="image" src="https://github.com/user-attachments/assets/b9fa9eb1-3b04-453c-8955-ccb7d6eeffe4" />

**Fig.26** correction of the reads and statistics

The assembler lines up the overlaps and corrects the sequencing errors. The output is the histogram of read lengths and k-mers in raw and corrected reads and the summary of the corrected data, overlaps, and contig lengths.

2. Trimming

<img width="908" height="614" alt="image" src="https://github.com/user-attachments/assets/d066f971-14d5-4f10-b843-3ee4774c49d1" />

**Fig.27** trimming/ trimming parameters, input and output reads, and trimming details

The low-quality and short reads and chimeric regions were removed. In our case, 89274 reads were removed because they didn't overlap well, and the more confident reads that overlapped were kept.

3. Unitigging

<img width="629" height="767" alt="image" src="https://github.com/user-attachments/assets/67eeb7bb-5e9f-4666-bac0-e75652aad869" />

**Fig.28** untigging/ reads

<img width="1412" height="385" alt="image" src="https://github.com/user-attachments/assets/f396cd8b-2986-4883-bd84-836f719f5627" />

**Fig.29** correction of overlaps statsitics

The assembler connects the overlapping regions into an assembly graph. The overlap analysis showed that most of the reads were classified as unique. The report also described the repeat structures, overlap confidence, coverage variation, and singleton reads.

4. Consensus
The assembler adjusts and proofreads the aligned reads to ensure the bases in the final assembled sequence are accurate. 

<img width="840" height="131" alt="image" src="https://github.com/user-attachments/assets/71e2353b-dfd1-4ce1-b6c0-a8adbd29909a" />

**Fig.30** untigging/ contigs

<img width="834" height="124" alt="image" src="https://github.com/user-attachments/assets/c5d3724d-d602-405c-8c5d-38f75f321eb7" />

**Fig.31** untigging/ consensus

The E.faecium bacteria have one circular chromosome and six smaller plasmids, which aligns well with what we expected and found: 11 contigs were found. There are also 48 small unassembled sequences.

<img width="428" height="362" alt="image" src="https://github.com/user-attachments/assets/00ba4734-c5fb-4081-9ada-a40a9d359556" />

<img width="426" height="370" alt="image" src="https://github.com/user-attachments/assets/25a55977-1672-4cf6-8c54-c6b8d85dae72" />

**Fig.32** contigs of different sizes in the genome

Since the largest contig is 2.76 Mbp, and it is almost the same size as the chromosome, the assembly is successful. 
