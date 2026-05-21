## 18_Homology_Search_BLAST

The aim of this step is to compare the Canu assembly (see 05_Canu_Assembly in wiki) against a reference genome (NCBI RefSeq assembly GCF_009734005.1) to validate assembly quality, compare contigs to reference genome, detect missing regions and identify rearangements.

The software used was BLAST+/2.17.0-gompi-2024a run on UPPMAX (Pelle cluster).

## Methods
The input files are the assembled genome from using Canu (see 05_Canu_Assembly in wiki) as well as a reference genome (NCBI RefSeq assembly GCF_009734005.1).

**Commands used: <br>**
makeblastdb -in $canu_assembly -dbtype nucl
makeblastdb -in $reference_genome -dbtype nucl

blastn -outfmt 6 -db $reference_genome -query $canu_assembly -out $output/blast_results.tab

- -in -> specifies the input FASTA file
- -dbtype nucl -> specifies the databse type, nucleotide sequences
- outfmt 6 -> specifies output format, format 6 is tabular BLAST output
- db -> specifies which database to search against
- query -> specifies the sequences we want to search with
- out -> specifies the output filename

**Output files: <br>**
blast_results.tab

## Results and Discussion
The output of BLASTn looked good and was used to visualize the synteny comparison in step 09_ACT on wiki.