# Alzheimer’s vs Control Gene Expression Analysis (GSE33000)

## Overview
This project performs differential gene expression analysis on the GSE33000 dataset to identify genes associated with Alzheimer’s disease.

## Dataset
GSE33000 from NCBI GEO database.

## Workflow
1. Data download using GEOparse
2. Preprocessing and normalization
3. Differential expression analysis (t-test)
4. Multiple testing correction (FDR)
5. DEG identification
6. Visualization (PCA, volcano, heatmap)

## Tools
Python, pandas, numpy, scipy, statsmodels, seaborn, matplotlib, sklearn

## How to Run
Open analysis.ipynb in VS Code and run all cells.

## Output
- DEGs.csv
- Volcano plot
- PCA plot
- Heatmap
- Boxplot