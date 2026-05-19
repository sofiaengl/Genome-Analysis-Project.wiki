## 18_Homology_Search_BLAST

The aim of this step is to ...

The software used was BLAST+/2.17.0-gompi-2024a run on UPPMAX (Pelle cluster).

## Methods
The input files are the assembled genome using canu (see 05_assembly in wiki) as well as a reference genome ...

Commands used: <br>
makeblastdb -in $canu_assembly -dbtype nucl
makeblastdb -in $reference_genome -dbtype nucl

blastn -outfmt 6 -db $reference_genome -query $canu_assembly -out $output/blast_results.tab

- -in ->
- -dbtype nucl ->
- outfmt 6 -> 
- db ->
- query ->
- out ->

Output files: <br>
blast_results.tab

## Results
...

## Discussion
...