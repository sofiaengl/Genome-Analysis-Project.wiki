## 06_QUAST
The aim of this step is to evaluate the quality of the genome assemblies (see 04_SPAdes_Assembly and 05_Canu_Assembly in wiki) and compare them against a reference genome.

The software used was QUAST/5.3.0-gfbf-2024a run on UPPMAX (Pelle cluster).

### Methods
The input data is the contigs.fasta output files from the SPAdes and Canu genome assembly (see 04_SPAdes_Assembly and 05_Canu_Assembly in wiki). That data is compared to a reference genome (NCBI RefSeq assembly GCF_009734005.1).

**Command used: <br>**
quast.py $SPAdes -r $Reference -o $Output/SPAdes --gene-finding
quast.py $canu -r $Reference -o $Output/canu --gene-finding

- -r -> reference genome used for comparison
- -o -> specifies output directory
- --gene-finding -> predicts genes in the assembly and estimate gene completeness

**Output files (Canu and SPAdes): <br>**
icarus.html <br>
quast.log <br>
report.html <br>
report.pdf <br>
report.tex <br>
report.tsv <br>
report.txt <br>
transposed_report.tex <br>
transposed_report.tsv <br>
transposed_report.txt <br>

**Additional output directories: <br>**
aligned_stats (directory) <br>
basic_stats (directory) <br>
contigs_reports (directory) <br>
genome_stats (directory) <br>
icarus_viewers (directory) <br>
no_ref (directory) <br>
predicted_genes (directory) <br>

### Results
#### Results SPAdes:
<img width="401" height="442" alt="image" src="https://github.com/user-attachments/assets/d9775cd0-6698-409f-acad-bc2c4bb43868" />

<img width="626" height="396" alt="image" src="https://github.com/user-attachments/assets/323186c5-d510-4a17-8d40-14156d60b80c" />

- The SPAdes assembly contained 16 contigs. The total genome size was close to the expected genome size for the species.

#### Results Canu:
<img width="558" height="442" alt="image" src="https://github.com/user-attachments/assets/a31045b3-48b3-4616-b9d7-e3fb1cec45d6" />

<img width="725" height="397" alt="image" src="https://github.com/user-attachments/assets/cbfd95c6-9a78-4bc5-b914-b34f7d3e22a8" />

- The Canu assembly contained 8 contigs. The total genome size was close to the expected genome size for the species.

### Discussion
Plus answers to Q13 and Q14 for Grade 4. <br>
QUAST showed clear diffrences between the short-read SPAdes assembly and the long-read Canu assembly. 

The SPAdes assembly was more fragmented, having a higher number of contigs, 16 versus 8 for Canu, and smaller contigs sizes but had less missassemblies, 178, compares to Canus 184. Largest contig size for SPAdes is 840 748 bp and 2 763 918 bp for Canu. Illumina short-reads used in the SPAdes assembly often have issues resolving repetitive genomic regions, insertions, rRNA operons and plasmids which can all lead to a fragmented assembly. The Canu assembly was more continous with fewer contigs and larger asseembled sequences. Long reads can span over the repetitve regions and therefore improve genome continuity in a way that short-reads can not. Long-read assemblies improve structure but contain more base level sequencing errors compared to short-read asspemblies. From these results I chose to continue working with the Canu assembled genome for the rest of the downstream analyses.

The SPAdes assembly is clearly worse than the reference genome I used for the comparison. The Canu assembly is quite similar but not the same, this is hard to determine as this assembly, based on the paper used the strain E745 while the reference genome comes from the strain SRR24. That is two different strains of *Enterococcus faecium* and are thereby impossible to compare exactly. I think the Canu assembly produced an assembly around the same range as the reference genome from what I can tell so far based on the parameters and the visualisation in the graphs above.