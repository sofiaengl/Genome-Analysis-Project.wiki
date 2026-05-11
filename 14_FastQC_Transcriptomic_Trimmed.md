## 14_FastQC_Transcriptomic_Trimmed
The aim of this step is to evaluate the quality after trimming.

The software used was FastQC/0.12.1-Java-17 run on UPPMAX (Pelle cluster).

## Method
The input data is the trimmed reads for BH and Serum.

**Commands used: <br>**
fastqc $Trimmed_BH -o $output_BH <br>
fastqc $Trimmed_Serum -o $output_Serum

- -o -> specifies output directory

**Output files:**

## Results
...

## Discussion
...
