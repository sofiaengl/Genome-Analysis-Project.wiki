## 02_Genomic_Trimmomatic
The aim of this step is to improve the quality of the raw Illumina sequencing reads by removing adapter sequences, low-quality bases and discarding reads that are very short. This step will ensure higher reliability for downstream analyses.

The software used was Trimmomatic/0.39-Java-17, run on UPPMAX (Pelle cluster). 

## Methods
The input data are raw paired-end Illumina reads from *Enterococcus faecium* E745:

Forward Reads (Illumina_1): /proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz <br>
Reverse Reads (Illumina_2): /proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz <br>

**Command used: <br>**
trimmomatic PE -threads 2 -phred33 \
$Illumina_1 $Illumina_2 \
$output/E745-1.output_forward_paired.fastq.gz \
$output/E745-1.output_forward_unpaired.fastq.gz \
$output/E745-1.output_reverse_paired.fastq.gz \
$output/E745-1.output_reverse_unpaired.fastq.gz \
ILLUMINACLIP:/sw/bioinfo/trimmomatic/0.39/snowy/adapters/TruSeq3-PE.fa:2:30:7 \
LEADING:3 \
TRAILING:3 \
SLIDINGWINDOW:4:15 \
MINLEN:36 > $output/trimmomatic.log 2>&1

- ILLUMINACLIP:2:30:7 -> Removes Illumina adapter sequences (2 = seed mismatches allowed, 30 = palindrome clip threshold, 7 = simple clip threshold) <br>
- LEADING:3 -> Removes bases from the start of a read if quality is below 3
- TRAILING:3 -> Removes bases from the end of a read if quality is below 3
- SLIDINGWINDOW:4:15 -> Cuts the read when the average quality within a 4-base window drops below 15
- MINLEN:36 -> Discards reads shorter than 36 bp after trimming

**Output files: <br>**
E745-1.output_forward_paired.fastq.gz <br>
E745-1.output_reverse_paired.fastq.gz <br>
E745-1.output_forward_unpaired.fastq.gz <br>
E745-1.output_reverse_unpaired.fastq.gz <br>
trimmomatic.log <br>

## Results
Input Read Pairs: 1666667 <br>
Both Surviving: 1666347 (99.98%) <br>
Forward Only Surviving: 320 (0.02%) <br>
Reverse Only Surviving: 0 (0.00%) <br>
Dropped: 0 (0.00%)

The majority of reads were retained after trimming, indicating that the raw sequencing data already had high overall quality.

## Discussion
Plus answers to Q3 - Q6 for Grade 4. <br>
Trimming improves the reliability of downstream analyses by removing low-quality bases which can introduce errors in assembly, removing adapters which can create errors in alignment and removing very short reads which are often non informative. Most paired reads were retained thus making the data suitable for downstream genome assembly. No reads were discarded after trimming as the data was preprocessed from before. Dropped: 0 (0.00%). After trimming the quality was minimally to not improved at all. This aligns with the fact that we started with already trimmed and preprocessed data. Reads were probably removed during the first trimming, prior to this project, those reads were then removed because of their qualit not reaching the threshold, removing them lead to a better assembly with less errors. Although if too many reads are removed we will be left with lower coverage. We might also miss genes that have low expression and we might lower or change the statistical significance in the results produced using the data in a way that it will not reflect real life.

Since the data we were provided with already was trimmed and preproccesed I wanted to make minimal changes to avoid overprocessing, leading and trailing were therefore set to 3. Slidingwindow was set to 4:15 as a shorter window of 4 bp could help the 3´ ends of the data as that is where the quality was the worst. A shorter window would be more sensitive and not be fooled by the better scores from earlier in the read. 20 is considered the threshold for a good score but in this case as we already have a sensitive, short sliding window I lowered that to 15 to avoid removing to much of an already good dataset.

Quality control of raw and trimmed reads was evaluated using FastQC before and after trimming (see 01_Genomics_FastQC and 03_Genomics_FastQC_Trimmed on wiki). The input data had been trimmed prior to this, making this step redundant but I chose to do it for learning purposes.