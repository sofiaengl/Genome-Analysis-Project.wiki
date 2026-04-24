## 05_Canu_Assembly
The aim of this step is to assemble the *Enterococcus faecium* genome using long-read sequencing data. Long reads can span over repetitive regions and therefore generate a more constinous assembly compared to short-reads.

The software used was canu/2.3-GCCcore-13.3.0-Java-17 and SAMtools/1.22.1-GCC-13.3.0 run on UPPMAX (Pelle cluster).

## Methods
The input data is PacBio reads from *Enterococcus faecium* E745: <br>
Rawdata=/proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/genomics_data/PacBio/*

Command used:
canu -p efaecium_PacBio_Assembly -d $Output genomeSize=3m -nanopore $Rawdata useGrid=false maxThreads=4
- -p -> prefix for output files
- -d -> output directory
- genomeSize=3 -> expected genome size of approximately 3 Mb
- useGrid=false -> run locally
- maxThreads=4 -> maximum number of CPU threads used

Output files: <br>
efaecium_PacBio_Assembly.contigs.bam <br>
efaecium_PacBio_Assembly.contigs.bam.csi <br>
efaecium_PacBio_Assembly.contigs.fasta <br>
efaecium_PacBio_Assembly.contigs.layout.readToTig <br>
efaecium_PacBio_Assembly.contigs.layout.tigInfo <br>
efaecium_PacBio_Assembly.correctedReads.fasta.gz <br>
efaecium_PacBio_Assembly.report <br>
efaecium_PacBio_Assembly.seqStore.err <br>
efaecium_PacBio_Assembly.seqStore.sh <br>
efaecium_PacBio_Assembly.trimmedReads.fasta.gz <br>
efaecium_PacBio_Assembly.unassembled.fasta <br>

Additional output directories: <br>
canu-logs (directory) <br>
canu-scripts (directory) <br>
correction (directory) <br>
efaecium_PacBio_Assembly.seqStore (directory) <br>
trimming (directory) <br>
unitigging (directory) <br>

## Results
Canu assembler ran successfully and produced a long-read genome assembly.
The main final output is the efaecium_PacBio_Assembly.contigs.fasta file which showed that 8 contigs were created during the assembly.

The efaecium_PacBio_Assembly.correctedReads.fasta.gz and efaecium_PacBio_Assembly.trimmedReads.fasta.gz files shows that Canu completed its own internal preprocessing pipeline before the assembly.
Overall the assembler completed all expected Canu stages.

## Discussion
Canu successfully assembled the long-read data into contigs. Long-read assembly is valuable as it can span over repetitive regions and structural coplexitues that are difficult to resolve using only shoert-reads. Compared to assembly using short reads (see 04_SPAdes_Assembly in wiki) this long-reads assembly produced less contigs that are longer which results in a more continous genome reconstruction. 

The precence of the efaecium_PacBio_Assembly.unassembled.fasta file shows that Canu did not incorporate some reads into the final contigs, in this files there are 38 contigs. This could be repetitive sequences.

Overall, the generated assembled genome is a strong basis for downstream analyses and will further be evaluated using QUAST for assembly quality assesment and BUSCO for completeness estimation (see 06_QUAST and 07_BUSCO in wiki)