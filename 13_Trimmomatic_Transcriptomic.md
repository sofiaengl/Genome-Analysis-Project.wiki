## 13_Trimmomatic_Transcriptomic
The aim of this step is to improve the quality of the RNA-seq data

The software used was Trimmomatic/0.39-Java-17 run on UPPMAX (Pelle cluster).

## Methods
The input data is raw fastqz data from BH and Serum

**Command used - BH** <br>
for file in ERR1797972 ERR1797973 ERR1797974
do

trimmomatic PE -threads 2 -phred33 \
$RNA_BH/${file}_1.fastq.gz $RNA_BH/${file}_2.fastq.gz \
$output_BH/${file}_forward_paired.fastq.gz \
$output_BH/${file}_forward_unpaired.fastq.gz \
$output_BH/${file}_reverse_paired.fastq.gz \
$output_BH/${file}_reverse_unpaired.fastq.gz \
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
$RNA_Serum/${file}_1.fastq.gz $RNA_Serum/${file}_2.fastq.gz \
$output_Serum/${file}_forward_paired.fastq.gz \
$output_Serum/${file}_forward_unpaired.fastq.gz \
$output_Serum/${file}_reverse_paired.fastq.gz \
$output_Serum/${file}_reverse_unpaired.fastq.gz \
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

**Output files:**

## Results
...

## Discussion
...