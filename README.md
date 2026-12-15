Assignment 3: GWAS

#### 1. Dataset Setup

Dataset Source: • Paper: "Genome-Wide Association Analyses Reveal the Genetic Basis of Symbiotic Nitrogen Fixation in African Soybean"\
• Data: Figshare Dataset

Download the genotype data: "African_SNPs.hmp.text" and the phenotype data: "Phenotype_African.txt". A subset of this data is already included in the repo as "example.hmp.txt" and "example_phenotypes.txt"

#### 2. Tools and Environment Setup:

The first thing we need is R and Rstudio. R is the language we will work in, and Rstudio is the IDE we will use to write and interact with R. R can be downloaded [here](https://cloud.r-project.org/), Rstudio is available [here](https://posit.co/products/open-source/rstudio)

Once we have Rstudio open and working with R, we need to add a few more things. There are many packages available to supplement the capabilities of base R. The main one we need is rMVP which will run our GWAS. We also need tidyverse, here, and parallel, which will make our lives a little easier. Use the install.packages() function to install these dependencies into your environment.

```{r install-dependencies}
install.packages(c("rMVP","tidyverse", "here"))
```

And load them into our R session with a library() command like this

```{r}
library(tidyverse)
library(here)
library(rMVP)
```

\#### 3. Data Preprocessing:

Now that we have our R environment set up, we need to make sure our data is ready. The first chunk of our .rmd loads the packages we need, points R at our input files, and sets up directories for intermediate files and results. It also has some GWAS settings we can change, like our MAF and missing data cutoffs.\
▪ Formatting genotype and phenotype files.

Once we\
▪ Quality control (filter SNPs with MAF \< 0.05, handle missing data).\
▪ Generating covariates (e.g., PCA for population structure or a kinship matrix).
