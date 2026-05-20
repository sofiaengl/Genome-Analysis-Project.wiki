## 07_BUSCO
The aim of this step is to aassess the completeness of the Canu assembled genome created preciously (see 05_Canu_Assembly in wiki). BUSCO (Benchmarking Universal Single Copy Orthologs) evaluates how ceomplete a genome assembly is based on evolutionary conserved genes expected to be present in a given lineage.

The software used was BUSCO/5.8.2-gfbf-2024a run on UPPMAX (Pelle cluster)

### Methods
The input data is the contigs.fasta file from the Canu assembly (see 05_Canu_Assembly in wiki). The lineage datset used was "lactobacillales_odb10" as the species *Enterococcus faecium* is a part of the Lactobacillales order.

**Command used: <br>**
busco -i $canu -m genome -l lactobacillales_odb10 --out_path $Output -o canu_lactobacillales

- -i -> the input assembly (contigs.fast)
- -m -> sets the analysis mode to genome assemblies
- -l -> specifies the lineage dataset
- --out_path -> specify output directory
- -o -> sets output folder name

**Output files:  <br>**
usco.log <br>
short_summary.specific.lactobacillales_odb10.canu_lactobacillalesbusco.json <br>
short_summary.specific.lactobacillales_odb10.canu_lactobacillalesbusco.txt <br>

**Output directories: <br>**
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
The BUSCO results provides an estimate of how complete the genome assembly is in terms of expected conserved genes. A high part of complete single-copy BUSCOs indicates that the assembly is fairly complete and reliable. A low number of duplicated genes also indicates a good assembly with eg. low contamination. The number of fragmented and missing BUSCOs are also low and nothing that raises concern. The Canu assembled genome will therefore be continued to be used in the rest of the analyses.

Sources: <br>
https://www.biobam.com/genome-completeness-assessment-with-busco/