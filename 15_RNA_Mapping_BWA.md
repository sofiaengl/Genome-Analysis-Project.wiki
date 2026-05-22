## 15_RNA_Mapping_BWA
The aim of this step is to map the RNA data using BWA and to process the BAM files using SAMtools.

The software used was BWA/0.7.19-GCCcore-13.3.0 and SAMtools/1.3.1-GCC-13.3.0 run on UPPMAX (Pelle cluster). 

## Methods
The input data is the assembly file "efaecium_PacBio_Assembly.contigs.fasta" from the Canu assembly (see step 05_Canu_Assembly in wiki) as a reference file. The BH and Serum input file is the output from trimmomatic (see step 13_Trimmomatic_Transcriptomic in wiki).

**Command used: <br>**
bwa index $reference

for file in ERR1797972 ERR1797973 ERR1797974
do

bwa mem -t 1 $reference $BH/${file}_forward_paired.fastq.gz $BH/${file}_reverse_paired.fastq.gz \
| samtools sort -@ 1 -o $output_BH/${file}_sorted.bam

samtools index $output_BH/${file}_sorted.bam

done

for file in ERR1797969 ERR1797970 ERR1797971
do

bwa mem -t 1 $reference $Serum/${file}_forward_paired.fastq.gz $Serum/${file}_reverse_paired.fastq.gz \
| samtools sort -@ 1 -o $output_Serum/${file}_sorted.bam

samtools index $output_Serum/${file}_sorted.bam

done

**Command explanations: <br>**
- bwa index -> create index files for the reference genome
- bwa mem -> aligns the paired-end RNA sequencing reads to the reference genome assembly
- -t 1 -> number of threads
- samtools sort -> convert the alignment output into a sorted BAM file ordered by genomic position
- -@ 1 -> number of threads
- -o -> specifies the output location
- samtools index -> creates an index file (.bai) for the soreted BAM file

**Output files: <br>**
Serum: <br>
ERR1797969_sorted.bam <br>
ERR1797969_sorted.bam.bai <br>
ERR1797970_sorted.bam <br>
ERR1797970_sorted.bam.bai <br>
ERR1797971_sorted.bam <br>
ERR1797971_sorted.bam.bai <br>

BH: <br>
ERR1797972_sorted.bam <br>
ERR1797972_sorted.bam.bai <br>
ERR1797973_sorted.bam <br>
ERR1797973_sorted.bam.bai <br>
ERR1797974_sorted.bam <br>
ERR1797974_sorted.bam.bai <br>

## Reults 
### For BH: <br>
**Flagstat ERR1797972_sorted.bam: <br>**
QC-passed reads: 27818156 <br>
Supplementary: 24776 <br>
Mapped: 27428028 (98.60% : N/A) <br>
Paired in sequenceing: 27793380 <br>
Read1: 13896690 <br>
Read2: 13896690 <br>
Properly paired: 26889344 (96.75% : N/A) <br>
With itself and mate mapped: 27401028 <br>
Singletons: 2224 (0.01% : N/A) <br>
With mate mapped to a different chr: 2430 <br>
With mate mapped to a different chr (mapQ>=5): 1343 <br>

Coverage depth across genome: 574.298 <br>

**Flagstat ERR1797973_sorted.bam: <br>**
QC-passed reads: 27686994 <br>
Supplementary: 23494  <br>
Mapped: 27317878 (98.67% : N/A) <br>
Paired in sequenceing: 27663500 <br>
Read1: 13831750 <br>
Read2: 13831750 <br>
Properly paired: 26786022 (96.83% : N/A) <br>
With itself and mate mapped: 27292106 <br>
Singletons: 2278 (0.01% : N/A) <br>
With mate mapped to a different chr: 2628 <br>
With mate mapped to a different chr (mapQ>=5): 1453 <br>

Coverage depth across genome: 571.78 <br>

**Flagstat ERR1797974_sorted.bam: <br>**
QC-passed reads: 25110136 <br>
Supplementary: 21882 <br>
Mapped: 24771254 (98.65% : N/A) <br>
Paired in sequenceing: 25088254 <br>
Read1: 12544127 <br>
Read2: 12544127 <br>
Properly paired: 24291686 (96.82% : N/A) <br>
With itself and mate mapped: 24747364 <br>
Singletons: 2008 (0.01% : N/A) <br>
With mate mapped to a different chr: 2162 <br>
With mate mapped to a different chr (mapQ>=5): 1177 <br>

Coverage depth across genome: 532.514 <br>

### For Serum: <br>
**Flagstat ERR1797969_sorted.bam: <br>**
QC-passed reads: 26443574 <br>
Supplementary: 31368 <br>
Mapped: 25985815 (98.27% : N/A) <br>
Paired in sequenceing: 26412206 <br>
Read1: 13206103 <br>
Read2: 13206103 <br>
Properly paired: 25372786 (96.06% : N/A) <br>
With itself and mate mapped: 25951324 <br>
Singletons: 3123 (0.01% : N/A) <br>
With mate mapped to a different chr: 5636 <br>
With mate mapped to a different chr (mapQ>=5): 2500 <br>

Coverage depth across genome: 487.965 <br>

**Flagstat ERR1797970_sorted.bam: <br>**
QC-passed reads: 29724971 <br>
Supplementary: 37743 <br>
Mapped: 29242106 (98.38% : N/A) <br>
Paired in sequenceing: 29687228 <br>
Read1: 14843614 <br>
Read2: 14843614 <br>
Properly paired: 28569176 (96.23% : N/A) <br>
With itself and mate mapped: 29200686 <br>
Singletons: 3677 (0.01% : N/A) <br>
With mate mapped to a different chr: 7280 <br>
With mate mapped to a different chr (mapQ>=5): 3637 <br>

Coverage depth across genome: 547.127 <br>

**Flagstat ERR1797971_sorted.bam: <br>**
QC-passed reads: 28407577 <br>
Supplementary: 34901 <br>
Mapped: 27926232 (98.31% : N/A) <br>
Paired in sequenceing: 28372676 <br>
Read1: 14186338 <br>
Read2: 14186338 <br>
Properly paired: 27349010 (96.39% : N/A) <br>
With itself and mate mapped: 27888010 <br>
Singletons: 3321 (0.01% : N/A) <br>
With mate mapped to a different chr: 6166 <br>
With mate mapped to a different chr (mapQ>=5): 3212 <br>

Coverage depth across genome: 513.072 <br>

## Discussion
Plus answers to Q19 - Q21 for Grade 4. <br>
RNA mapping is neccessary for later analyses as the reads needs to be assigned to genomic regions for the next steps (see 16_Read_Counting_HTSeq).

The percentage of reads that map back to the contigs are, for BH: 98.60%, 98.67%, 98.65% and for Serum: 98.27%, 98.38%, 98.31%. Approximatelu 98% of the reads mapped back to the contigs. These high mapping percentages indicating that the assembly and annotation represents the sequences organism as well as having a good quality assembly / genome. Properly paired reads were also high in all samples of about 96% which also supports a good assembly structure and quality. The portion of unmapped reads may come from sequencing errors, repetitive regions or genomic regions that were not fully captured during the assembly. The read coverage across the genome was generally high and relatively consistent between the samples, ranging from 488 to 574. The BH samples had a slightly higher coverage than the Serum samples. Regions with higher coverage may represent repetitive sequences or abundant regions while regions with lower coverage may represent eg. assembly gaps. No major diffrences were oberserved betrween the replicates within the same conditions. This consistenty suggests a good reliability of the genome for downstream analyses.