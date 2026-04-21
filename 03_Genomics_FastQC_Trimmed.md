## 03_Genomics_FastQC_Trimmed
The aim of this step is to evaluate the quality of the Illumina sequencing reads after trimming. The software used in this step is FastQC/0.12.1-Java-17 run on UPPMAX.

### Methods
The input data is raw paired-end Illumina sequencing reads from *Enterococcus faecium*:

Illumina_1=/home/soen7850/Genome-Analysis-Project/Analyses/01_Preprocessing/02_Trimmoatic_Illumina_output/E745-1.output_forward_paired.fastq.gz
Illumina_2=/home/soen7850/Genome-Analysis-Project/Analyses/01_Preprocessing/02_Trimmoatic_Illumina_output/E745-1.output_reverse_paired.fastq.gz

Command used: <br>
fastqc $Illumina_1 $Illumina_2 -o $output
- -o: specifies the output directory

Output files: <br>
E745-1.output_forward_paired_fastqc.html <br>
E745-1.output_reverse_paired_fastqc.html <br>
E745-1.output_forward_paired_fastqc.zip <br>
E745-1.output_reverse_paired_fastqc.zip <br>

### Results
#### Results Trimmed Forward Reads (Illumina_1) <br>
Per base sequence quality:
...

Per sequence quality score:
...

Per base GC content:
...

Sequence duplication levels:
...

Overrepresented sequences:

No overrepresented sequences
Adapter content:
...

#### Results Trimmed Reverse Reads (Illumina_2) <br>
Per base sequence quality:
...

Per sequence quality score:
...

Per base GC content:
...

Sequence duplication levels:
...

Overrepresented sequences:

No overrepresented sequences
Adapter content:
...

### Discussion
After trimming, the overall read quality improved compared to the raw FastQC results. The "most synliga" improvement is at the 3´ ends, especially in the reverse reads.