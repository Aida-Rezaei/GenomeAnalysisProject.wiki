
<img width="881" height="724" alt="image" src="https://github.com/user-attachments/assets/1c0c4f96-b553-4158-aa60-781659d4c6a4" />

**Fig.33** Assembly Evaluation QUAST Results

Our assembly is an almost-complete genome reconstruction with high continuity, but it is more fragmented than the reference assembly. Our assembly has 11 contigs (>= 500 bp) with a total length of 3119082 bp. The largest contig has a length of 2762476 bp, which is close to the size of the chromosome of the bacteria. This indicates that the main chromosome was successfully assembled into a single scaffold, while the other six out of ten shorter contigs are much smaller and are the plasmids (based on the paper).
The differences could have been caused by:
1. Repetitive or highly identical regions (such as rRNA, operons, or transposons) that can increase the read length beyond what the machine sets as the threshold.
2. Sequencing errors that remain even after trimming can still affect the overlap accuracy
3. The plasmids have different copy numbers and high variations, which lead to uneven coverage that can make the assembly inconsistent.
The assembly is a good assembly, but not as good as a reference one since it is more fragmented. 
This assembly has 
1. High continuity: N50 of 2762476
2. L50 is 1, meaning that one contig covers at least half of the genome
3. There are no N bases (based on the FastQC reports), so there are no ambiguities in the assembly
4. The genome size is close to what the paper suggested.
However, our assembly is more fragmented since it has 11 contigs and 48 unassembled sequences, so many of the fragments are not assembled, so ours has a lower quality than the reference assembly.
Moreover, the GC content is 37.79% which is unbiase and consistant throughout the assembly