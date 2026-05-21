## 11_eggNOGmapper
The aim of this step is to improve the annotation of predicted proteins created using Prokka (see 10_Prokka in wiki) using orthology based approaches to create functional annotation and add biological meaning.

The software used was eggnog-mapper/2.1.13-gfbf-2024a run on UPPMAX (Pelle cluster).

### Methods
Input files in this step is the Prokka_Canu.faa fasta file of annotated proteins from the Prokka annotation (see 10_Prokka in wiki).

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
Total proteins: 2966 <br>

Proteins without annotation: 3 <br>

COG annotated: 2639 <br>

KEGG annotated: 1666 <br>

Functional categories observed: <br>
<img width="32" height="242" alt="image" src="https://github.com/user-attachments/assets/66f51b89-dd61-404c-867c-1e1f959c2cf6" />

### Discussion
EggNOGmapper provides Gene Ontology (GO) terms, KEGG pathways and functional categories (COG). 
In Prokka (see 10_Prokka in wiki) we got 1338 hypotetical proteins, that number is now lowered to only 3 after eggNOG. 2639 COG annotations means that a majority of proteins could be assigned to conserved orthologous functional groups. 2966 proteins from the EggNOG compared to 3085 CDS in Prokka is a decrease of 119 coding sequences, this could be from EggNOG filtering short sequences.

The next step in the genomic analysis part of this project can be found in wiki, see 18_Homology_search_BLAST.