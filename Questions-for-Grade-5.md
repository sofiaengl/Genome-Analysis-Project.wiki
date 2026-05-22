## Questions for Grade 5:
### Genome assembly with Nanopore and Illumina reads
1. Which assembly is more suitable for downstream analyses? Why?
- The hybrid SPAdes assembly uising both Illumina and Nanopore data is the worse alternative in this project for downstream analyses as discussed previously during this project, based on larger fragmentation and more contigs. Canu using long reads PacBio data produced a more continous assembly with half of the contigs produced using Illumina, Nanopore and SPAdes as well as a nearly complete chromosome sized contig. The long PacBio reads allowed for Canu to resolve repetitive regions and structural colpexitied better than the SPAdes assembly thus making the Canu assembly more suitable for downstream analyses.

2. What is the size of the largest contig of each assembly?
- Largest contig size for SPAdes is 840 748 bp and 2 763 918 bp for Canu. The Canu assembly produces a nearly complete chromosome sized contig while the SPAdes assembly was more fragmented.

3. Which assembly do you think is more accurate?
- The Canu assembly appears more continous and structurally complete due to the long PacBio reads while the hybrid SPAdes assembly may provide higher base level accuracy from the short Illumina reads. For downstream analyses I chose to use the Canu assembly as I thought it was more suitable because it produced larger contigs and less fragmentation.

4. Compare total assembly length to known/expected genome size. 
- The Canu assembly total length was very close to the expected genome size reported in the paper for *Enterococcus faecium* E745 (2,77 Mb). This indicates that our Canu assembly captured most of the genome and have not shown signs of major missing regions. The SPAdes assembly was more fragmented with more contigs and smaller contig sizes and was not able to map most of the chromosome in one continous contig like Canu was able to do. Both of the assemblies have a total length of > 3.1 Mb which correlates to other genomes found online that are including the chromosome and the plasmids. The reference genome used in this case has a size of just under 2.8 Mb for the chromosome but also comes from a different strain of *Enterococcus faecium*.

### Assembly evaluation extra methods (BUSCO and Mummerplot/ACT)
5. Which BUSCO dataset did you use in your analysis and why?
- The BUSCO datset used the lactobacillales_odb10 dataset as *Enterococcus faecium* is a bacteria in the order lactobacillales. BUSCO datasets contain conserved single-copy orthologus expected to be present in closely related organsims.

6. Identify one BUSCO gene marked as “Fragmented”. Why do you think it was marked as fragmented?
- I had 4 fragmented BUSCO genes in the assembly. One of them is "Ribosomal silencing factor RsfS". I is likely marked as fragmented because only part of the expected gene sequence for it could be reconstructed during the assembly. This can happen if a gene is split into more than one contig or if eg. assembly gaps or sequencing errors from the software interered before the full sequence length was able to be assembled.

7. Identify one BUSCO gene marked as “Multi-copy.” How many copies are present, and what is the function of this gene?
- I had 8 duplicated BUSCO genes in the assembly. One of them is "Glycerol-3-phosphate dehydrogenase". BUSCO identified more than one copy of this gene in the assembly. This could come from a biological duplication or an error from the assembly caused by eg. repetitive regions. Glycerol-3-phosphate dehydrogenase is involved in carbohydrate and lipid metabolism pathways as an enzyme by catalyzing the (reversible) conversion of dihydroxyacetone phosphate (DHAP) + NADH to glycerol-3-phosphate + NAD⁺ and can biologically exist in multiple copies.

8. How did you filter the alignments for your synteny plot?
- I did not apply any additional filtering to the ACT alignments because the large syntenic block and inversions was quite clear and visible. Additional filtering could potentially improve visualisation clarity by removing the smaller alognments but the main structural pattern couls still be interpreted from the unfiltered plot produces.

9. What type of rearrangements can you see in your synteny plot?
- The synteny plot from ACT showerd large conserved syntenic blocks between the assemblies together with inversions visible as reversed alignemnts in the plot produced. These major inversions may reflect biological rearrangements between strains or assembly diffrences caused by repetitive regions as well as different starting points in the genomic sequences.