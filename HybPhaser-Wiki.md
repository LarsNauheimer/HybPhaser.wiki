## Welcome to the HybPhaser wiki!

### **Overview**

HybPhaser is a bioinformatics workflow for the detection and phasing of hybrids in target capture datasets. It is built as an extension to the HybPiper sequence assembly pipeline and consists of several R and command line scripts that are to be executed after a successful assembly using HybPiper. 

In the first part, HybPhaser is used to measure and assess heterozygous sites in the dataset to detect hybrid accessions and to optimize the dataset by reducing missing data and removing putative paralogs. Finally, consensus or contig sequences can be collated to generate sequence lists ready for alignment and phylogenetic analyses. 

In the second part, the association of read towards divergent clades is assessed to detect hybrid accessions that can be phased into multiple accessions. The framework phylogeny is used to select suitable references for all major clades across the studies group. The software BBSplit is then used to simultaneously map sequence reads to all clade references recording the proportion of reads matching unambiguously to a single reference. HybPhaser R scripts facilitate running the BBSplit analysis and collate the results into a summary table in order to select suitable accessions that can be phased. 

In the third part BBSplit is used to simultaneously map the sequence reads of selected accessions to relevant clade references and distribute reads into new read files representing accessions of phased haplotypes. HybPhaser R scripts facilitate the running of BBSplit and generate a summery table of the mapping stats. 

Finally, the newly generated read files can then be assembled using HybPiper and HybPhaser similar to the original read files. HybPhaser R scripts can then be used to combine sequence lists and generate a dataset of phased and non-phased accessions. Phylogenetic analysis of this combined dataset can then reveal the origin of hybrid taxa and reduce phylogenetic conflict for better resolved phylogenies. 


### Installation

### 0. Preparation 

### 1. Assessment of SNPs

### 2. Clade association

### 3. Phasing

### 4. Merging datasets

