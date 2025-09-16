This script trains a Random Survival Forest (RSF) model on a broader head and neck cancer dataset (TCGA-HNSCC) and validates performance on a subsite-specific laryngeal squamous cell carcinoma (LSCC) cohort.

**For demonstration purposes only. Dataset files are excluded**

The goal is to evaluate whether a survival model trained on a large, heterogeneous cancer dataset can generalize to a more focused cancer subtype.  

## Packages
- pandas
- numpy
- matplotlib
- sksurv
- lifelines

## Features
- Preprocessing: handles missing values, enforces correct data types
- Model training: RSF trained on TCGA-HNSCC dataset
- Validation: Model evaluated on LSCC cohort using C-index
- Permutation feature importance: Estimates each feature’s contribution to predictive performance using C-index decrease values to calculate percent contribution
- Risk stratification: Patients are split into high vs. low risk groups based on median RSF risk scores
- Kaplan-Meier plots: Survival curves shown for RSF risk groups and individual features (binary, continuous [optimal cutoff], and ordinal [median split])

## Outputs
- Prints number of pts dropped from each cohort after preprocessing
- C-index metrics for training and validation cohorts
- Permutation feature importance bar plot, C-index decrease values and percent contribution
- Risk tables including RSF risk scores and high/low risk assignment
- Kaplan-Meier survival plots by RSF risk and by individual features
- Scatter plots showing each individual's feature value in relation to RSF predicted risk

