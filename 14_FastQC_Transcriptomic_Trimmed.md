## 14_FastQC_Transcriptomic_Trimmed
The aim of this step is to evaluate the quality of the RNA-seq data after trimming. See 12_FastQC_Transcriptomic in wiki for the quality before trimming and 13_Transcriptomic_Trimmomatic in wiki for more about the trimming.

The software used was FastQC/0.12.1-Java-17 run on UPPMAX (Pelle cluster).

## Method
The input data are trimmed BH and Serum reads from *Enterococcus faecium* E745 (see 13_Trimmomatic_Transcriptomic in wiki):

**Commands used: <br>**
fastqc $Trimmed_BH -o $output_BH <br>
fastqc $Trimmed_Serum -o $output_Serum

- -o -> specifies output directory

**Output files:** <br>
For BH: <br>
ERR1797972_forward_paired_fastqc.html <br>
ERR1797972_forward_paired_fastqc.zip <br>
ERR1797972_forward_unpaired_fastqc.html <br>
ERR1797972_forward_unpaired_fastqc.zip <br>
ERR1797972_reverse_paired_fastqc.html <br>
ERR1797972_reverse_paired_fastqc.zip <br>
ERR1797972_reverse_unpaired_fastqc.html <br>
ERR1797972_reverse_unpaired_fastqc.zip <br>

ERR1797973_forward_paired_fastqc.html <br>
ERR1797973_forward_paired_fastqc.zip <br>
ERR1797973_forward_unpaired_fastqc.html <br>
ERR1797973_forward_unpaired_fastqc.zip <br>
ERR1797973_reverse_paired_fastqc.html <br>
ERR1797973_reverse_paired_fastqc.zip <br>
ERR1797973_reverse_unpaired_fastqc.html <br>
ERR1797973_reverse_unpaired_fastqc.zip <br>

ERR1797974_forward_paired_fastqc.html <br>
ERR1797974_forward_paired_fastqc.zip <br>
ERR1797974_forward_unpaired_fastqc.html <br>
ERR1797974_forward_unpaired_fastqc.zip <br>
ERR1797974_reverse_paired_fastqc.html <br>
ERR1797974_reverse_paired_fastqc.zip <br>
ERR1797974_reverse_unpaired_fastqc.html <br>
ERR1797974_reverse_unpaired_fastqc.zip <br>

For Serum: <br>
ERR1797969_forward_paired_fastqc.html <br>
ERR1797969_forward_paired_fastqc.zip <br>
ERR1797969_forward_unpaired_fastqc.html <br>
ERR1797969_forward_unpaired_fastqc.zip <br>
ERR1797969_reverse_paired_fastqc.html <br>
ERR1797969_reverse_paired_fastqc.zip <br>
ERR1797969_reverse_unpaired_fastqc.html <br>
ERR1797969_reverse_unpaired_fastqc.zip <br>

ERR1797970_forward_paired_fastqc.html <br>
ERR1797970_forward_paired_fastqc.zip <br>
ERR1797970_forward_unpaired_fastqc.html <br>
ERR1797970_forward_unpaired_fastqc.zip <br>
ERR1797970_reverse_paired_fastqc.html <br>
ERR1797970_reverse_paired_fastqc.zip <br>
ERR1797970_reverse_unpaired_fastqc.html <br>
ERR1797970_reverse_unpaired_fastqc.zip <br>

ERR1797971_forward_paired_fastqc.html <br>
ERR1797971_forward_paired_fastqc.zip <br>
ERR1797971_forward_unpaired_fastqc.html <br>
ERR1797971_forward_unpaired_fastqc.zip <br>
ERR1797971_reverse_paired_fastqc.html <br>
ERR1797971_reverse_paired_fastqc.zip <br>
ERR1797971_reverse_unpaired_fastqc.html <br>
ERR1797971_reverse_unpaired_fastqc.zip <br>

## Results

## ERR1797969_forward_paired.fastq.gz
<img width="183" height="313" alt="image" src="https://github.com/user-attachments/assets/9274a1e8-f12c-40a6-901a-23ee395ac10c" />

Per Base Sequence Quality: <br>
<img width="565" height="400" alt="image" src="https://github.com/user-attachments/assets/b2335d69-c377-451a-b0b4-f85ebfb13d04" />

## ERR1797969_reverse_paired.fastq.gz
<img width="182" height="311" alt="image" src="https://github.com/user-attachments/assets/2a78d632-2d7c-458b-b62a-93cbad159291" />

Per Base Sequence Quality: <br>
<img width="566" height="397" alt="image" src="https://github.com/user-attachments/assets/9179bf18-edd6-47b8-b45e-356b1403f89a" />

## ERR1797970_forward_paired.fastq.gz
<img width="183" height="309" alt="image" src="https://github.com/user-attachments/assets/e9618f2c-ac26-4cc4-a53a-cc0a9b33aea7" />

Per Base Sequence Quality: <br>
<img width="570" height="392" alt="image" src="https://github.com/user-attachments/assets/686f14b7-1fb4-4199-a9d5-15f91271f4ad" />

## ERR1797970_reverse_paired.fastq.gz
<img width="180" height="313" alt="image" src="https://github.com/user-attachments/assets/f453c795-7131-424b-979a-55dec2cb114f" />

Per Base Sequence Quality: <br>
<img width="566" height="398" alt="image" src="https://github.com/user-attachments/assets/359451c5-bcbe-48c7-88ed-f8b0abd795bb" />

## ERR1797971_forward_paired.fastq.gz
<img width="202" height="341" alt="image" src="https://github.com/user-attachments/assets/cf7094ba-9bb2-4786-ad44-4b737316ed45" />

Per Base Sequence Quality: <br>
<img width="568" height="400" alt="image" src="https://github.com/user-attachments/assets/89e90dd4-63dc-4a5a-b9fb-ba832c096c53" />

## ERR1797971_reverse_paired.fastq.gz
<img width="182" height="307" alt="image" src="https://github.com/user-attachments/assets/ca7c2ca1-c994-4f6c-b0b5-caf4ddbae7c4" />

Per Base Sequence Quality: <br>
<img width="569" height="394" alt="image" src="https://github.com/user-attachments/assets/dee88c5c-b1cc-4f0c-8738-3e52d4b2503c" />

## Serum:

## ERR1797972_forward_paired.fastq.gz
<img width="182" height="316" alt="image" src="https://github.com/user-attachments/assets/f5c2e009-6a72-4a1e-abf4-58d147fac1ce" />

Per Base Sequence Quality: <br>
<img width="569" height="395" alt="image" src="https://github.com/user-attachments/assets/3b714681-04eb-4fa6-bab5-3fbdd8176b5e" />

## ERR1797972_reverse_paired.fastq.gz
<img width="182" height="309" alt="image" src="https://github.com/user-attachments/assets/85f4db74-8172-4380-8da0-50c16e8c3da2" />

Per Base Sequence Quality: <br>
<img width="566" height="398" alt="image" src="https://github.com/user-attachments/assets/4fc74fe2-8853-436d-94b0-667834f55484" />

## ERR1797973_forward_paired.fastq.gz
<img width="203" height="341" alt="image" src="https://github.com/user-attachments/assets/1fae8448-8963-401b-a5ad-5fbab46b6eb5" />

Per Base Sequence Quality: <br>
<img width="574" height="401" alt="image" src="https://github.com/user-attachments/assets/6ee2147f-cec4-4b4e-ae3f-d0d8b1283c38" />

## ERR1797973_reverse_paired.fastq.gz
<img width="201" height="345" alt="image" src="https://github.com/user-attachments/assets/1d8c82d6-f0f7-4667-9ff7-2df011ff0d7d" />

Per Base Sequence Quality: <br>
<img width="566" height="399" alt="image" src="https://github.com/user-attachments/assets/26dc8ccf-3f49-4d8b-851b-f53d596ccdaf" />

## ERR1797974_forward_paired.fastq.gz
<img width="203" height="345" alt="image" src="https://github.com/user-attachments/assets/ce15d3d3-cb2f-4967-b593-854cb6a22982" />

Per Base Sequence Quality: <br>
<img width="575" height="398" alt="image" src="https://github.com/user-attachments/assets/cd678367-2639-4b98-b70f-f15cebbca91d" />

## ERR1797974_reverse_paired.fastq.gz
<img width="203" height="341" alt="image" src="https://github.com/user-attachments/assets/5aa318c2-f515-4e5b-846e-6bd3dba60293" />

Per Base Sequence Quality: <br>
<img width="572" height="398" alt="image" src="https://github.com/user-attachments/assets/cf85d270-8008-4a28-9cd7-08b3c47d91bb" />

## Discussion
The quality of the trimmed reads were generally of higher quality than before. No adapter contamination was detected. The reads will then further be used for downstream analyses.
