## 01_Genomics_FastQC
The aim of this step is to evaluate the quality of the raw genomic sequencing reads before further preprocessing and analyses. The software used in this step is FastQC/0.12.1-Java-17 run on UPPMAX. 

## Methods
The input data is raw paired-end Illumina sequencing reads from *Enterococcus faecium*: <br>

Illumina_1=/proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz <br>
Illumina_2=/proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz <br>

Illumina_1 = Forward Reads <br>
Illumina_2 = Reverse Reads

Command used: <br>
fastqc $Illumina_1 $Illumina_2 -o $output <br>
- -o: save the output files in my output directory

Output files: <br>
E745-1.L500_SZAXPI015146-56_1_clean_fastqc.html <br>
E745-1.L500_SZAXPI015146-56_2_clean_fastqc.html <br>
E745-1.L500_SZAXPI015146-56_1_clean_fastqc.zip <br>
E745-1.L500_SZAXPI015146-56_2_clean_fastqc.zip <br>

## Results
#### Results Forward Reads (Illumina_1)
Per base sequence quality: <br>
Overall read quality is very high across the read. Phred scores above Q32 for all positions with many of them higher, around Q38-Q40. The final 3´ end bases remain above Q32 which is considered high quality. No severe quality drop at the read end.

Per sequence quality score: <br>
...

Per base GC content: <br>
...

Sequence duplication levels: <br>
...

Overrepresented sequences: <br>
- No overrepresented sequences

Adapter content: <br>
...

#### Results Reverse Reads (Illumina_2)
Per base sequence quality: <br>
Quality is very high in the first ~60 bp with a gradual quality decrease following. The 3´ end still has acceptable quality but with the Phred score dropping to the twenties.

Per sequence quality score: <br>
...

Per base GC content: <br>
...

Sequence duplication levels: <br>
...

Overrepresented sequences: <br>
- No overrepresented sequences

Adapter content: <br>
...

## Discussion
The raw Illumina reads were generally of high quality with a slightly larger quality decrease towards the 3´ end of the reverse reads compared to those of the forward read. In conclusion the raw reads were of sufficient quality for further downstream analysis. The data was already trimmed before given to us for this project but I decided to continue by trimming this data for learning purposes. 