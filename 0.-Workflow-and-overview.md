
![](https://raw.githubusercontent.com/LarsNauheimer/HybPhaser/main/img/HybPhaser_workflow.png)


### How to use HybPhaser

HybPhaser consists of two bash scripts and several R scripts that can be executed from the main script. Four configuration scripts (one for each part) have to be adjusted before the remaining R-scripts can be run in the main script. 

- **Main script**:  for the execution of all other R scripts
- **Configuration scripts**: to adjust all necessary variables
- **Sub-scripts**: to be left alone

**Data preparation**
1. run HybPiper

**SNPs assessment**
1. generate consensus sequences (bash)

2. adjust config script 1 (R)

3. run scripts for part 1 in main script (R)

4. perform alignments and phylogenetic analyses

**Clade association**

5. extract mapped reads (bash, optional)

6. adjust config script 2 for (R)

7. run scripts for part 2 in main script (R)

**Phasing**

8. adjust config script 3 (R)

9. run scripts for part 3 in main script (R)

**Combine datasets**

10. adjust config script 4 (R)

11. run scripts for part 4 in main script (R)

12. perform alignments and phylogenetic analyses