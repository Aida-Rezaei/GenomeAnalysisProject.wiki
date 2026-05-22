# File 1: E745-1.L500_SZAXPI015146-56_1_clean.fq.gz
## Per base sequence quality (Bioinformatics Babraham, 2021e)

The reads are high quality because they fall within the green region, even though the quality of the calls decreases gradually. According to the graph, FastQC detects the reads to be Illumina.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/6cbc3ee7-3020-413e-832c-bcbdc0c52e30" />

**Fig 1.** Per base sequence quality

## Per tile sequence quality (Bioinformatics Babraham, 2021g)

The quality of the tiles is above average. The quality of the reads was not affected by a problem with the glass slides. The graph is completely blue throughout.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/9ea1bf15-bca9-413d-a415-ecc891a672de" />

**Fig 2.** Per tile sequence quality
## Per sequence quality scores (Bioinformatics Babraham, 2023)

This graph shows the average quality score for every read, considering the entire sequence. It shows the number of reads (y-axis) having a certain quality score out of 40 (x-axis). There is a single peak of the graph, and it is at 38 (out of 40, so above 30), so most of the reads have high quality.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/ccf5ffdb-f340-4fce-8f89-9f915af92c51" />

**Fig 3.** Per sequence quality scores

## Per base sequence content (Bioinformatics Babraham, 2021d)

The graph shows the percentages of each base at each specific position across all reads. Ideally, the lines for each base should be straight and parallel to one another. The x-axis shows the position at the read and the y-axis shows the percentages of each base. There are four different colors representing each base: red for T, green for A, blue for C, and orange for G. The plots fluctuate for the first 10 bases, but the lines remain flat for the rest of the positions. This is usual since the machine uses random hexamers to begin reading. However, they are not perfectly random because certain sequences are preferred more at certain positions. This is a technical issue that happens for the first 9-12 bases, so trimming is not needed or effective, and the data quality is not impacted.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/265d5243-588b-4d0a-8fb4-627e24081afa" />

**Fig 4.** Per base sequence content

## Per sequence GC content (Bioinformatics Babraham, 2021f)

The graph calculates the overall percentage of G and C bases in every individual read. Then it counts how many reads have a specific GC%. The x-axis shows the GC%, and the y-axis shows the number of reads. The blue graph is the theoretical distribution (which follows a normal distribution), and the red graph is the distribution based on our data. Since the red graph matches the blue graph well, it has a single, smooth, symmetric bell curve. Therefore, our reads are clean and represent the sequences from one organism only.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/7c4821aa-5e56-4052-9698-06e08383f773" />

**Fig 5.** Per sequence GC content

## Per base N content (Bioinformatics Babraham, 2021c)

The percentage of ambiguous/ hard-to-detect (N bases) at each specific position, where the x-axis is the read positions and the y-axis is the %N found at that position. This graph is completely straight at 0% for all positions, meaning that the machine confidently identifies every single base.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/32dc472a-8419-454f-b94f-9ae82fa4c268" />

**Fig 6.** Per base N content

## Sequence Length Distribution (Bioinformatics Babraham, 2020b)

It helps to see if the reads are uniform or vary in size. The x-axis shows the length of the sequences, and the y-axis shows the number of reads. There is a single and sharp peak at 90 bp. This means that all of the reads have the same length. 

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/e05ee83d-2259-4a17-88b8-54fb7ff65545" />

**Fig 7.** Sequence Length Distribution

## Sequence Duplication Levels (Bioinformatics Babraham, 2020a)

The graph can be used to determine if the reads are unique or if there are duplicates in them. FastQC looks at the first 100000 reads (to save memory) and checks how many times they were repeated and groups them into bins based on copy numbers. There is a giant peak on the far left (at 1) and decreases exponentially to zero, meaning that most of the reads are unique.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/ca438a4f-aedc-4fec-886a-492693497cd7" />

**Fig 8.** Sequence Duplication Levels

## Overrepresented sequences (Bioinformatics Babraham, 2021b)
None was found.

## Adapter Content (Bioinformatics Babraham, 2021a)

This graph shows the read positions (x-axis) against the percentage of the reads with adapters (y-axis). The plot is a straight line at 0% for all positions, so that means there are no adapters, the sequences have biological meanings, and the reads were long enough.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/9addc15e-7d03-4307-a67f-da99b0356d23" />

**Fig 9.** Adapter Content

***

# File 2: E745-1.L500_SZAXPI015146-56_2_clean.fq.gz
## Per base sequence quality

The reads are high quality because they fall within the green region, even though the quality of the calls decreases gradually. According to the graph, FastQC detects the reads to be Illumina.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/c3c5a76a-80ca-4a3c-8bbb-a54997073360" />

**Fig 10.** Per base sequence quality

## Per tile sequence quality

The quality of the tiles is above average. The quality of the reads was not affected by a problem with the glass slides. The graph is completely blue throughout. Some regions are lighter than others, indicating those tiles didn't read the bases consistently, but since the quality is still high, this doesn't impact the next steps.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/c05d58c4-6d7f-4781-b02b-1815a29df151" />

**Fig 11.** Per tile sequence quality

## Per sequence quality scores

The reads have high quality since there is a single peak for the graph and it is at 38 (out of 40 so above 30).

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/1c8d57f7-8425-4a32-a33e-f7a4ebed2963" />

**Fig 12.** Per sequence quality scores

## Per base sequence content
The plots fluctuate for the first 10 bases but the lines remain flat for the rest of the positions. This is an issue due to the machine.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/48923c22-35d7-4069-9619-e8a75bcb4afe" />

**Fig 13.** Per base sequence content

## Per sequence GC content
Since the red graph matches the blue graph well, it has a single, smooth, symmetric bell curve. Therefore, our reads are clean and represent the sequences from one organism only. The graph is a bit skewed to the left, but that is because FastQC doesn't know which organism we are working on.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/ba06825d-e8df-4a02-a554-834bd84435dc" />

**Fig 14.** Per sequence GC content

## Per base N content

This graph is completely straight at 0% for all positions, meaning that the machine confidently identifies every single base.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/0e534bdb-5952-4b2e-9140-3baaf155abf2" />

**Fig 15.** Per base N content

## Sequence Length Distribution
There is a single and sharp peak at 90 bp. This means that all of the reads have the same length.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/b1f0f39f-5fa1-42d6-a3a6-8cc9516f626e" />

**Fig 16.** Sequence Length Distribution

## Sequence Duplication Levels
There is a giant peak on the far left (at 1) and decreases exponentially to zero, meaning that most of the reads are unique.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/fe669dec-f855-4112-9c36-7f39e68dbc1b" />

**Fig 17.** Sequence Duplication Levels

## Overrepresented sequences
None was found.

## Adapter Content
The plot is a straight line at 0% for all positions, so that means there are no adapters and the sequences have biological meanings and the reads were long enough.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/6bec64c5-c9d7-4192-88db-437dc142d027" />

**Fig 18.** Adapter Content