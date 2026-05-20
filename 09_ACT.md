## 09_ACT
The aim of this step is visualize synteny through genome comparison. This helps to identfy structural rearangements and conserved regions in our genome of interest through displaying pairwise comparisons between two or more DNA sequences.

The software used in this step is ARTEMIS Comparison Tool ACT run on Solander. 

### Methods
The input data is the Canu assembled genome (see 05_Canu_Assembly in wiki) as "File 1" being compared to a reference genome for *Enterococcus faecium* E745 (NCBI RefSeq assembly GCF_009734005.1) as "File 2". As a comparison file the BLAST output file was used (see 18_Homology_Search_BLAST in wiki).

### Results
<img width="1920" height="980" alt="act" src="https://github.com/user-attachments/assets/fba77b7f-318a-48af-bda0-738ebe0dfb4b" />

- Lines connect the homolgous regions between genomes. Crossed lines indicate rearangements such as inversions or translocations between the genomes.
- Red lines are homologous regions aligned in the same direction. A red block represents regions of synteny, where stretches of sequences are conserved between the genomes.
- Blue lines are homologous regions aligned in opposite directions. A blue block represents regions of synteny, where stretches of sequences are conserved between the genomes but in opposite direction.
- Numbers represent coordinates in the genomes.

### Discussion
From the ACT visualization we can see that some regions of the genomes are conserved. Even if the image is not cleared from cluttered lines it is easy to see that a majority of the genomes consist of larger red or blue blocks, indicating that there are regions of conserved sequences between the genomes. 3 larger red blocks as well as 2 larger blue blocks. As the bacterial genome is circular we do not have the same starting position in both genomes, this could explaine some of the skewed positions visualised in this step.