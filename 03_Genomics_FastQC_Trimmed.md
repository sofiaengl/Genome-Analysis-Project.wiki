## 03_Genomics_FastQC_Trimmed
The aim of this step is to evaluate the quality of the Illumina sequencing reads after trimming. See 01_Genomics_FastQC in wiki for the quality before trimming and 02_Genomic_Trimmomatic in wiki for more about the trimming.

The software used was FastQC/0.12.1-Java-17 run on UPPMAX (Pelle cluster).

### Methods
The input data is trimmed paired-end Illumina sequencing reads from *Enterococcus faecium* E745 (files from 02_Genomic_Trimmomatic in wiki):

Forward reads (Illumina_1): E745-1.output_forward_paired.fastq.gz
Reverse reads (Illumina_2): E745-1.output_reverse_paired.fastq.gz

Command used: <br>
fastqc $Illumina_1 $Illumina_2 -o $output
- -o -> specifies output directory

Output files: <br>
E745-1.output_forward_paired_fastqc.html <br>
E745-1.output_reverse_paired_fastqc.html <br>
E745-1.output_forward_paired_fastqc.zip <br>
E745-1.output_reverse_paired_fastqc.zip <br>

## Results
### Results - Forward Reads
#### Per Base Quality:
<img width="800" height="600" alt="per_base_quality" src="https://github.com/user-attachments/assets/d68690e6-ef4a-4f49-bba9-a10cf56b3bfd" />

- Overall read quality was very high across the full read length. Phred scores remained above Q34 (mean) at all positions with many positions reaching around Q38-Q40.
- The final 3´ end bases remain above Q34 (mean) which is considered high quality. No severe quality drop observed at the read end.

#### Per Base Sequence Content:
<img width="800" height="600" alt="per_base_sequence_content" src="https://github.com/user-attachments/assets/c612f35e-d588-46f4-81b8-63fa3dcc811f" />

- Base composition looks stable across most positions and show no major abnormalities.

#### Per Sequence Quality:
<img width="800" height="600" alt="per_sequence_quality" src="https://github.com/user-attachments/assets/6b1e2fef-3d0e-4e61-964e-3097d7b6cd6f" />


- The average Phred score is Q38, indicates very good quality reads.

#### Per Sequence GC Content:
<img width="800" height="600" alt="per_sequence_gc_content" src="https://github.com/user-attachments/assets/fea283ba-4b5e-40c7-987c-feb929d262a3" />

- GC distribution looks normal and consistent with the expectation for the species.

#### Sequence Duplication Levels:
<img width="800" height="600" alt="duplication_levels" src="https://github.com/user-attachments/assets/d74acc4a-30e4-439f-b589-bed904f2d322" />

- Duplication levels are low and do therefore indicate no problematic PCR bias.

#### Adapter Content:
<img width="800" height="600" alt="adapter_content" src="https://github.com/user-attachments/assets/3d67c7ef-75e0-4a1d-96f6-2a4d6ede71f7" />

- No adapter contamination was detected.

#### Overrepresented Sequences:
- No overrepresented sequences were reported.

### Results - Reverse Reads
#### Per Base Quality:
<img width="800" height="600" alt="per_base_quality" src="https://github.com/user-attachments/assets/5cda19bd-e7e3-47cc-ac41-2661f33c4a53" />

- Read quality is very high in the first ~60 bp with a gradual quality decrease when moving closer to the 3´ end. The Phred score still stays above Q33 (mean) for the entire full length, indicating good quality reads.

#### Per Base Sequence Content:
<img width="800" height="600" alt="per_base_sequence_content" src="https://github.com/user-attachments/assets/44fc3629-56ba-41d4-b5d0-e1f72b90c295" />

- Base composition looks stable across most positions and show no major abnormalities.

#### Per Sequence Quality:
<img width="800" height="600" alt="per_sequence_quality" src="https://github.com/user-attachments/assets/6e6938cb-e47e-4342-8dc9-57b79f34fdb8" />

- The average Phred score is Q38, indicates very good quality reads.

#### Per Sequence GC Content:
<img width="800" height="600" alt="per_sequence_gc_content" src="https://github.com/user-attachments/assets/8b89effa-05b9-4081-9ee7-95486352b3e7" />

- GC distribution looks normal and consistent with the expectation for the species.

#### Sequence Duplication Levels:
<img width="800" height="600" alt="duplication_levels" src="https://github.com/user-attachments/assets/b486ba61-645d-415c-99cc-f7f0793389a1" />

- Duplication levels are low and do therefore indicate no problematic PCR bias.

#### Adapter Content:
<img width="800" height="600" alt="adapter_content" src="https://github.com/user-attachments/assets/46099fc8-c3d7-4a85-a1f9-fa6246490d1d" />

- No adapter contamination was detected.

#### Overrepresented Sequences:
- No overrepresented sequences were reported.

### Discussion
The trimmed Illumina reads were generally of high quality with a slightly larger quality decrease towards the 3´ end of the reverse reads compared to those of the forward read. No adapter contamination or overrepresented sequences were detected. Overall the sequencing data is considered of sufficent quality for downstream analyses.

The quality after trimming is consistent with the data being preprocessed before as no major improvements of the data came from trimming it. While trimming already trimmed data can cause issues from the overprocessing, this data looks sufficent and can be used in the downstream analyses of this project. 