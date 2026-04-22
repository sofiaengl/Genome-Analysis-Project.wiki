## 04_SPAdes_Assembly
The aim of this step is to assemble the genome using short reads. The software used in this step is SPAdes/4.2.0-GCC-13.3.0 run on UPPMAX (Pelle).

## Methods
The input data is the trimmed Illumina sequencing reads as well as Nanopore sequencing reads from *Enterococcus faecium*:

Illumina paired reads (trimmed): <br>
Illumina_1=/home/soen7850/Genome-Analysis-Project/Analyses/01_Preprocessing/02_Trimmoatic_Illumina_output/E745-1.output_forward_paired.fastq.gz <br>
Illumina_2=/home/soen7850/Genome-Analysis-Project/Analyses/01_Preprocessing/02_Trimmoatic_Illumina_output/E745-1.output_reverse_paired.fastq.gz

Nanopore long reads: <br>
Nanopore=/proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/genomics_data/Nanopore/E745_all.fasta.gz

Command used: <br>
spades.py -1 $Illumina_1 -2 $Illumina_2 --nanopore $Nanopore -o $Output

Output files: <br>
assembly_graph_after_simplification.gfa <br>
assembly_graph.fastg <br>
assembly_graph_with_scaffolds.gfa <br>
before_rr.fasta <br>
contigs.fasta <br>
contigs.paths <br>
corrected (directory) <br>
dataset.info <br>
K21 (directory) <br>
K33 (directory) <br>
K55 (directory) <br>
misc <br>
params.txt <br>
pipeline_state (directory) <br>
run_spades.sh <br>
run_spades.yaml <br>
scaffolds.fasta <br>
scaffolds.paths <br>
spades.log <br>
tmp (directory) <br>

## Results
...

## Discussion
...

