## 07_BUSCO
The aim of this step is to aassess the completeness of the canu assembly created preciously (see 05_Canu_Assembly in wiki). BUSCO (Benchmarking Universal Single Copy Orthologs) evaluates how ceomplete a genome assembly is by searching fot a set of conserved single copy genes expected to be present in a given lineage.

The software used was BUSCO/5.8.2-gfbf-2024a run on UPPMAX (Pelle cluster)

### Methods
The input data is the contigs.fasta file from the Canu assembly (see 05_Canu_Assembly in wiki).

Command used: <br>
busco -i $canu -m genome -l lactobacillales_odb10 --out_path $Output -o canu_lactobacillales
- -i -> the input assembly (contigs.fast)
- -m -> sets the analysis mode to genome assemblies
- -l -> specifies the lineage dataset
- --out_path -> specify output directory
- -o -> sets output folder name

singularity exec /proj/uppmax2026-1-61/Genome_Analysis/busco.sif busco -i /home/soen7850/Genome-Analysis-Project/Analyses/02_Genome_Assembly_and_Anno
tation/05_Genome_Assembly_Canu_output/efaecium_PacBio_Assembly.contigs.fasta -m genome -l lactobacillales_odb10 --out_path /home/soen7850/Genome-Analysis-Project/Analyses
/02_Genome_Assembly_and_Annotation/07_Assembly_Completeness_BUSCO_output -o canu_lactobacillalesbusco -i /home/soen7850/Genome-Analysis-Project/Analyses/02_Genome_Assembl
y_and_Annotation/05_Genome_Assembly_Canu_output/efaecium_PacBio_Assembly.contigs.fasta -m genome -l lactobacillales_odb10 --out_path /home/soen7850/Genome-Analysis-Projec
t/Analyses/02_Geno


Output files:  <br>
usco.log <br>
short_summary.specific.lactobacillales_odb10.canu_lactobacillalesbusco.json <br>
short_summary.specific.lactobacillales_odb10.canu_lactobacillalesbusco.txt <br>

Output directories: <br>
logs (directoru) <br>
prodigal_output (directory) <br>
run_lactobacillales_odb10 (directory) <br>

### Results
<img width="738" height="514" alt="Skärmbild 2026-04-28 121802" src="https://github.com/user-attachments/assets/e3c9f81e-ae6c-4153-adfd-f865cd4a749d" />

- Complete (single-copy) -> 393
- Complete (duplicated) -> 4
- Fragmented -> 4
- Missing -> 1

### Discussion
BUSCO results provide an estimate of how complete the genome assemblies are in terms of expected conserved genes. A high paart of complete single-copy BUSCOs indicates that the assembly is fairly complete and reliable.