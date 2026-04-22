## 06_QUAST
The aim of this step is to evaluate the quality of the genome assemblies (see 04_ and 05_ in wiki). The software used in this step is QUAST/5.3.0-gfbf-2024a run on UPPMAX (Pelle).

### Methods
The input data is the contigs.fasta output files from the SPAdes and Canu genome assembly. That data is compared to a reference genome (NCBI RefSeq assembly GCF_009734005.1).

Command used:
quast.py $SPAdes -r $Reference -o $Output/SPAdes --gene-finding
quast.py $canu -r $Reference -o $Output/canu --gene-finding

- --gene-finding -> ...
- -r -> ...

Output files: <br>
#### Canu 
aligned_stats (directory) <br>
basic_stats (directory) <br>
contigs_reports (directory) <br>
genome_stats (directory) <br>
icarus.html <br>
icarus_viewers (directory) <br>
no_ref (directory) <br>
predicted_genes (directory) <br>
quast.log <br>
report.html <br>
report.pdf <br>
report.tex <br>
report.tsv <br>
report.txt <br>
transposed_report.tex <br>
transposed_report.tsv <br>
transposed_report.txt <br>

#### SPAdes
aligned_stats (directory) <br>
basic_stats (directory) <br>
contigs_reports (directory) <br>
genome_stats (directory) <br>
icarus.html <br>
icarus_viewers (directory) <br>
no_ref (directory) <br>
predicted_genes (directory) <br>
quast.log <br>
report.html <br>
report.pdf <br>
report.tex <br>
report.tsv <br>
report.txt <br>
transposed_report.tex <br>
transposed_report.tsv <br>
transposed_report.txt <br>

### Results
...

### Discussion
...