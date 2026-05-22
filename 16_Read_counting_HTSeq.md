## 16_Read_counting_HTSeq
The aim of this step is to count the aligned reads for further analysis on differential expression.

The software used was HTSeq/2.1.2-gfbf-2024a run on UPPMAX (Pelle cluster).

## Methods
The input files are the sorted_bam files for BH and Serum from step 15_RNA_Mapping_BWA (see 15_RNA_Mapping_BWA in wiki). The annotation file is the Prokka_Canu fasta.gff file from step 10_Genome_Annotation_Prokka (see 10_Genome_Annotation_Prokka in wiki). The annotation file was processed to remove the DNA-sequence from the bottom of Prokka_Canu.gff.

**Commands: <br>**
htseq-count -f bam -s no -r pos -t CDS -i ID $input_Serum $annotation > $output_Serum/_counts.txt

htseq-count -f bam -s no -r pos -t CDS -i ID $input_BH $annotation > $output_BH/_counts.txt

- htseq-count -> run the HTeq counting program
- -f bam -> specifies input format
- -s no -> specifies if input data is strand specific
- -r pos -> BAM file is sorted by genomic position
- -t CDS -> which feature type to count
- -i ID -> which annotation attribute should be used as gene identifier

**Output files: <br>**
Serum: <br>
_counts.txt <br>
ERR1797969_counts.txt <br>
ERR1797970_counts.txt <br>
ERR1797971_counts.txt <br>

BH: <br>
_counts.txt <br>
ERR1797972_counts.txt <br>
ERR1797973_counts.txt <br>
ERR1797974_counts.txt <br>

## Results
**For BH: <br>**
Total reads assigned to genes: 11618591 <br>
Genes with > 10 counts: 2747 <br>
Genes with zero counts: 137 <br>
Top 20 highest expressed diagnostics or genes: <br>

| Diagnostic | BH 1 | BH 2 | BH 3 |
| --- | --- | --- | --- |
| __ambiguous | 1061080 | 1162914 | 995590 |
| __no_feature | 863122 | 832302 | 784064 |
|AIMJOMNI_01474 | 369881 | 377291 | 348055 |
|AIMJOMNI_01021 | 225825 | 220702 | 176544 |
|AIMJOMNI_02047 | 206657 | 227173 | 198157 |
|__not_aligned | 193952 | 183419 | 168437 |
|AIMJOMNI_01496 | 169612 | 159271 | 142414 |
|__too_low_aQual | 159945 | 149119 | 139418 |
|AIMJOMNI_02487 | 153000 | 180528 | 170145 |
|AIMJOMNI_01473 | 151576 | 144347 | 140317 |
|AIMJOMNI_02490 | 111985 | 111191 | 107250 |
|AIMJOMNI_01503 | 106239 | 105052 | 91392 |
|AIMJOMNI_00845 | 103354 | 104925 | 96398 |
|AIMJOMNI_01482 | 97914  | 80173  | 78621 |
|AIMJOMNI_01020 | 97643  | 99281  | 91637 |
|AIMJOMNI_01502 | 89165  | 71878  | 74643 |
|AIMJOMNI_00803 | 79970  | 68616  | 67049 |
|AIMJOMNI_01206 | 76644  | 86457  | 78765 |
|AIMJOMNI_01374 | 75590  | 70999  | 67062 |
|AIMJOMNI_01373 | 74935  | 68784  | 65425 |

**For Serum: <br>**
Total reads assigned to genes: 8004878 <br>
Genes with > 10 counts: 2729 <br>
Genes with zero counts: 150 <br>

Top 20 highest expressed diagnostics or genes: <br>
| Diagnostic | Serum 1 | Serum 2 | Serum 3 |
| --- | --- | --- | --- |
| __no_feature  |  4162923| 4444484 |4488642 |
| __ambiguous   |  572081|  686231 | 611774 |
| __too_low_aQual |238903 | 282648 | 264179 |
| AIMJOMNI_01211  |227857 | 268430 | 244594| 
|__not_aligned |  227318 | 239594 | 239012|
|AIMJOMNI_02308 | 162653 | 163675 | 167318|
|AIMJOMNI_02290 | 130683 | 150214 | 134378|
|AIMJOMNI_02988 | 125202 | 159829 | 144079|
|AIMJOMNI_01474 | 101585 | 122755 | 117098|
|AIMJOMNI_00119 | 100438 | 117835 | 110517|
|AIMJOMNI_00587 | 95688  | 108704 | 110320|
|AIMJOMNI_01631 | 87636  | 101232 | 105722|
|AIMJOMNI_00339 | 77951  | 88818  | 78928|
|AIMJOMNI_00483 | 67583  | 75646  | 72858|
|AIMJOMNI_00582 | 63975  | 73373  | 81699|
|AIMJOMNI_00583 | 56040  | 61936  | 68670|
|AIMJOMNI_01461 | 54868  | 63589  | 57917|
|AIMJOMNI_00845 | 53384  | 62321  | 57705|
|AIMJOMNI_02487 | 53200  | 65219  | 60924|
|AIMJOMNI_00581 | 51526 |  61462  | 69327|

## Discussion
Plus answers to Q22 Grade 4. <br>
Using the top 20 diagnostics found in BH and Serum the following tables were created from the Prokka_Canu.gff file (see 10_Prokka in wiki). These genes and their explanations below that were ggenerated in this step will be used for the differential expression analysis in the following step see (17_Differential_Expression_DESeq in wiki). I chose genes with more than 10 counts as an "expressed" gene. For BH that number is 2747, and for Serum 2729. Most genes are not expressed as we for BH have 11618591 total reads assigned to genes but only 2747 that are "expressed" in my threshold. For serum we have 8004878 total reads assigned to genes but only 2729 genes that are "expressed".

Histograms showing the distribution of the counts per gene: 

<img width="902" height="740" alt="Dist_gen_expression" src="https://github.com/user-attachments/assets/621f63c0-3628-4e6f-9bc0-5e518752a012" />
<img width="902" height="740" alt="Gene_count_distri" src="https://github.com/user-attachments/assets/5356bed6-513a-4945-8a72-1c7f4447cb0c" />

__no_feature = Reads mapped somewhere in the genome but did not overlap any annotated CDS. <br>
__ambiguous = Reads overlap more than one gene. HTSeq cannot decide which gene gets the count. <br>
__too_low_aQual = Reads failed minimum alignment quality threshold. <br>
__not_aligned = Reads never mapped to genome. <br>

**BH: <br>**
| Gene identifier | Gene name | Protein function | Uniprot relative |
| --- | --- | --- | --- |
|AIMJOMNI_01474 | tuf_2 | Elongation factor Tu | UniProtKB:P33166 |
|AIMJOMNI_01021 | rplJ | 50S ribosomal protein L10 | UniProtKB:Q5XCB5 |
|AIMJOMNI_02047 | fba | Fructose-bisphosphate aldolase | UniProtKB:P0A4S2 |
|AIMJOMNI_01496 | secY | Protein translocase subunit SecY | UniProtKB:Q7A468 |
|AIMJOMNI_02487 | gap_2 | lyceraldehyde-3-phosphate dehydrogenase | UniProtKB:Q59309 |
|AIMJOMNI_01473 | fus | Elongation factor G | UniProtKB:Q5XDW4 |
|AIMJOMNI_02490 | eno | Enolase | UniProtKB:Q8GR70 |
|AIMJOMNI_01503 | rplQ | 50S ribosomal protein L1792 | UniProtKB:P20277 |
|AIMJOMNI_00845 | ptsI | Phosphoenolpyruvate-protein phosphotransferase | UniProtKB:P23530 |
|AIMJOMNI_01482 | rpsC  | 30S ribosomal protein S3  | UniProtKB:A2RNP9 |
|AIMJOMNI_01020 | rplL  | 50S ribosomal protein L7/L12 | UniProtKB:P0A471 |
|AIMJOMNI_01502 | rpoA  | DNA-directed RNA polymerase subunit alpha  | UniProtKB:P20429 |
|AIMJOMNI_00803 | pyk | Pyruvate kinase  | UniProtKB:P34038 |
|AIMJOMNI_01206 | ldh_2  | L-lactate dehydrogenase | UniProtKB:P00343 |
|AIMJOMNI_01374 | rpoB  | DNA-directed RNA polymerase subunit beta  | UniProtKB:P37870 |
|AIMJOMNI_01373 | rpoC  | DNA-directed RNA polymerase subunit beta  | UniProtKB:P37871 |

**Serum: <br>**
| Gene identifier | Gene name | Protein function | Uniprot relative |
| --- | --- | --- | --- |
|AIMJOMNI_01211 | - | hypothetical protein | - |  
|AIMJOMNI_02308 | folT_2 | Folate transporter FolT | UniProtKB:A0Q1J7|
|AIMJOMNI_02290 | dppE | Dipeptide-binding protein DppE | UniProtKB:P26906 |
|AIMJOMNI_02988 | - | hypothetical protein | - |
|AIMJOMNI_01474 | tuf_2 | Elongation factor Tu | UniProtKB:P33166 |
|AIMJOMNI_00119 | argS | Arginine--tRNA ligase | UniProtKB:Q54869 |
|AIMJOMNI_00587 | purL | Phosphoribosylformylglycinamidine synthase subunit PurL | UniProtKB:P12042 |
|AIMJOMNI_01631 | adhE | Aldehyde-alcohol dehydrogenase | UniProtKB:P0A9Q7 |
|AIMJOMNI_00339 | pbp | Beta-lactam-inducible penicillin-binding protein  | UniProtKB:P07944|
|AIMJOMNI_00483 | tkt  | Transketolase  |UniProtKB:Q5XAK5|
|AIMJOMNI_00582 | purD | Phosphoribosylamine--glycine ligase | UniProtKB:P12039 |
|AIMJOMNI_00583 | purH | Bifunctional purine biosynthesis protein PurH  | UniProtKB:P67544 |
|AIMJOMNI_01461 | tmpC | embrane lipoprotein TmpC | UniProtKB:P29724 |
|AIMJOMNI_00845 | ptsI | Phosphoenolpyruvate-protein phosphotransferase | UniProtKB:P23530 |
|AIMJOMNI_02487 | gap_2 | lyceraldehyde-3-phosphate dehydrogenase | UniProtKB:Q59309 |
|AIMJOMNI_00581 | ydhF |  Oxidoreductase YdhF  | UniProtKB:P76187 |