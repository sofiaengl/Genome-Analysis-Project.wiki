## 04_SPAdes_Assembly
The aim of this step is to assemble the *Enterococcus faecium* genome using short-reads Illumina sequencing data as well as long-reads Nanopore sequencing data. 

The software used was SPAdes/4.2.0-GCC-13.3.0 run on UPPMAX (Pelle cluster).

## Methods
The input data was trimmed Illumina sequencing reads (from 02_Genomic_Trimmomatic in wiki) as well as Nanopore sequencing reads from *Enterococcus faecium* E745:

Illumina paired reads (trimmed): <br>
Forward Reads (Illumina_1): E745-1.output_forward_paired.fastq.gz <br>
Reverse Reads (Illumina_2): E745-1.output_reverse_paired.fastq.gz

Nanopore long reads: <br>
Nanopore=/proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/genomics_data/Nanopore/E745_all.fasta.gz

**Command used: <br>**
spades.py -1 $Illumina_1 -2 $Illumina_2 --nanopore $Nanopore -o $Output

- -o -> specifies output directory

**Output files: <br>**
assembly_graph_after_simplification.gfa <br>
assembly_graph.fastg <br>
assembly_graph_with_scaffolds.gfa <br>
before_rr.fasta <br>
contigs.fasta <br>
contigs.paths <br>
dataset.info <br>
misc <br>
params.txt <br>
run_spades.sh <br>
run_spades.yaml <br>
scaffolds.fasta <br>
scaffolds.paths <br>
spades.log <br>

**Additional output direcotries: <br>**
corrected (directory) <br>
K21 (directory) <br>
K33 (directory) <br>
K55 (directory) <br>
pipeline_state (directory) <br>
tmp (directory) <br>

## Results
The assembler ran succesfully and produced 45 contigs representing the draft genome sequence, indicating successful reconstruction of genomic regions.

## Discussion
SPAdes successfully assembled the trimmed Illumina- and Nanopore reads into a draft genome. Since short read data were used it was expected that the assembly contained mulitple contigs instead of a full genome. Short reads often have issues resolving repetitive genomic regions, insertions, rRNA operons and plasmids which can all lead to a fragmented assembly. 

The assembled genome will be further evaluated using QUAST for assembly quality assesment (see 06_QUAST in wiki).

**Sources: <br>**
Prjibelski, A., Antipov, D., Meleshko, D., Lapidus, A. and Korobeynikov, A., 2020. Using SPAdes de novo assembler. Current protocols in bioinformatics, 70(1), p.e102. doi.org/10.1002/cpbi.102