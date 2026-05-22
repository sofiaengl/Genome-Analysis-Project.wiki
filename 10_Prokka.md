## 10_Prokka
The aim of this step is to identify genomic features such as genes, rRNA, tRNA and so on in the assembled Canu genome through structural annotation. Prokka is designed to do structural and functional annotations for prokaryotic genomes. It finds genomic features in the assembled genome and assigns possible functions to the potential genes and other genomic elements based on sequence similarity.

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
Plus answers to Q5 - Q18 for Grade 4. <br>
Prokka works by predicting genes, detecting rRNA and tRNA genes and assigning preliminary functional annotations using internal databases. The 8 contigs produced from Canu likely represent the chromosome split into two contigs together with the six plasmids in the dataset. The paper this project is based on reported 3095 predicted coding sequences while this analysis identified 3085 predicted coding sequences. This small difference indicates that the annotation recovered most protein-coding genes in the genome successfully. The annotation also identified 70 tRNA genes and 1 tmRNA gene which matched the values reported in the paper exactly. No rRNA genes were detected which is biologically unlikely since bacteria require rRNA genes in eg. translation. This is likely caused by difficulty in annotating repetitive regions of rRNA or fragmented rRNA regions which would lead to Prokka not being able to annotate them. Because of this, the rRNA annotation is unlikely to be accurate and should not be fully trusted without further validation.

A total of 1338 hypotethical proteins found which is 43% of the total protein protein counts. From this I will continue to eggNOGmapper (see 11_eggNOGmapper in wiki) to hopefully improve this annotation quality. From the annotation we can get a lot of information about our assembled genome. The features we can get from it are eg. total CDS (protein coding sequences), rRNAs (ribosomal RNA), tRNA (transfer RNA), tmRNA (transfer-messenger RNA). I got the following statistics for the fetures: Total CDS: 3085, Total tRNA: 70, Total rRNA: 0, Total tmRNA: 1. The author of the paper this project is based on got the follwing: Total CDS: 3093, Total tRNA: 70, Total rRNA: 18, Total tmRNA: 1. We got the same amount of tmRNA and tRNA and only a difference of 8 protein coding sequences out of thousands. The features that correlate to the same numbers in the reported paper I trust more than the rRNA feature, but not fully before further analyses of those features have been made. From Prokka i got 1338 hypotetical proteins. That was later lowered to 3 after another step of annotations using EggNOGmapper (see 11_eggNOGmapper in wiki). Hypotetical proteins could come from that the predicted genes do not have a match in the databases yet or that they are novel genes. The improvisation i made was to use another annotation software that solved most of the hypotetical proteins. To evaluate the quality of the functional annotation obtained we can look at the precence of essential genes (rRNA missing in this case but the total CDS was high which indicates a good quality). Also by comparing to a reference genome and looking at the hypotetical proteins are other evaluations of the quality of the annotation. From Prokka I got a large part hypotetical proteins but decided to continue by using eggNOG to improve this annotation which resolved a lot of the hypotetical proteins from Prokka.