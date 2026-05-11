## 11_eggNOGmapper
The aim of this step is to improve the annotation of predicted proteins created using Prokka (see 10_Prokka in wiki) using orthjology based approaches to create functional annotation and add biological meaning.

The software used was eggnog-mapper/2.1.13-gfbf-2024a run on UPPMAX (Pelle cluster).

### Methods
Input files in this step is the Prokka_Canu.faa fasta file of annotated proteins from the Prokka annotation (see 10_Prokka on wiki).

**Command used:** <br>
Database_dir=/sw/data/eggNOG/5.0/snowy # Database path <br>
emapper.py -i $Prokka_faa --itype proteins --data_dir $Database_dir --cpu 2 -m diamond --output eggNOGmapper_Canu --output_dir $Output --override
- -i -> input file
- --itype -> specifies input type
- --data_dir -> path to the eggNOG database
- --cpu -> number of CPU cores
- -m -> mapping mode
- --output -> prefix for output files
- --output_dir -> specifies output directory directory for output files
- --override -> overwrites existing output files if they already exists

**Output files: <br>**
eggNOGmapper_Canu.emapper.annotations <br>
eggNOGmapper_Canu.emapper.hits <br>
eggNOGmapper_Canu.emapper.seed_orthologs <br>

### Results <br>
Proteins with annotation: <br>
Proteins without annotation: <br>
Major functional categories observed: <br>

### Discussion
"eggNOGmapper maps proteins to othologous groups and transfers functional annotation from known proteins. It also provides Gene Ontology (GO) terms, KEGG pathways and functional categories (COG). Some proteins remain unannotated due to novel genes and lack of database representation."