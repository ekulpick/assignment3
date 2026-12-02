# assignment3
Github repo for BVG7003 assignment 3

## Assignment 3: GWAS
### Dataset Source:
• Paper: ["Genome-Wide Association Analyses Reveal the Genetic Basis of Symbiotic Nitrogen Fixation in African Soybean"](https://doi.org/10.1007/s00122-019-03499-7)
• Data: [Figshare Dataset](https://figshare.com/projects/Genome-Wide_Association_Analyses_Reveal_the_Genetic_Basis_of_Symbiotic_Nitrogen_Fixation_in_African_Soybean/65885)

### Objective:
Students will create a comprehensive, step-by-step walkthrough for conducting a
GWAS analysis using the provided test data. This walkthrough must be hosted on a
GitHub repository, documenting the entire process from installing tools to
interpreting results.
### Instructions:
#### 1. Dataset Setup:
o Access the data:  
▪ Figshare Project.  
o Download genotype data and phenotype data.  
o Include a small subset of the dataset as "test data" (e.g., one specific phenotype, or data for a one specific chromosome).  
#### 2. Tools and Environment Setup:
o Document the installation process for the following:  
▪ R and RStudio.  
▪ The rMVP package for GWAS analysis.  
▪ Additional dependencies (e.g., ggplot2, data.table, dplyr).  
#### 3. Data Preprocessing:
o Guide users through:  
▪ Formatting genotype and phenotype files.  
▪ Quality control (filter SNPs with MAF < 0.05, handle missing data).  
▪ Generating covariates (e.g., PCA for population structure or a kinship matrix).  
#### 4. Running GWAS Analysis:  
o Document the step-by-step process using the rMVP package:  
▪ Loading genotype and phenotype data into rMVP.  
▪ Incorporating covariates if needed (e.g., PCA results or kinship matrix).  
#### 5. Expected Results:  
o Provide example outputs:  
▪ Manhattan and QQ plots using test data.  
▪ Significant SNPs identified in the analysis.  
#### 6. Interpretation of Results:  
o Describe:  
▪ How to identify significant SNPs from Manhattan plots.  
▪ Insights from QQ plots (e.g., inflation or correction of p-values).  
▪ How to link significant loci to candidate genes based on provided literature or annotations (bonus).  
#### 7. GitHub Repository Setup:  
o Include the following in the repository:  
▪ README.md:  
▪ Overview of the project.  
▪ Step-by-step instructions for replicating the analysis.  
▪ Scripts: R scripts for preprocessing, running GWAS, and visualization.  
▪ Test Data: A small subset of the dataset for users to test the workflow.  
▪ Results: Include expected output files, such as Manhattan and QQ plots, for reference.  
### Deliverables:  
#### 1. GitHub Repository Link:  
o Provide a public repository containing all required files.  
o This should include complete, step-by-step instructions.  
## Evaluation Criteria:
### Component Marks Description.  
### Dataset Setup 10
Properly downloading and preparing the dataset, including test data.  
### Tools Installation 10
Clear documentation of environment setup and dependencies.  
### Data Preprocessing 20
Correct formatting, quality control, and generation of covariates.  
### GWAS Analysis Execution 20
Accurate and detailed documentation of rMVP usage, including loading data and running models.  
### Visualization and Results 20
Generation of clear Manhattan and QQ plots, with proper interpretation of results.  
### GitHub Repository 20
Well-organized repository with README, scripts, test data, and expected outputs.  
### Total 100

## Submission:
• Deadline: December 16th 2026  
• Submission Method: Submit the GitHub repository link via Brio.  
