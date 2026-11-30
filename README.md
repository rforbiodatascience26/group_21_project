# group_21_project

## Project overview 
This project aims to analyse mass-spectrometry proteomic data from breast cancer patients alongside clinical metadata, using the PAM50 gene signature as a reference for breast cancer-associated proteins. 
The main goal is to explore protein expression across different subtypes of breast cancer. 
Is proteomics better than PAM50 at clustering cancer? Do the protein expression profiles associated with breast cancer subtypes correspond to those expected by the PAM50 signature?

## Project Contributors
Student ID:  s264037 - GitHub Username:  EmilSommerBennetzen2\
Student ID:  s206178 - GitHub Username:  BerB\
Student ID:  s261697 - GitHub Username:  mahuizg\
Student ID:  s261782 - GitHub Username:  mathilde-picard\
Student ID:  s264038 - GitHub Username:  tokiboggle

## Packages 
To reproduce this analysis, you need the following R packages:
- tidyverse
- broom
- patchwork
- factoextra

## Data source
Data is automatically retrieved when 01_load.qmd is run and retrieved from Kaggle (https://www.kaggle.com/datasets/piotrgrabo/breastcancerproteomes/)
It contains 3 files:
- "77_cancer_proteomes_CPTAC_itraq.csv": quantitative measurement of protein expression across patients 
- "clinical_data_breast_cancer.csv": clinical metadata for each patient
- "PAM50_proteins.csv": reference list of proteins associated with the PAM50 breast cancer signature 
The cleaned and tidied data can be found in the 02_clean.qmd file.

## Repository structure 
Run the quarto documents in this order:
- '01_load.qmd' = Loads the raw data from Kaggle
- '02_clean.qmd' = clean and tidy the raw data before further analysis 
- '03_augment.qmd' = create the breast cancer subtypes for controls  
- '04_describe.qmd' = describe the two datasets and their protein expression
- '05_analysis.qmd' = carries out a Principal Component Analysis (PCA), K-Means clustering for subtypes(with and without the PAM50 proteins), and computes the discriminant analysis for each subset. 

## Project Ouputs 
- 'R/' = contains all Quarto analysis scripts
- 'results/' = contains all html reports and key figures 
- 'doc/' = contains the final presentation file 
The '.gitignore' contains the 'data' which should not be uploaded to GitHub.

## Associated reference 
Mertins, P., Mani, D., Ruggles, K. et al. "Proteogenomics connects somatic mutations to signalling in breast cancer. Nature 534, 55–62 (2016)"
https://doi.org/10.1038/nature18003

## AI declaration 
We used Claude (Opus 5.5) and Perplexity. Claude was used for initial brainstorming to explore topics before searching for a dataset; identifying and understanding errors encountered throughout the development of our code (without generating code); and conceptual understanding for the interpretation of the analysis (though it is important to mention that every claim the AI made was fact-checked by us afterwards independently and with Perplexity); writing the script for the slides, given that this was not a topic covered in class. Perplexity was used to further understand and interpret the results in the analysis with reliable sources; as mentioned earlier, Perplexity was also used for us to find reliable sources to fact-check any information suggested by Claude. 
The use of AI influenced our navigation through unfamiliar concepts and allowed us to resolve technical difficulties more efficiently, as well as to communicate our findings with the right words. They supported our learning process and allowed us to explore aspects of the analysis beyond what we were taught in class. Nevertheless, the interpretation of the results, the validation of the methods, and all final decisions regarding the project’s content and conclusions remained our responsibility. 


