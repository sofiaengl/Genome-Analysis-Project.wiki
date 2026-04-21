## Table of Contents  
1. [Overview](#Overview)  
1.1 [Aim of project](#Aim-of-project) <br />
1.2 [Explanation of paper](#Explanation-of-paper) <br />
2. [Analysis](#Analysis)  
2.1 [Preprocessing - Quality Control and Trimming](#Preprocessing---Quality-Control-and-Trimming) <br />
2.2 [Genome Assembly and Annotation](#Genome-Assembly-and-Annotation) <br />
2.3 [Measure expression - RNA-SEQ](#Measure-expression---RNA-SEQ) <br />
2.4 [Interpretation and Visualisation](#Interpretation-and-Visualisation) <br />
3. [Timeplan](#Timeplan) <br />
3.1 [Week. 15](#Week.-15) <br />
3.2 [Week. 16](#Week.-16) <br />
3.3 [Week. 17](#Week.-17) <br />
3.4 [Week. 18](#Week.-18) <br />
3.5 [Week. 19](#Week.-19) <br />
3.6 [Week. 20](#Week.-20) <br />
3.7 [Week. 21](#Week.-21) <br />
3.8 [Week. 22](#Week.-22) <br />
4. [Data management](#Data-management) <br />
4.1 [Data Organisation and Storage](#Data-Organisation-and-Storage) <br />
4.2 [Data description](#Data-description) <br />
4.3 [Bottlenecks](#Bottlenecks) <br />
5. [Refrences](#Refrences) <br />
5.1 [Paper 1](#Paper-1) <br />

## Overview 
#### Aim of project
The aim of this project is to reproduce and evaluate the findings of Zhang et al. (2017) by re-analyzing public sequencing data.

#### Explanations of paper
Zhang et al. published a paper in 2017 identifying which genes that allow Enterococcus faecium to grow in human serum...

## Analysis 
#### Preprocessing - Quality Control and Trimming

| Step  | Analysis | Software | Type | Input | Output | Running time | Description |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Reads Quality Control (QC) | FastQC | Genomic Illumina | .fastq.gz | .html | ~ 10 min | Check raw short reads quality |
| 2 | Reads Preprocessing  | Trimmoatic | Genomic Illumina | .fastq.gz | fastq.gz | ~ 50 min | Remove adapters and low quality bases |
| 3 | Reads QC (after trimming) | FastQC | Genomic Illumina | .fastq.gz | .html | ~ 10 min | Verify improvement |

#### Genome Assembly and Annotation
| Step  | Analysis | Software | Type | Input | Output | Running time | Description |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 4 | Genome Assembly (short reads) | SPAdes | Illumina / Nanopore | .fastq.gz | .fasta | ~ 2 h | Assemble genome, short reads |
| 5 | Genome Assembly (long reads) | Canu | PacBio | .fastq.gz | .fasta | ~ 2,5 h | Assemble genome, long reads |
| 6 | Assembly Evaluation | QUAST | FASTA | .fasta | .html | < 15 min | Evaluate contigs and statistics |
| 7 | Assembly Completeness | BUSCO | FASTA | .fasta | .txt | ??? | Check conserved genes |
| 8 | Genome Comparison | MUMmerplot | FASTA | .fasta | .png | < 5 min | Compare to reference genome |
| 9 | Genome Comparison Visualization | ACT | Genomics | BLAST | visual | Variable  | Compare genomes |
| 10 | Genome Annotation (structural and functional) | Prokka | Bacteria | .fasta | .gff | < 5 min | Predict what gene encodes for |
| 11 | Functional Annotation | eggNOGmapper | All | .fasta / .faa | annotations | ~ 13 h | Assign gene functions |

#### Measure expression - RNA-SEQ
| Step  | Analysis | Software | Type | Input | Output | Running time | Description |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 12 | Reads Quality Control (QC) | FastQC | Transcriptomic Illumina | .fastq.gz | .html | ~ 10 min | Check raw short reads quality |
| 13 | Reads Preprocessing  | Trimmoatic | Transcriptomic Illumina | .fastq.gz | fastq.gz | ~ 50 min | Remove adapters and low quality bases |
| 14 | Reads QC (after trimming) | FastQC | Transcriptomic Illumina | .fastq.gz | .html | ~ 10 min | Verify improvement |
| 15 | RNA Mapping | BWA | RNA-seq | .fastq + .fasta | .sam | ~ 30 min | Map RNA reads to genome |
| 16 | BAM processing | SAMtools | RNA-seq | .sam | .bam | ~ 10 min | Sort and index alignments |
| 17 | Read counting | HTSeq | RNA-seq | .bam + .gff | .txt | ~ 2 - 7 h | Cound reads per gene |
| 18 | Differential Expression (DE) | DESeq | RNA-seq | count table | results table | Variable  | Identify DE genes |

#### Interpretation and Visualisation
| Step  | Analysis | Software | Type | Input | Output | Running time | Description |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 19 | Homology search | BLAST | DNA | sequences | alignments | < 1 min  | Compare genes |
| 20 | Visualization | IGV | Genomics | .bam / .gff | visual | Variable  | Inspect mapping and genes |
| 21 | Genome Comparison Visualization | ACT | Genomics | BLAST | visual | Variable  | Compare genomes |

## Timeplan
#### Week. 15
8/4: 
- Set up GitHub
- Make a Project plan

10/4:
- Submit project plan

#### Week. 16
15/4:
- Genome Assembly

16/4:
- Genome Assembly

#### Week. 17
21/4:
- Assembly evaluation

#### Week. 18
28/4:
- Annotation

#### Week. 19
5/5:
- Comparative genomics

8/5:
- RNA trimming

#### Week. 20
11/5:
- RNA mapping

13/5:
- Read counting

#### Week. 21
19/5:
- DE analysis

22/5:
- Wiki

#### Week. 22
26/5:
- Project presentation

## Data management
#### Data Organization and Storage
Data will be stored and organized on my UPPMAX account according to the instructions in the lab manual.

#### Data description
The project uses public data from Zhang et al. (2017).
- Genomic data 
- Transcriptomic data

#### Bottlenecks
- Long runningtimes
- Large file sizes and storage limits 

## References
#### Paper 1:
Zhang X, De Maat V, Prieto AMG, Prajsnar TK, Bayjanov JR, De Been M, Rogers MRC, Bonten MJM, Mesnage S, Willems RJL, Van Schaik W. 2017. RNA-seq and Tn-seq reveal fitness determinants of vancomycin-resistant Enterococcus faecium during growth in human serum. BMC Genomics 18: 893.
