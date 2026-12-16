Assignment 3: GWAS

#### Dataset Setup

Dataset Source:

• Paper: ["Genome-Wide Association Analyses Reveal the Genetic Basis of Symbiotic Nitrogen Fixation in African Soybean"](https://doi.org/10.1007/s00122-019-03499-7)\
• Data: [Figshare Dataset](https://figshare.com/projects/Genome-Wide_Association_Analyses_Reveal_the_Genetic_Basis_of_Symbiotic_Nitrogen_Fixation_in_African_Soybean/65885)

Download the genotype data: ["African_SNPs.hmp.text"](https://figshare.com/ndownloader/files/16115897) and the phenotype data: ["Phenotype_African.txt"](https://figshare.com/ndownloader/files/16115900). A subset of this data is already included in the repo as "example.hmp.txt" and "example_phenotypes.txt"

#### Tools and Environment Setup:

The first thing we need is R and Rstudio. R is the language we will work in, and Rstudio is the IDE we will use to write and interact with R. R can be downloaded [here](https://cloud.r-project.org/), Rstudio is available [here](https://posit.co/products/open-source/rstudio)

Once we have Rstudio open and working with R, we need to add a few more things. There are many packages available to supplement the capabilities of base R. The main one we need is "rMVP" which will run our GWAS. We also need "tidyverse" and "here" which will make our lives a little easier. Use the install.packages() function to install these dependencies into your environment. You can just uncomment them in chunk 0.

```{r install-dependencies}
install.packages(c("rMVP","tidyverse", "here"))
```

And load them into our R session with a library() command like this

```{r}
library(tidyverse)
library(here)
library(rMVP)
```

#### 1. Data Preprocessing:

Now that we have our R environment set up, we need to make sure our data is ready. Chunk 0 of our .rmd loads the packages we need, points R at our input files, and sets up directories for intermediate files and results. It also has some GWAS settings we can change, like our MAF and missing data cutoffs.\

##### Formatting genotype and phenotype files.

We should already have our genotype and phenotype files downloaded. Move them into the Inputs directory in the assignment3 repo and make sure the GENOTYPE_FILE and PHENOTYPE_FILE are pointed at the correct file names in chunk 0.

Next, we need to get the data ready for rMVP. The provided phenotype data will not immediately work with rMVP. It has a prefix in the first column which we need to remove. Chunk 1.1 replaces the "TGx " at the beginning of each sample in the phenotype file, and compares the new list to the genotype file to see if we have any mismatches. It saves our cleaned up data as a new file and sets that to a new variable PHENOTYPE_CLEAN.

#### 2. Data Input

##### MVP.data

Chunk 1.2 is the first time we actually use rMVP. MVP.data takes our input files and makes the intermediate files we will use later. It puts them in the outputs folder. Chunk 1.3 loads these into matrices that we will use as input for our QC chunk.

##### QC and Filtering

To QC our SNPs, we need to calculate our MAF and Missing rate. Chunk 2.1 does this for 5000 SNPs at a time and outputs a histogram for MAF. Unnecessary memory saving for this dataset maybe, but a good habit for big datasets.

Once MAF and Missing rate is calculated, chunk 2.2 filters out the SNPs with MAF lower than our MAF_MIN variable or with missing rate larger than our MISS_MAX variable. It prints how many SNPs we kept out of the total number.

##### Imputation

If we have missing data, chunk 2.3 uses MVP.data.impute to estimate likely values for missing data if possible. If we don't have any missing data this step is skipped.

##### Calculating Covariates

Before we can run our GWAS we need to calculate our covariates. Things like kinship and population structure will affect the results of our GWAS, so we need to account for them. Chunk 2.4 calculates principle components and kinship from the genotype data. Then, it compares principle components to look for population structure.

Now we are ready to run our models.

#### 3. Running GWAS Analysis:

##### rMVP overview

rMVP is a very capable package for doing a GWAS. Using it has 4 main steps: 1. Data Prep 2. Data Input 3. Run GWAS 4. Collect Output.

1\. At minimum, we need genotype and phenotype data. MVP.data() is used to prepare that data for MVP(). Covariates like population structure and kinship should also be included so that the model can account for these relationships. We use MVP.Data.PC to analyze principle components of the genotype data which is a good proxy to account for population structure. We use MVP.Data.Kin to calculate kinship using the genotype data.

2\. Once our data is prepared, MVP() still needs a way to read it. The easiest way to do that is make some more variables like this:

```{r assigning-variables}
# Use attach.mig.matrix for bigger datasets so we don't have to load the whole sataset into RAM at once
# Read the genotype matrix
genotype_gwas <- attach.big.matrix(paste0(GENO_PREFIX, ".geno.desc"))
# Read the PC matrix
pcs <- attach.big.matrix(paste0(GENO_PREFIX, ".pc.desc"))
# Read the kinship matrix
kinship <- attach.big.matrix(paste0(GENO_PREFIX, ".kin.desc"))


# Read the matching SNP map
snp_map_gwas <- read.table(paste0(GENO_PREFIX, ".geno.map"), header = TRUE)
# Read the matching phenotype table
phenotype_gwas <- read.table(paste0(GENO_PREFIX, ".phe"), header = TRUE)

```

3\. Now we can use the MVP() function to run our GWAS. In our .Rmd, chunk 3.1 loads all the data to use in MVP(). Chunk 3.2 runs MVP() for each trait.

Here is the recommended useage from rMVP github:

```{r}
MVP(
    phe=phenotype,          #NA is acceptable in phenotype
    geno=genotype,
    map=map,
    #K=Kinship,             #if you have pre-computed GRM, please keep there open, otherwise rMVP will compute it automatically
    #CV.GLM=Covariates,     #if you have environmental covariates, please keep all 'CV.*' open
    #CV.MLM=Covariates,
    #CV.FarmCPU=Covariates,
    nPC.GLM=5,              #if you have added PCs into covariates, please keep there closed
    nPC.MLM=3,              #if you don't want to add PCs as covariates, please comment out the parameter instead of setting it to 0.
    nPC.FarmCPU=3,
    maxLine=10000,          #smaller value would reduce the memory cost
    #ncpus=10,
    vc.method="BRENT",      #only works for MLM
    method.bin="static",    # "FaST-LMM", "static" (#only works for FarmCPU)
    threshold=0.05,
    method=c("GLM", "MLM", "FarmCPU"),
    file.output=c("pmap", "pmap.signal", "plot", "log")
```

The [CRAN documentation](https://cran.r-project.org/web/packages/rMVP/rMVP.pdf) is more updated and better fleshed out.

\
4. rMVP creates figures by default.

Chunk 4.1 lists all the outputs of our GWAS.

We can search the output folder for the figures we want like chunk 4.2:

```{r}
manhattan_files <- list.files(  # can replace "Manhattan" with other types of figures
  RESULTS_DIR,                  # folder to search
  pattern = "Manhattan.*\\.jpg$",  # can replace "Manhattan" with other types of figures
  full.names = TRUE             # return full paths
)
```

#### Expected Results:

##### Chunk 4.3 is our main result: Significant SNPs identified from the data

| snp | chr | position | traits | p_glm | p_mlm | p_farmcpu |
|----|----|----|----|----|----|----|
| 39775473 | 19 | 39775473 | NDW, NDW_RDW_ratio, NDW_SDW_ratio, NN, RDW, RDWi_RDWf, SDW, SDWi_SDWf, nNDW | 4.0267991570554945e-7 | 1.4191802503543535e-6 | 4.0267991570420875e-7 |
| 39775479 | 19 | 39775479 | NDW, NDW_RDW_ratio, NDW_SDW_ratio, NN, RDW, RDWi_RDWf, SDW, SDWi_SDWf, nNDW | 4.0267991570554945e-7 | 1.4191802503543535e-6 | 4.0267991570420875e-7 |
| 39775491 | 19 | 39775491 | NDW, NDW_RDW_ratio, NDW_SDW_ratio, NN, RDW, RDWi_RDWf, SDW, SDWi_SDWf, nNDW | 4.0267991570554945e-7 | 1.4191802503543535e-6 | 4.0267991570420875e-7 |
| 39776065 | 19 | 39776065 | NDW, NDW_RDW_ratio, NDW_SDW_ratio, NN, RDW, RDWi_RDWf, SDW, SDWi_SDWf, nNDW | 4.0267991570554945e-7 | 1.4191802503543535e-6 | 4.0267991570420875e-7 |
| 39937632 | 19 | 39937632 | NDW, NDW_RDW_ratio, NDW_SDW_ratio, NN, RDW, RDWi_RDWf, SDW, SDWi_SDWf, nNDW | 4.0267991570554945e-7 | 1.4191802503543535e-6 | 4.0267991570420875e-7 |
| 39937682 | 19 | 39937682 | NDW, NDW_RDW_ratio, NDW_SDW_ratio, NN, RDW, RDWi_RDWf, SDW, SDWi_SDWf, nNDW | 4.0267991570554945e-7 | 1.4191802503543535e-6 | 4.0267991570420875e-7 |
| 39939291 | 19 | 39939291 | NDW, NDW_RDW_ratio, NDW_SDW_ratio, NN, RDW, RDWi_RDWf, SDW, SDWi_SDWf, nNDW | 4.0267991570554945e-7 | 1.4191802503543535e-6 | 4.0267991570420875e-7 |
| 39939106 | 19 | 39939106 | NDW, NDW_RDW_ratio, NDW_SDW_ratio, NN, RDW, RDWi_RDWf, SDW, SDWi_SDWf, nNDW | 8.94105876237538e-7 | 2.7064924762306357e-6 | 8.941058762344732e-7 |

##### Chunk 4.2 makes Manhattan and QQ plots

###### Example Manhattan Plots

Each point is an SNP, with genomic position on the x-axis and −log10(p) on the y-axis, so smaller p-values sit higher. The dotted line on the Manhattan plots represents the significance threshold. Points above the dotted line are significant SNPs. Peaks of multiple neighboring SNPs are more convincing than single SNPs.

![](images/clipboard-2981078299.png)

###### Example QQ Plots

QQ plots help us understand the accuracy of our models, assuming normal distribution. A perfect prediction is a straight diagonal line. We are looking for unexpected variation, so we are not looking for perfect prediction, we are looking for mostly good prediction with a lift at the top end. The lifted points at the end mean we have some SNPs to be interested in! We can also see if we're missing covariates on a QQ plot. Missing covariates cause early lifting instead of a clear right skew. Comparing between GLM and MLM QQ plots shows us how much accounting for kinship corrects as opposed to assuming random interaction.

![](images/clipboard-404108247.png)\
\

#### How to link significant loci to candidate genes based on provided literature or annotations

First we need something to reference, either literature or annotations. Annotation files in .gff3 format are easy to use. We can extract the gene names and their start and stop positions. Then we compare that list to our significant SNPs. Are any of our SNPs within or near genes? If so, those genes are now genes of interest! The last code chunk is an example of how one might go about this.
