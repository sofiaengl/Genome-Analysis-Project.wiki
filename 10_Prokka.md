## 10_Prokka
The aim of this step is to identify genomic features such as genes, rRNA, tRNA and so on in the assembled Canu genome through structural annotation. 
This tool is designed to make structural and functional annotations for prokaryotic genomes. It finds genomic features in the assembled DNA and assigns possible functions to the potential genes and other genomic elements based on sequence similarity.
It processes assembled genomic DNA sequences and predicts potential genes, assigning functional annotations such as gene names, protein products, and functional descriptions based on similarity to known proteins.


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
Prokka_Canu.ffn <br>
Prokka_Canu.fsa <br>
Prokka_Canu.gff <br>
Prokka_Canu.sqn <br>
Prokka_Canu.tsv <br>
Prokka_Canu.faa <br>
Prokka_Canu.fna <br>
Prokka_Canu.gbk <br>
Prokka_Canu.log <br>
Prokka_Canu.tbl <br>
Prokka_Canu.txt <br>

### Results

Total genome size from FASTA: 3122993

Number of contigs: 8

Total CDS: 3085

Total tRNA: 70

Total rRNA: 0

Total tmRNA: 1

Total repeat regions: 0

Number of hypothetical proteins: 1338

<img width="149" height="155" alt="image" src="https://github.com/user-attachments/assets/eb3c1dd0-85ee-4588-8a99-baa2fb60acc0" />

<img width="62" height="170" alt="image" src="https://github.com/user-attachments/assets/235f32f8-ba38-4f29-b0a4-a80686041465" />

### Discussion
Prokka works by predicting genes, detecting rRNA and tRNA genes and assigning preliminary functional annotations using internal databases. The 8 contigs are probably 6 plasmids in the dataset plus 2 contigs of the chromosome. The paper this project is based on reported 3095 predicted coding sequences and this analysis got 3085 predicted coding sequences. This is very close which indicates that the annotation recovered most protein-coding genes successfully. No rRNA genes were detected which is biologically unlikely since bacteria require rRNA in translation. This may be from difficulty in annotating repetitive regions of rRNA or fragmented rRNA regions which would lead to Prokka not being able to annotate them. 1338 hypotethical proteins found is 43% of the total protein protein counts. From this I will continue to eggNOGmapper (see 11_eggNOGmapper in wiki) to hopefully improve this annotation.