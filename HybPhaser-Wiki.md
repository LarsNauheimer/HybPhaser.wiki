Welcome to the HybPhaser wiki!

Appendix 1 - HybPhaser manual

Introduction
HybPhaser is a bioinformatics workflow for the detection and phasing of hybrids in target capture datasets. It is built as an extension to the HybPiper sequence assembly pipeline and consists of several R and command line scripts that are to be executed after a successful assembly using HybPiper. 
In the first part, HybPhaser is used to measure and assess heterozygous sites in the dataset to detect hybrid accessions and to optimize the dataset by reducing missing data and removing putative paralogs. Finally, consensus or contig sequences can be collated to generate sequence lists ready for alignment and phylogenetic analyses. 
In the second part, the association of read towards divergent clades is assessed to detect hybrid accessions that can be phased into multiple accessions. The framework phylogeny is used to select suitable references for all major clades across the studies group. The software BBSplit is then used to simultaneously map sequence reads to all clade references recording the proportion of reads matching unambiguously to a single reference. HybPhaser R scripts facilitate running the BBSplit analysis and collate the results into a summary table in order to select suitable accessions that can be phased. 
In the third part BBSplit is used to simultaneously map the sequence reads of selected accessions to relevant clade references and distribute reads into new read files representing accessions of phased haplotypes. HybPhaser R scripts facilitate the running of BBSplit and generate a summery table of the mapping stats. 
Finally, the newly generated read files can then be assembled using HybPiper and HybPhaser similar to the original read files. HybPhaser R scripts can then be used to combine sequence lists and generate a dataset of phased and non-phased accessions. Phylogenetic analysis of this combined dataset can then reveal the origin of hybrid taxa and reduce phylogenetic conflict for better resolved phylogenies. 

Dependencies
-	R
o	ape
o	sequinR
o	stringR

-	HybPiper
-	BWA
-	Bcftools
-	Samtools
-	BBMap


Workflow
Prerequisites
1.	Assessment of SNPs
1.1.	Consensus sequence generation
1.2.	Consensus sequence assessment
1.3.	Dataset optimization
1.4.	Assessment of heterozygosity and allele divergence
1.5.	Sequence lists generation
2.	Clade association
2.1.	Selection of clade references
2.2.	Extraction of mapped reads
2.3.	BBSplit script preparation / execution
2.4.	Collation of BBSplit results
3.	Phasing
3.1.	Selection of accessions for phasing
3.2.	BBSplit phasing script preparation and execution
3.3.	Collation of BBSplit phasing results
3.4.	Assembly of phased accessions
4.	Combining phased with non-phased 



0. Prerequisites

The assembly pipeline HybPiper (Johnson et al. 2016, https://github.com/mossmatters/HybPiper) has to be run successfully on a target capture dataset. The required input are the sequence read files and a fasta file with the target sequences. The output of HybPiper will be written into a single folder (HybPiper base folder) that contains one folder for each assembled sample.  

1. SNPs assessment

The R script “R1_SNPs_assessment.R” is a wrapper for the steps 1.2, 1.3, and 1.4 and can be executed after the step 1.1 is performed. The main script combines all configuration steps that are necessary for the single scripts, which can be executed from the main script.  

1.1.	Consensus sequence generation

Consensus sequences summarize the information of assembled sequence reads and can contain ambiguity characters where reads differ. Differences in sequence reads can occur through divergent alleles, paralogous genes, sequencing errors, or contamination. The generation of consensus sequences allows to measure and assess the occurrence of heterozygous sites across the dataset and to identify hybrid taxa as well as paralogous genes. 
To generate consensus sequences, HybPhaser maps the reads mapped of a single locus to the de novo assembled contig of that locus. Both files are available in the HybPiper output. HybPhaser uses BWA for the mapping and bcftools for the variant calling and consensus sequence generation for which the settings can be adjusted. The consensus sequences contain ambiguity characters coding for SNPs. 

The bash script “Bash_1_generate_consensus_sequences.sh” is run from the command line. 
Input: De novo contigs (HybPiper), reads mapped to each locus (HybPiper)
Output: Consensus sequences and processing files for mapping and variant calling (written in HybPiper folder structure)


1.2. Consensus sequence assessment
The R script “1a_count_snps_in_consensus_seqs.R” is used to generate a table with the proportions of SNPs in each locus and sample as well as a table with sequence length. Ambiguity characters that code for 3 different nucleotides are weighted twice of the ones coding for 2 different nucleotides. 

The script requires several variables to be set in the wrapper script “R1_SNPs_assessment.R”: 
-	path_to_hybpiper_results:  set path to the HybPiper base folder 
-	fasta_file_with_targets: direct to the file with target sequences (baits) 
-	txt_file_with_list_of_accessions: direct to a file that contains all sample names (one line per sample)
-	contig: select contig type, either “normal” for standard HybPiper assembly or “supercontig“ for the supercontig assembly, if intronerate.py was used to generate concatenated exon sequenes in HybPiper.


1.3. Dataset optimization
The R script “R1b_optimize_dataset.R” can be used to reduce the proportion of missing data by removing low quality samples and loci as well as removing putative paralog loci. 
Missing data:
HybPhaser graphs and summary statistics for missing data in samples and loci, as well as recovered sequence length for samples as proportion of the target sequence (or the longest target sequence, if multiple exist for a gene). Thresholds can be set to determine which samples are to be excluded from the dataset. These variables can be configured in the wrapper script (R1), which also executes the dataset optimization script (1b).
-	 threshold_exclude_loci_x_missing_samples: loci with x missing samples are to be excluded; settings can be “none”, any number, “1.5*IQR” (to choose outlier values that fall outside of 1.5x the interquartile range of all samples), or “proportion”
-	proportion_of_missing_samples_per_locus: [any number from 0 to1]; only relevant if “proportion” was selected before
-	 threshold_exclude_samples_x_missing_loci: samples with x missing loci are to be excluded; settings can be “none”, any number, “1.5*IQR” (to choose outlier values that fall outside of 1.5x the interquartile range of all samples), or “proportion”
-	proportion_of_missing_loci_per_sample: [any number from 0–1]; only relevant if “proportion” was selected before
-	 threshold_exclude_samples_x_proportion_of_target_sequence: samples with low proportions of recovered sequence length can be removed; [any number from 0–1]
All dataset optimization steps for missing data are applied simultaneously before moving to the next step.

Putative paralogs:
Genes with unusually high proportions of SNPs compared to other genes might have heterozygous sites due to the presence of paralogous genes or contamination. Recent paralogs might be restricted to a single species, while ancient paralogs can be shared across many taxa. Removing genes for all samples that have elevated levels of SNPs across several samples can remove paralogous genes where only a single copy is present. In the script ‘R1b_optimize_dataset.R’ putative paralogs can be removed across all samples and for each sample individually.
The thresholds can be set in the wrapper script R1:

-	threshold_exclude_loci_paralogs_4all_propSNP: If the average proportion of SNPs of the locus (across all samples) is equal or higher than the set threshold, the locus is removed. [e.g., "none", "1.5*IQR", 0.01,  or any other numeric value]
-	remove_paralogs_4each:  ["yes", "no"] If “yes” then all outlier loci per sample are excluded. Outlier loci have a higher proportion of SNPs than 1.5*IQR of all other loci of that sample (only taking into account loci that have any amount of SNPs). 


1.4. Assessment of heterozygosity and allele divergence
The script “Rscript_1c_summary _table.R” generates a table summarizing the results from the SNPs assessment after applying the dataset optimization steps. It can be used to assess the proportion of loci with any SNPs (heterozygosity) and the proportion of SNPs (allele divergence) in order to detect hybrid samples.
Hybrids are expected to have a high heterozygosity (>80%) as well as a considerable allele divergence (>1%). These values can vary depending on the dataset, sequencing quality, study group, and many other factors. They should be evaluated relative to each other. High allele divergence can indicate a large population with diverse allele variants or in hybrids it can be the divergence between the parental alleles and correlate to the divergence of the parental species. A low allele divergence can indicate low allele diversity, e.g. occurring in isolated populations.  

1.5. Sequence lists generation
The R script “Rscript_1d_generate_sequence_lists.R” can be run from the wrapper script R1. It collected de novo assembled contig sequences (HybPiper) and remapped consensus sequences (HybPhaser) and creates sequence lists for each locus and for each sample as well as without or with the dataset optimization applied. In total eight folder are generated that contain the sequence lists in fasta format:
consensus_sample_raw, 
consensus_sample_clean, 
consensus_loci_raw,
consensus_loci_clean,
contig_sample_raw, 
contig _sample_clean, 
contig _loci_raw,
contig _loci_clean.

These sequence lists can be aligned in order to perform phylogenetic analyses. 


2. Clade association
Hybrid accessions contain sequence reads from divergent parents, which can be phased if the parents are sufficiently divergent. The clade association step of HybPhaser maps all reads onto multiple references representing divergent clades and thus identify hybrids with divergent parents. The software BBSplit (BBMap) is used to simultaneously map the reads to the multiple references and record the proportion of reads mapped unambiguously to each reference. 
The wrapper script “R2_clade_association.R” is used to generate a command line script that executes the BBSplit analysis (2a) and summarizes the results (2b). Required variables can be set in the wrapper script, which has also the option to execute the subscripts. 

2.1.	Selection of clade references
Based on a framework phylogeny (using the generated sequence lists), the user has to select suitable clade references. Ideally, clades should be selected that have similar phylogenetic distance across the phylogeny. Too many clades will result in less reads mapping unambiguously towards a single reference, and too few clades will result in accessions not mapping to any reference. 
Further accessions chosen to represent clades should have low heterozygosity and low allele divergence but high sequence recovery (number of loci sequenced and proportion of target sequence). 
A table (CSV format) listing the clade references as well as an abbreviated name needs to be generated by the user.


2.2.	Extraction of mapped reads
Read files vary in the proportion of reads that match the target sequences, which has impact on the proportion of reads mapping to the clade references. It is therefore recommended to only use reads for the clade association that mapped to the target sequences. HybPiper generates a bam file that marked all reads that mapped to the target sequences, which can be extracted using the command line script “Bash_2_extract_mapped_reads.sh”.
The script (Bash2) generated new read files in a subfolder of the HybPiper folder (“_mapped_reads”), which can be used for the clade association analysis. 

For an even more precise clade association assessment one can use BBNorm (BBMap package), which can be used to normalize the coverage in the mapped reads. The coverage of mapped reads is generally higher in the center of the targeted exons and drop towards the margins. If the sequencing coverage is high enough, a normalization step can be beneficial. 

2.3.	BBSplit script preparation / execution
The R script “Rscript_2a_prepare_bbsplit_results.R” can be used to generate the executable command line files that run the clade association mapping. It can also execute the script in R, although the mapping is time consuming and might be rather executed from the command line. 

Variables to be set in the wrapper script (R2): 
-	path_to_HybPhaser_results: path to HybPhaser result folder (e.g. .../HybPiper/_HybPhaser/)
-	path_to_clade_association_folder: path to the output folder; best as subfolder in the HybPhaser folder (e.g. ".../hybpiper_results/HybPhaser_supercontig/clade_association_1")
-	csv_file_with_clade_reference_names: set filename for the previously prepared text file with reference sample names 
-	path_to_read_files_cladeassociation: set folder that contains sequence read files (e.g. ".../HybPiper/_mapped_reads/") 
-	read_type_cladeassociation: set whether reads are single or paired-end reads (single end, if you use the mapped-only reads) ["single-end" or "paired-end"]
-	ID_read_pair1: if reads are paird-end, set unique part of filename including the ending (e.g. "_R1.fastq", "_R2.fastq"). If reads are single-end, you can ignore this.
-	ID_read_pair2: similar to “ID_read_pair2”
-	path_to_reference_sequences: set folder that contains the sequences of samples to select the clade reference sequences  (e.g., .../HybPiper_results/HybPhaser/sequences/consensus_samples_raw")
-	path_to_bbmap: set folder to bbmap binaries, if bbmap is not in your path variable
-	no_of_threads: set number of threads to be used for BBSplit [any number]
-	run_bash_script_in_R: select whether the script is run directly in R [“yes”] or whether to run it manually from command line using the generated script 

2.4.	Collation of BBSplit results
The script “Rscript_2b_collate_bbsplit_results.R” generates a summary table based on the BBSplit output files. It displays the proportions of reads from each sample mapping unambiguously to each of the clade references. 
This table is essential to select accessions that can be phased. 


3. Phasing
Hybrids with reads associated to multiple clades can be phased accordingly into phased accessions that approximate the phased haplotype accessions. BBSplit has the option to map reads to multiple references and distribute reads to new files. Here it is used so reads that map unambiguously to a single reference are assigned to only the regarding read file, while reads that map ambiguously to multiple references are assigned to all read files. This generated phased accessions that differ in the relevant sequences where SNPs occur. 
The HybPhaser wrapper script “R3_phasing.R” can be used to facilitate the application of BBSplit by generating an executable command line script and generates a summary table of the BBSplit results. 

3.1. Selection of accessions for phasing
The selection of suitable accessions for the phasing step has to be done by the user based on the clade association. A table (CSV format) listing the accession to be phased as well as the relevant references needs to be generated by the user.
The file needs to be a comma separated file with the following header (columns): samples,ref1,abb1,ref2,abb2,ref3,abb3,...
-	samples is the sample name that should be phased
-	ref1 is the sample name of the 1st reference
-	abb1 is the abbreviation for the 1st reference
-	…
3.2. BBSplit phasing script preparation and execution
The script “Rscript_3a_prepare_phasing_script.R” can be used to generate the command line script that executes the BBSplit phasing step, or it can be run inside the R script. 
All requ
-	path_to_HybPhaser_results: set HybPhaser basefolder
-	path_to_read_files_phasing: set path to read files that should be phased
-	read_type_phasing: set whether reads are paired-end or single-end ["paired-end" or “single-end"]
-	ID_read_pair1: if reads are paird-end, set unique part of filename including the ending (e.g. "_R1.fastq")
-	ID_read_pair2: if reads are paird-end, set unique part of filename including the ending (e.g. "_R2.fastq")
-	path_to_reference_sequences: set folder for reference sequences (e.g. "/sequences/HybPhaser_samples_raw")
-	path_to_bbmap_executables: set path to bbmap executables (if not in path)
-	path_to_phasing_folder: set path to phasing output folder
-	csv_file_with_phasing_prep_info: set CSV file with accessions to phase and relevant references
-	no_of_threads_phasing: set number of maximum used threads [any number]
-	run_bash_script_in_R: set whether to run the script to run the bbsplit analyses in R instead of in the terminal ["yes" or "no"]
-	path_for_phased_reads: set output folder for phased reads 
-	path_for_phasing_stats: set output folder for phasing stats


3.3. Collation of BBSplit phasing results
The script “Rscript_3b_collate_phasing_stats.R” generated a summary table that displays the proportion of reads that matched unambiguously to each of the references the accession was phased to. 
The ratio of reads mapped to different references can give insights into the ploidy level, e.g. a F1 hybrid between two parents should roughly have a 1:1 ratio of parental haplotypes, but a tetraploid might have a 3:1 ratio under certain circumstances.  

3.4. Assembly of phased accessions
The phased accessions can be assembled similar to the original accessions using HybPiper and HybPhaser (part1). The resulting sequence lists can then be used for phylogenetic analyses, ideally combined with the non-phased accessions. 

4 Merging of datasets
The R script wrapper “R4_combining_phased_with_normal.R” can be used to combine the phased with the normal sequence lists. It is possible to make subsets of the combined dataset using text files listing accession or loci to be included or excluded. 

In the wrapper script all required variables can be set:
-	path_to_hybpiper_results:  set HybPiper base folder
-	path_to_hybpiper_results_phased: set Hybpiper base folder of phased accessions
-	fasta_file_with_targets: set file with sequence targets
-	txt_file_with_list_of_accessions: set file with a list of normal accessions (e.g. ".../hybpiper/namelist.txt")
-	txt_file_with_list_of_phased_accessions: set file with list of phased accessions (e.g. ".../hybpiper_phased/namelist_phased.txt")
-	sequence_type:  set sequence list name to be combined (referring to the folder name in the sequences subfolder, e.g. "consensus_loci_clean" or "contig_loci_clean") 
-	contig: set contig type ["normal" or "supercontig"]
-	name_of_sequence_list_output:  set name of the output sequence list 
-	file_with_samples_included: define subset by listing accession to include (“” will include all)
-	file_with_samples_excluded: define subset by listing accession to exclude (“” will exclude none)
-	file_with_loci_excluded: define subset by listing loci to exclude (“” will exclude none)
-	exchange_phased_with_not_phased_samples: set whether the non-phased accessions of the phased samples will be exchanged. ("yes" will exclude normal accessions, "no" will include normal and phased accessions from the same sample)

The combined sequence lists are ready for alignment and phylogenetic analyses. 
