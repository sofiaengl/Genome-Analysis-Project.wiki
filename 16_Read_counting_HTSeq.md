## 16_Read_counting_HTSeq
The aim of this step is to cound reads...

The software used was HTSeq/2.1.2-gfbf-2024a run on UPPMAX (Pelle cluster).

## Methods
The input files are the sorted_bam files for BH and Serum from step 15_RNA_Mapping_BWA (see 15_RNA_Mapping_BWA in wiki). The annotation file is the Prokka_Canu fasta.gff file from step 10_Genome_Annotation_Prokka (see 10_Genome_Annotation_Prokka in wiki). The annotation file was processed to remove the DNA-sequence from the bottom of Prokka_Canu.gff.

**Commands: <br>**
htseq-count -f bam -s no -r pos -t CDS -i ID $input_Serum $annotation > $output_Serum/_counts.txt

htseq-count -f bam -s no -r pos -t CDS -i ID $input_BH $annotation > $output_BH/_counts.txt

- htseq-count ->
- -f bam ->
- -s no ->
- -r pos ->
- -t CDS ->
- -i ID ->

**Output files: <br>**
Serum: <br>
_counts.txt <br>
ERR1797969_counts.txt <br>
ERR1797970_counts.txt <br>
ERR1797971_counts.txt <br>

BH: <br>
_counts.txt <br>
ERR1797972_counts.txt <br>
ERR1797973_counts.txt <br>
ERR1797974_counts.txt <br>

## Results
...

## Discussion
...