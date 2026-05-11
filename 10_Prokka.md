## 10_Prokka
The aim of this step is to identify genomic features such as genes, rRNA, tRNA and so on in the assembled Canu genome through structural annotation. 

The software used was prokka/1.14.5-gompi-2024a run on UPPMAX (Pelle cluster).

### Methods
This input data is the efaecium_PacBio_Assembly.contigs.fasta file from the Canu assembly (see 05_Canu_Assembly in wiki).

**Command used:** <br>
prokka --force --outdir $Output --prefix Prokka_Canu --addgenes --genus Enterococcus --species faecium --strain E745 $Canu
- --force -> overwrites the output directory if it already exists
- --outdir -> specifies the output directory
- --prefix -> sets the prefix for all output files
- --addgenes -> adds gene features in the annotation
- --genus -> specidies the genus
- --species -> specifies the species
- --strain -> specifies the strain name

**Output files: <br>**
Prokka_Canu.err <br>
Prokka_Canu.ffn # nucleotide sequences of genes <br>
Prokka_Canu.fsa <br>
Prokka_Canu.gff # Main annotation file used later on <br>
Prokka_Canu.sqn <br>
Prokka_Canu.tsv # sumamry of annotationas <br>
Prokka_Canu.faa # protein sequences <br>
Prokka_Canu.fna <br>
Prokka_Canu.gbk <br>
Prokka_Canu.log <br>
Prokka_Canu.tbl <br>
Prokka_Canu.txt # statistics <br>

### Results
...

### Discussion
Prokka works by predicting genes, detecting rRNA and tRNA genes and assigning preliminary functional annotations using internal databases.