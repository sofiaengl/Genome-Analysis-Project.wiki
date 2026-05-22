## 05_Canu_Assembly
The aim of this step is to assemble the *Enterococcus faecium* genome using long-read sequencing data. Long reads can span over repetitive regions and therefore generate a more constinous assembly compared to short-reads.

The software used was canu/2.3-GCCcore-13.3.0-Java-17 and SAMtools/1.22.1-GCC-13.3.0 run on UPPMAX (Pelle cluster).

## Methods
The input data is PacBio reads from *Enterococcus faecium* E745: <br>
Rawdata=/proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/genomics_data/PacBio/*

**Command used:**
canu -p efaecium_PacBio_Assembly -d $Output genomeSize=3m -nanopore $Rawdata useGrid=false maxThreads=4

- -p -> prefix for output files
- -d -> output directory
- genomeSize=3 -> expected genome size of approximately 3 Mb
- useGrid=false -> run locally
- maxThreads=4 -> maximum number of CPU threads used

**Output files: <br>**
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

**Additional output directories: <br>**
canu-logs (directory) <br>
canu-scripts (directory) <br>
correction (directory) <br>
efaecium_PacBio_Assembly.seqStore (directory) <br>
trimming (directory) <br>
unitigging (directory) <br>

## Results
Canu assembler ran successfully and produced a long-read genome assembly. The main final output is the efaecium_PacBio_Assembly.contigs.fasta file which showed that 8 contigs were created during the assembly.

## Discussion
Plus answers to Q7 and Q12 for Grade 4. <br>
Canu successfully assembled the long-read data into contigs. Long-read assembly is usable as it can span over repetitive regions and structural coplexities that are difficult to resolve using only shoert-reads. Compared to assembly using short- and long-reads (see 04_SPAdes_Assembly in wiki) this long-reads assembly produced less contigs that are longer which results in a more continous genome reconstruction. 

The efaecium_PacBio_Assembly.correctedReads.fasta.gz and efaecium_PacBio_Assembly.trimmedReads.fasta.gz files shows that Canu completed its own internal preprocessing pipeline before the assembly. The precence of the efaecium_PacBio_Assembly.unassembled.fasta file shows that Canu did not incorporate some reads into the final contigs, in this files there are 38 contigs. This could for example be repetitive sequences.

I used both SPAdes and Canu as assemblers for the input data we were provided. Canu created the best assembly for me (see 06_QUAST in wiki for more information about that) which is why I will focus only on Canu. Canu produces a file with tables and histograms as an output from the assembly. From those tables and graphs we can get information about the assembly process, intermediates about N50, contig length distribution, GC content and missasemblies ans to evaluate the assembly quality and to be able to identify problems in the sequencing process if they occur. The intermediate steps that produce informative outputs with the Canu assembly are eg. the read correction step, the trimming step and the untigging step (as seen in output directories). These outputs will provide information about the sequencing quality, read coverage and error rates to help identify possible assembly problems. I did not add "saveIntermediates" to my code before running so all temporary intermediate files were not saved as outputs.

The paper this project is based on reported 15 contigs so I expected to get something simmilar. I obtained 8 contigs from the Canu assembly (16 from SPAdes). I did not expect the same results from diffrent assemblers as they work in different ways with different algorithms. In the SPAdes assembly I used Nanopore long-reads which will give a good overview as well as Illumina short-reads data while for Canu I used PacBio data. Long reads can span over complex regions and resolve structural rearrangements while short reads will be more accurate but over shorter spans. I believed that the SPAdes assembly would produce the better results as it is a hybrid method of both short and long reads but Canu was the best assembler. The results could be because of the diffrent error rates when sequencing using Nanopore and Illumina compared to PacBio. This read-correction step will detect sequencing errors and will use the read overlap information to replace incorrect bases in the assembly. The generated assembled genome will be further evaluated using QUAST for assembly quality assesment and BUSCO for completeness estimation (see 06_QUAST and 07_BUSCO in wiki).

K-mers are short DNA sequences of the length k. A small k will give better detection for overlaps but is also more uncertain in repetitive regions as it can not span over a larger region and detect those areas. A larger k will be better at resolving repeat regions but requires higher coverage and will be more sensitive to sequencing errors. 

Sources: https://canu.readthedocs.io/en/latest/parameter-reference.html 