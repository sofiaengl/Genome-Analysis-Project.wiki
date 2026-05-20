## 08_MUMmerplot
The aim of this step is to evaluate the structural synteny of the Canu genome assembly (see 05_Canu_Assembly in wiki) comparing it to a reference genome. 

The software used in this step was MUMmer/4.0.1-GCCcore-13.3.0 run on UPPMAX (Pelle cluster).

### Methods
The input data is the assembled genome (see 05_Canu_Assembly on wiki) and a reference genome of *Enterococcus faecium* E745 (NCBI RefSeq assembly GCF_009734005.1). First pairwise alignments between the Canu assembly and the reference genome were generated using nucmer. Then filtering was applied using delta-filter to keep only the best one-to-one alignments. Then mummerplot was used to generate a dot plot (seen in results) which shows the synteny between the assebled genome and the refernece genome.

**Command used: <br>**
nucmer --prefix $Output/MUMmer_alignment $Reference $Canu <br>
delta-filter -1 $Output/MUMmer_alignment.delta > $Output/MUMmer_alignment.filtered.delta <br>
mummerplot --png --layout --filter --prefix $Output/MUMmer_plot $Output/MUMmer_alignment.filtered.delta -R $Reference -Q $Canu <br>

- --prefix -> defines the output name for all files generated
- -1 -> keeps the fest one-to-one alignments
- --png -> plot output in png format
-- layout -> generate cleaner plot layout
- --filter -> removes redundant or low quality alignments

**Output files: <br>**
MUMmer_alignment.delta <br>
MUMmer_alignment.filtered.delta <br>
MUMmer_plot.filter <br>
MUMmer_plot.fplot <br>
MUMmer_plot.gp <br>
MUMmer_plot.png <br>
MUMmer_plot.rplot <br>

### Results
<img width="800" height="800" alt="MUMmer_plot" src="https://github.com/user-attachments/assets/a16a0643-e531-4796-bc48-62fe8caf7dcd" />

Diagonal purple lines going from bottom left to top right:
- Regions  where the Canu assembly aligns in the same orientation as the reference genome.

Diagonal blue lines going from top left to bottom right:
- Regions where the Canu assembly aligns in the reverse orientation to the reference genome.

### Discussion
By structurally comparing the assembly to a reference genome we can identify large-scale structural diffrenecs such as inversions, duplications and missassemblies between the assembled genome and the reference genome. The breaks in the lines and the blue, reverse orientation lines could be a result of the alignments not having the same starting position in the genomes. The precence of longer lines shows that large parts of the genome are assembled correctly and continously. The scattered dots could represent small repetitive regions, low confidense regions, plasmid sequences or duplicated regions.