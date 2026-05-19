The genome assembly was done using Canu on PacBio reads.
<img width="529" height="152" alt="image" src="https://github.com/user-attachments/assets/5058e0b0-cf17-4500-ac88-904f5bd804da" />
Initially, there are more than 100000 reads with 534 million bases, and 193× coverage. This means that the assembler had enough data to read every base on average 193 times, which is very high, so the sequencing is accurate.
<img width="619" height="644" alt="image" src="https://github.com/user-attachments/assets/165369e8-fb4b-49f1-b910-d3ef7059c82f" />
The distribution of the length of raw reads shows that most reads fall between 1,000 bp and 12,000 bp, meaning that the reads have different sizes (as seen in the FastQC reports section Sequence Length Distribution).
<img width="743" height="764" alt="image" src="https://github.com/user-attachments/assets/69d281b5-84b6-45a8-be7e-0b67300a270b" />
The k-mer analysis before trimming shows that there is a highly repetitive structure since no unique k-mers were detected, so there is an extensive repeat structure and content present in the genome.
<img width="461" height="124" alt="image" src="https://github.com/user-attachments/assets/b03ca583-653d-4887-b71c-6c0506255184" />
<img width="934" height="617" alt="image" src="https://github.com/user-attachments/assets/89c2e793-e537-42f6-8f8f-f948afbc50ac" />
After trimming, there were 98 million bases with 35.71x coverage. Even though the coverage decreased and a large portion of the reads (89274 low-quality reads) were trimmed, it is still high enough to build a strong assembly. 
<img width="849" height="512" alt="image" src="https://github.com/user-attachments/assets/d36b111b-50db-48f3-97ae-f2d56b44223c" />
<img width="834" height="511" alt="image" src="https://github.com/user-attachments/assets/c885d4b5-59ec-4918-9d27-e3887992bf9d" />
The assembler categorizes the DNA sequences into unique reads, repeat-containing reads, and repeat-spanning reads. The unique reads include sequences that are found only once. The repeat-containing reads are reads with repetitive regions that are found in other gene regions as well. The repeat-spanning reads are the very long regions that cover a repetitive sequence and show the unique reads on either side of it. The assembler successfully assembles 11 contigs, with a total length of 3.12 Mbp. The biggest single piece is 2.76 Mbp, which is almost as large as the chromosome. The other ten fragments are much smaller and plasmids.

The intermediate steps involve:
1. Correction
<img width="823" height="602" alt="image" src="https://github.com/user-attachments/assets/b9fa9eb1-3b04-453c-8955-ccb7d6eeffe4" />
The assembler lines up the overlaps and corrects the sequencing errors. The output is the histogram of read lengths and k-mers in raw and corrected reads and the summary of the corrected data, overlaps, and contig lengths.
2. Trimming:
The low-quality and short reads and chimeric regions were removed. In our case, 89274 reads were removed because they didn't overlap well, and the more confident reads that overlapped were kept.
3. unitigging: the assembler connects the overlapping regions into an assembly graph. The overlap analysis showed that most of the reads were classified as unique. The report also described the repeat structures, overlap confidence, coverage variation, and singleton reads.
4. consensus: the assembler adjusts and proofreads the aligned reads to ensure the bases in the final assembled sequence are accurate. 
The E.faecium bacteria have one circular chromosome and ten smaller plasmids, which aligns well with what we expected and found: 11 contigs were found. Since the largest contig is 2.76 Mbp and it is almost the same size as the chromosome, the assembly is successful. 
???48 small unassembled sequences???



