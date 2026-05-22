# Questions for grade 4
## Reads quality control 
### How is the quality of your data?
The data is of high quality since it passed all the tests. There are no adapters, overrepresented sequences, not much duplication sequences (82.79% of the reads remain if deduplicated), uniform read lengths, no undetermined sequence at any base, not contaminated or with non-random sequences such as adapters (GC content is normally distributed and no waring/ fail but since it is a bit skewed there is a systmetoc error which is independent of the base sequence so it is not flagged as error or warning). 

Based on the per-base sequence content graph, there is little to no difference between the bases, so we have a random library since the lines are parallel with each other, except for the first part, which is a little biased sequence composition there (which is usual for most libraries), especially for RNAseq libraries, random hexamers, or fragmented using transposases. This is a technical bias, and it can be corrected by trimming; it usually doesn’t impact downstream analysis much. The Phred score for the Per sequence quality scores is pretty high, so there is a very low probability that the sequence is being misread, and the reads are of high quality. 

### What can generate the “fails” in FastQC that you observe in your data? Can these cause any problems during subsequent analyses?

Per base sequence quality

- The quality decreases over long runs because the sequencing chemistry (the actual chemicals and biological process the machine uses to read DNA) degrades when the length of the read increases/ when the sequence machine keeps reading for a long time. We see an error or error if the quality of the run gets in the red/ poor quality zone. usually, simultaneously, the adapter read0though problem often happens with this issue. 
    - When this issue happens, trimming can be done, which means that the reads are truncated based on their average quality. Because of the adapters, a combined adapter and quality trimming is often done.
- Quality is lost for a short time in the run, but then it is recovered, which results in good quality. If this problem happens, there is a problem with the run, such as bubbles in the floecell. If this problem arises, on the “Per tile sequence quality” graph, we detect this type of error as well. 
    - Trimming should NOT be used since it can remove the good sequences that come later
    - Instead, mask bases during the mapping and assembly steps that you do later
- The library has reads with many different lengths because it shows that there is low coverage.
    - Before taking any action, check how many sequences are responsible for this error by looking at the “Sequence Length Distribution” plot.

Per tile sequence quality (Bioinformatics Babraham, 2021)
- Transient ptobelms such as bubbles in the flowcell or more serious problems such as smudges or droplets in the flowcell. 
- Overload flowcell: too much DNA is loaded or the machine is crowded. The bad tiles would be gathered in one place rather than being scattered
- If bad tiles are seen over many tiles, that is problematic as well. 
- Any tile with a phred score that is at least 2 units for warning or 5 units for error, lower than the average phred score.

Per sequence quality scores (Bioinformatics Babraham, 2023)
- Warning: The most common average score falls below 27.
- Fail: The most common average score falls below 20
- Why does it drop?
    - The chemistry and the machine's lasers can get tired over long runs
    - A specific subset of sequences gets poorly imaged and gets stuck on the edge of the camera's field of view on the flowcell glass
- Solution: 
    - If you see two peaks (second reason), check the Per Tile Quality graph to see if those poor reads are all due to the machine
    - Trimming to remove the low-quality ends or bad reads, the main analysis





