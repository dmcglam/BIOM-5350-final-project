BIOM/CIS/MTR 5350 (2026) final project, Dalton McGlamery

## Question:

Two labs deleted both HP1α and HP1β in mouse embryonic stem cells (mESCs) and performed RNA-seq. This project re-analyzes both datasets with one identical DESeq2 pipeline and asks how similar the gene expression changes are.

## Display item of merit:

Made in Part 9 and Part 10 of `DM_Final_Project.ipynb`, plots are displayed in Cocalc once run (can be compared to final figure in the write up to confirm the code runs correctly:

- Plot 1: genes going up in the double knockout (DKO) in each dataset, with Fisher's exact test results.
- Plot 2: genes going down in the double knockout (DKO) in each dataset, with Fisher's exact test results.

## Data source

| Study | GEO | File used | Samples used |
|---|---|---|---|
| Ballmer et al. 2023, *Nucleic Acids Res* 51:117. doi:10.1093/nar/gkac1159 | [GSE201907](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE201907) | `GSE201907_Hp1ab_genes_readcounts.csv.gz` | 2 control (Hp1α/β F/F), 4 DKO (2 clones x 2 replicates) |
| Dong et al. 2023, *Stem Cell Reports*. doi:10.1016/j.stemcr.2023.08.004 | [GSE210606](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE210606) | `GSE210606_NK_vs_HT.deseq2.annot.txt.gz` | 3 wild type (NK), 3 HP1α/β DKO (HT) |

Both files are raw read count tables posted by the authors on GEO. The data is **not** in this repository. The code reads it directly from the course data folder on CoCalc:

```
~/P00_Final_Project_Data/
  GSE201907_Hp1ab_genes_readcounts.csv
  GSE210606_NK_vs_HT.deseq2.annot.txt
```

Before running the code, the two `.gz` files are downloaded from the GEO pages above, unzipped, and uploaded to `~/P00_Final_Project_Data`.

## How to run (on CoCalc)

All of the code is in one R notebook, **`DM_Final_project.ipynb`**, that runs from top to bottom.

1. Clone the repository into CoCalc home folder (in a CoCalc terminal):
   ```bash
   cd ~
   git clone <this repository's URL>
   ```
2. Open `DM_Final_Project.ipynb` from the repository folder (it uses the R kernel).
3. Choose **Kernel → Restart and Run All**. 

**Software Needed:** R with the packages **DESeq2** and **ggplot2** (both used in class and installed on CoCalc).

## The steps (sections of the notebook)

| Part # | What it does |
1. | Part 1 | Loads DESeq2 and ggplot2 |
2. | Part 2 | Reads the first dataset files |
3. | Part 3 | Reads the second dataset files |
4. | Part 4 | Save the cleaned up files from above | 
5. | Part 5 | Load the cleaned tables into variables | 
6. | Part 6 | DEseq setup |
7. | Part 7 | Run DEseq on the each dataset | 
8. | Part 8 | Merge the results together to compare | 
9. | Part 9 | Make UP DEG venn diagram |
10.  Part 10 | Make DOWN DEG venn diagram | 

## Repository organization

```
README.md                      this file
DM_Final_Project.ipynb   the whole analysis (R notebook), run top to bottom
```

## Main results

- 21 genes are up in both datasets (about 2 expected by chance, Fisher's p = 4.5e-17) and 31 are down in both (about 4 expected, p = 4.9e-20).

## Use of AI

This analysis was initially written by me, and then cleaned up/made prettier and added comments by Claude. More in-depth information about how this was implemented/validated can be found in the DM_final_project_implementation.md file in `~/P00_Final_Project` The cleaned up plots were then saved as files on Cocalc under `~/P00_Final_Project_Data/Plots/Claude_version`.
