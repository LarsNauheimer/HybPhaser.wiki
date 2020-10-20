## Welcome to the HybPhaser wiki!

### **Overview**

HybPhaser is a workflow for the detection and phasing of hybrids in target capture datasets. It is built as an extension to the HybPiper sequence assembly pipeline and consists of several R and command line scripts that are to be executed after a successful sequence assembly using HybPiper. 

In the first part (SNPs assessment), HybPhaser is used to measure and assess heterozygous sites in the dataset to detect hybrid accessions and to optimize the dataset by reducing missing data and removing putative paralogs. Consensus sequences or contigs can be collated to generate sequence lists ready for alignment and phylogenetic analyses. 

In the second part (Clade association), the association of read towards divergent clades is assessed to detect hybrid accessions that can be phased into multiple accessions. The framework phylogeny is used to select suitable references for all major clades across the studies group. The software BBSplit is then used to simultaneously map sequence reads to all clade references recording the proportion of reads matching unambiguously to a single reference. HybPhaser R scripts facilitate running the BBSplit analysis and collate the results into a summary table in order to select suitable accessions that can be phased. 

In the third part (Phasing), BBSplit is used to simultaneously map the sequence reads of selected accessions to relevant clade references and distribute reads into new read files representing accessions of phased haplotypes. HybPhaser R scripts facilitate the running of BBSplit and generate a summery table of the mapping stats. 

Finally, the newly generated read files can then be assembled using HybPiper and HybPhaser similar to the original read files. HybPhaser R scripts can then be used to combine sequence lists and generate a dataset of phased and non-phased accessions. Phylogenetic analysis of this combined dataset can then reveal the origin of hybrid taxa and reduce phylogenetic conflict for better resolved phylogenies. 


### Main Principles of the approach

**Mapping reads to _de novo_ contigs to detect heterozygosity**

Target capture sequence assembly generally relies on _de novo_ assembly, which can lead to chimeric sequences in the presence of divergence between gene variants. While reference mapping can capture heterozygous sites by assigning ambiguity codes, it relies on a reference for sequence assembly. 
HybPhaser maps the sequence reads back onto the_de novo_ contig and generates a consensus sequence that codes heterzygous/SNPs with ambiguity codes. The assessment of SNPs across samples and genes can then be used to detect hybrids (high proportions of SNPs in most genes compared to other samples) and paralogous genes (higher prop. of SNPs in a single gene compared to other genes). 

**Phasing of reads by mapping to multiple references simultaneously**

Hybrid accessions contain sequence reads from both parental lineages. If there is sufficient divergence between the parental lineages, the reads can be associated with different clades by mapping them simultaneously to multiple references and recording to which they map best. HybPhaser applies this principle in two steps. First the association of reads with clades across the studied group is assessed by mapping reads from all accessions to several references representing clades. Samples that have reads associated with more than one clade can then be phased by mapping only to the relevant references and separating the read files accordingly. 


### Installation

### 0. Preparation 

### 1. Assessment of SNPs

### 2. Clade association

### 3. Phasing

### 4. Merging datasets
