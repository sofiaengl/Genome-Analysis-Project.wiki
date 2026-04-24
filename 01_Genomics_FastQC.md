## 01_Genomics_FastQC
The aim of this step is to evaluate the quality of the raw genomic sequencing reads before further preprocessing and analyses. 

The software used was FastQC/0.12.1-Java-17 run on UPPMAX (Pelle cluster). 

## Methods
Input data: raw paired-end Illumina sequencing reads from *Enterococcus faecium* E745: <br>

Forward Reads (Illumina_1): /proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_1_clean.fq.gz <br>
Reverse Reads (Illumina_2): /proj/uppmax2026-1-61/Genome_Analysis/1_Zhang_2017/genomics_data/Illumina/E745-1.L500_SZAXPI015146-56_2_clean.fq.gz <br>

Command used: <br>
fastqc $Illumina_1 $Illumina_2 -o $output <br>
- -o -> specifies output directory

Output files: <br>
E745-1.L500_SZAXPI015146-56_1_clean_fastqc.html <br>
E745-1.L500_SZAXPI015146-56_2_clean_fastqc.html <br>
E745-1.L500_SZAXPI015146-56_1_clean_fastqc.zip <br>
E745-1.L500_SZAXPI015146-56_2_clean_fastqc.zip <br>

## Results
### Results - Forward Reads
#### Per Base Quality: <br>
<img width="800" height="600" alt="per_base_quality" src="https://github.com/user-attachments/assets/cebd9c7b-ed31-4627-92f6-1299547a979e" />

- Overall read quality was very high across the full read length. Phred scores remained above Q34 (mean) at all positions with many positions reaching around Q38-Q40.
- The final 3´ end bases remain above Q34 (mean) which is considered high quality. No severe quality drop observed at the read end.

#### Per Base Sequence Content: <br>
<img width="800" height="600" alt="per_base_sequence_content" src="https://github.com/user-attachments/assets/971c4a99-46de-4a1f-b800-ce00ccd724f4" />

- Base composition looks stable across most positions and show no major abnormalities.

#### Per Sequence Quality: <br>
<img width="800" height="600" alt="per_sequence_quality" src="https://github.com/user-attachments/assets/1b939164-5fcd-49b3-ac91-cf2b36d5120b" />

- The average Phred score is Q38, indicates very good quality reads.

#### Per Sequence GC Content: <br>
<img width="800" height="600" alt="per_sequence_gc_content" src="https://github.com/user-attachments/assets/ce27bff9-b0a8-4a98-bb48-b0ffa6aa536e" />

- GC distribution looks normal and consistent with the expectation for the species.

#### Sequence Duplication Levels: <br>
<img width="800" height="600" alt="duplication_levels" src="https://github.com/user-attachments/assets/360a5386-c6f8-46ca-aa58-a8889c117139" />

- Duplication levels are low and do therefore indicate no problematic PCR bias.

#### Adapter Content: <br>
<img width="800" height="600" alt="adapter_content" src="https://github.com/user-attachments/assets/b99cbef6-5c82-431c-8658-ddbe094e490a" />

- No adapter contamination was detected.

#### Overrepresented Sequences: <br>
- No overrepresented sequences were reported.

### Results - Reverse Reads
#### Per Base Quality: <br>
<img width="800" height="600" alt="per_base_quality" src="https://github.com/user-attachments/assets/45471769-7b87-4b7a-a95f-eb8aaca8f2e9" />

- Read quality is very high in the first ~60 bp with a gradual quality decrease when moving closer to the 3´ end. The Phred score still stays above Q33 (mean) for the entire full length, indicating good quality reads.

#### Per Base Sequence Content: <br>
<img width="800" height="600" alt="per_base_sequence_content" src="https://github.com/user-attachments/assets/0e30d229-ed18-4b0a-846f-a8e3cc1ba98e" />

- Base composition looks stable across most positions and show no major abnormalities.

#### Per Sequence Quality: <br>
<img width="800" height="600" alt="per_sequence_quality" src="https://github.com/user-attachments/assets/cc1f2858-cde9-4d36-896d-1ed9dd12c127" />

- The average Phred score is Q38, indicates very good quality reads.

#### Per Sequence GC Content: <br>
<img width="800" height="600" alt="per_sequence_gc_content" src="https://github.com/user-attachments/assets/7681b501-1f78-4e84-9125-6f282a6f37f3" />

- GC distribution looks normal and consistent with the expectation for the species.

#### Sequence Duplication Levels: <br>
<img width="800" height="600" alt="duplication_levels" src="https://github.com/user-attachments/assets/ba632c7f-c6cc-44c2-81cc-b8c912056ff8" />

- Duplication levels are low and do therefore indicate no problematic PCR bias.

#### Adapter Content: <br>
<img width="800" height="600" alt="adapter_content" src="https://github.com/user-attachments/assets/55032622-f4fb-4a81-8400-b7fca096bcdf" />

- No adapter contamination was detected.

#### Overrepresented Sequences: <br>
- No overrepresented sequences were reported.

## Discussion
The raw Illumina reads were generally of high quality with a slightly larger quality decrease towards the 3´ end of the reverse reads compared to those of the forward read. No adapter contamination or overrepresented sequences were detected. Overall the sequencing data is considered of sufficent quality for downstream analyses. 

The provided data was already trimmed prior to being given to us for this project but I decided to continue by trimming this data for learning purposes.