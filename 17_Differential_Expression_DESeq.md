## 17_Differential_Expression_DESeq

The aim of this step is to visualize and identify genes in *Enterococcus faecium* E475 that are differntially expressed when grown in human serum compared to rich medium, BH. This is to understand how the bacterium adapts its metabolism to a host-like enviroment.

The software used was DeSeq2 run in R. Observe that the code first used was lost and have be regenerated using an AI model and is therefore not fully written by me.

## Methods
The input files for this anslysis is created in the previous step during HTSeq (see 16_Read_Counting_HTSeq in wiki)

DESeq2 performs normalization automatically using size factors to allow for fair comparison between samples. This normalization corrects for different library sizes, different sequencing depth and composition biases so no manual normalization waas preformed.

## Results
Heatmap top 20

<img width="812" height="740" alt="Pheatmap_top20" src="https://github.com/user-attachments/assets/3eeaf639-dcd6-493d-978d-e58e3181fa7d" />

MA plot

<img width="812" height="740" alt="MAplot" src="https://github.com/user-attachments/assets/7314bbd2-a11c-41af-b7de-fb13ebe6df75" />

Paper genes

<img width="812" height="740" alt="Paper genes" src="https://github.com/user-attachments/assets/c11344aa-371d-4165-96e2-86c9f7859141" />

PCA

<img width="812" height="740" alt="PCA" src="https://github.com/user-attachments/assets/9623f4fe-e7d1-4081-8b79-358b786a9377" />

Pheatmap

<img width="812" height="740" alt="Pheatmap" src="https://github.com/user-attachments/assets/1c5b0e4f-8940-4037-a0ef-b2e9415b99df" />

Volcano plot

<img width="812" height="740" alt="Volcano_plot_named" src="https://github.com/user-attachments/assets/9d35245c-fa61-448b-a51b-eca34e45a70a" />

## Discussion
Plus answers to Q23 - Q27 for Grade 4. <br>
The heatmap top 20 visualizes the top 20 genes for both conditions as up or downregulated. AIMJOMNI_01474 is the most expressed gene for BH (see 16_Read_counting_HTSeq) and is also in the top 20 for Serum. AIMJOMNI_01211 is the top expressed gene for Serum but is a hypotetical protein. AIMJOMNI_02308 is the second most expressed gene for Serum and not in the top 20 for BH. In the MA plot we can see the mean of normalised counts for both conditions. The PCA plot shows that the different samples and replicates cluster toogeter. BH samples cluster together and Serum samples cluster together. Good clustering supports reliable differential expression alalyses. The volcano plot shows genes that are up- and downregulated and three of the marked upregulated are AIMJOMNI_00582, Phosphoribosylamine--glycine ligase (purD) and AIMJOMNI_00583, Bifunctional purine biosynthesis protein PurH (purH) as well as AIMJOMNI_00587, Phosphoribosylformylglycinamidine synthase subunit PurL (purL). These can also be seen in the heatmap of paper genes. These are all mentioned in the paper as required for growth in serum during their Tn-seq experiment. I did not perform any Tn-seq experiments but the paper also saw these genes being upregulated during growth in serum in the RNA-seq experiment as well.

The sorting of the differential expression results was based on the threshold used in the paper that this project ius based on. An adjusted p-value < 0.001 and an absolute log2 fold change > 1. These results differ from those published in the article in the way that they are not exactly the same even thogh the same conclusion can be made but, this could be because of many reasons such as using different softwares, different versions of softwares, different reference genomes, different parameters, different preprocessing of the data, different statistical thresholds and so on. Possible improvements of this differential analysis could include having more biological replicates, using a higher sequencing depth, more consistent experimental conditions and improve the sample quality as much as possible.