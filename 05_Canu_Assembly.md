## 05_Canu_Assembly
The aim of this step is to asseble the genome using long reads. 
Assemble genome using long reads. The software used in this step is canu/2.3-GCCcore-13.3.0-Java-17 and SAMtools/1.22.1-GCC-13.3.0 run on UPPMAX (Pelle).

## Methods
The input data is PacBio reds from *Enterococcus faecium*: <br>
Rawdata=/proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/genomics_data/PacBio/*

Command used:
canu -p efaecium_PacBio_Assembly -d $Output genomeSize=3m -nanopore $Rawdata useGrid=false maxThreads=4
- -p -> ...
- -d -> ...
- genomeSize=3 -> ...
- useGrid=false -> ...
- maxThreads=4 -> ...

Output files: <br>
canu-logs (directory) <br>
canu-scripts (directory) <br>
correction (directory) <br>
efaecium_PacBio_Assembly.contigs.bam <br>
efaecium_PacBio_Assembly.contigs.bam.csi <br>
efaecium_PacBio_Assembly.contigs.fasta <br>
efaecium_PacBio_Assembly.contigs.layout.readToTig <br>
efaecium_PacBio_Assembly.contigs.layout.tigInfo <br>
efaecium_PacBio_Assembly.correctedReads.fasta.gz <br>
efaecium_PacBio_Assembly.report <br>
efaecium_PacBio_Assembly.seqStore (directory) <br>
efaecium_PacBio_Assembly.seqStore.err <br>
efaecium_PacBio_Assembly.seqStore.sh <br>
efaecium_PacBio_Assembly.trimmedReads.fasta.gz <br>
efaecium_PacBio_Assembly.unassembled.fasta <br>
trimming (directory) <br>
unitigging (directory) <br>

## Results
...

## Discussion
...