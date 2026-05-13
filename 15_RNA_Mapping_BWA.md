## 15_RNA_Mapping_BWA
The aim of this step is to map RNA using BWA and to process the BAM files using SAMtools...

The software used was BWA/0.7.19-GCCcore-13.3.0 and SAMtools/1.3.1-GCC-13.3.0 run on UPPMAX (Pelle cluster). 

## Methods
The input data is the assembly file "efaecium_PacBio_Assembly.contigs.fasta" from the canu assembly (see step 05_Genome_Assembly_Canu in wiki) as a reference file. The BH and Serum input file is the output from trimmomatic (see step 13_Trimmomatic_Transcriptomic in wiki).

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
...

## Discussion
...