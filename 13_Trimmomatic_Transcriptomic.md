## 13_Trimmomatic_Transcriptomic
The aim of this step is to improve the quality of the raw RNA-seq data by removing adapter sequences, low-quality bases and discarding reads that are very short. This step will ensure higher reliability for downstream analyses.

The software used was Trimmomatic/0.39-Java-17 run on UPPMAX (Pelle cluster).

## Methods
The input data was the raw fastq.gz transcriptomic files for BH and Serum from *Enterococcus faecium* E745:
RNA_BH=/proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_BH/raw/*fastq.gz <br>
RNA_Serum=/proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/transcriptomics_data/RNA-Seq_Serum/raw/*fastq.gz

**Command used - BH** <br>
for file in ERR1797972 ERR1797973 ERR1797974
do

trimmomatic PE -threads 2 -phred33 \
RNA_BH/${file}_1.fastq.gz $RNA_BH/${file}_2.fastq.gz \
output_BH/${file}_forward_paired.fastq.gz \
output_BH/${file}_forward_unpaired.fastq.gz \
output_BH/${file}_reverse_paired.fastq.gz \
output_BH/${file}_reverse_unpaired.fastq.gz \
ILLUMINACLIP:/sw/bioinfo/trimmomatic/0.39/snowy/adapters/TruSeq3-PE.fa:2:30:7 \
LEADING:3 \
TRAILING:3 \
SLIDINGWINDOW:4:15 \
MINLEN:36 > $output_BH/${file}_trimmomatic.log 2>&1

done

**Command used - Serum:**

for file in ERR1797969 ERR1797970 ERR1797971
do

trimmomatic PE -threads 2 -phred33 \
RNA_Serum/${file}_1.fastq.gz $RNA_Serum/${file}_2.fastq.gz \
output_Serum/${file}_forward_paired.fastq.gz \
output_Serum/${file}_forward_unpaired.fastq.gz \
output_Serum/${file}_reverse_paired.fastq.gz \
output_Serum/${file}_reverse_unpaired.fastq.gz \
ILLUMINACLIP:/sw/bioinfo/trimmomatic/0.39/snowy/adapters/TruSeq3-PE.fa:2:30:7 \
LEADING:3 \
TRAILING:3 \
SLIDINGWINDOW:4:15 \
MINLEN:36 > $output_Serum/${file}_trimmomatic.log 2>&1

done

- ILLUMINACLIP:2:30:7 -> Removes Illumina adapter sequences (2 = seed mismatches allowed, 30 = palindrome clip threshold, 7 = simple clip threshold)
- LEADING:3 -> Removes bases from the start of a read if quality is below 3
- TRAILING:3 -> Removes bases from the end of a read if quality is below 3
- SLIDINGWINDOW:4:15 -> Cuts the read when the average quality within a 4-base window drops below 15
- MINLEN:36 -> Discards reads shorter than 36 bp after trimming

**Output files:** <br>
For BH: <br>
ERR1797972_forward_paired.fastq.gz <br>
ERR1797972_forward_unpaired.fastq.gz <br>
ERR1797972_reverse_paired.fastq.gz <br>
ERR1797972_reverse_unpaired.fastq.gz <br>
ERR1797972_trimmomatic.log <br>

ERR1797973_forward_paired.fastq.gz <br> 
ERR1797973_forward_unpaired.fastq.gz <br>
ERR1797973_reverse_paired.fastq.gz <br>
ERR1797973_reverse_unpaired.fastq.gz <br>
ERR1797973_trimmomatic.log <br>

ERR1797974_forward_paired.fastq.gz <br>
ERR1797974_forward_unpaired.fastq.gz <br>
ERR1797974_reverse_paired.fastq.gz <br>
ERR1797974_reverse_unpaired.fastq.gz <br>
ERR1797974_trimmomatic.log <br>

For Serum: <br>
ERR1797969_forward_paired.fastq.gz <br>
ERR1797969_forward_unpaired.fastq.gz <br>
ERR1797969_reverse_paired.fastq.gz <br>
ERR1797969_reverse_unpaired.fastq.gz <br>
ERR1797969_trimmomatic.log <br>

ERR1797970_forward_paired.fastq.gz <br>
ERR1797970_forward_unpaired.fastq.gz <br>
ERR1797970_reverse_paired.fastq.gz <br>
ERR1797970_reverse_unpaired.fastq.gz <br>
ERR1797970_trimmomatic.log <br>

ERR1797971_forward_paired.fastq.gz <br>
ERR1797971_forward_unpaired.fastq.gz <br>
ERR1797971_reverse_paired.fastq.gz <br>
ERR1797971_reverse_unpaired.fastq.gz <br>
ERR1797971_trimmomatic.log <br>

## Results
**Serum:** <br>
ERR1797969
- Input Read Pairs: 25937368 
- Both Surviving: 13206103 (50.92%) 
- Forward Only Surviving: 11615499 (44.78%) 
- Reverse Only Surviving: 45013 (0.17%) 
- Dropped: 1070753 (4.13%)

ERR1797970
- Input Read Pairs: 26634380 
- Both Surviving: 14843614 (55.73%) 
- Forward Only Surviving: 10530060 (39.54%) 
- Reverse Only Surviving: 49898 (0.19%) 
- Dropped: 1210808 (4.55%)

ERR1797971
- Input Read Pairs: 27609615 
- Both Surviving: 14186338 (51.38%) 
- Forward Only Surviving: 11830281 (42.85%) 
- Reverse Only Surviving: 47162 (0.17%) 
- Dropped: 1545834 (5.60%)

**BH:** <br>
ERR1797972
- Input Read Pairs: 27078884 
- Both Surviving: 13896690 (51.32%) 
- Forward Only Surviving: 11776428 (43.49%) 
- Reverse Only Surviving: 48559 (0.18%) 
- Dropped: 1357207 (5.01%)

ERR1797973
- Input Read Pairs: 23953340 
- Both Surviving: 13831750 (57.74%) 
- Forward Only Surviving: 9150880 (38.20%) 
- Reverse Only Surviving: 47394 (0.20%) 
- Dropped: 923316 (3.85%)

ERR1797974
- Input Read Pairs: 23240177 
- Both Surviving: 12544127 (53.98%) 
- Forward Only Surviving: 9574381 (41.20%) 
- Reverse Only Surviving: 41596 (0.18%) 
- Dropped: 1080073 (4.65%)

## Discussion
Trimming improves the reliability of downstream analyses by removing low-quality bases which can introduce errors in assembly, removing adapters which can create errors in alignment and removing very short reads which are often non informative. Quality control of raw and trimmed reads was evaluated using FastQC before and after trimming (see 12_FastQC_Transcriptomic and 14_FastQC_Transcriptomic_Trimmed in wiki).