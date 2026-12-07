# SWYNEX – Breast Cancer Gene Expression Analysis

## Project Overview
This project focuses on data cleaning, preprocessing, visualization, and interpretation of breast cancer gene expression data using Python.

The analysis uses the GSE2034 dataset from the NCBI Gene Expression Omnibus (GEO).

## Dataset Information
- **Dataset ID:** GSE2034
- **Organism:** Homo sapiens
- **Platform:** Affymetrix Human Genome U133A
- **Samples:** 286
- **Probes:** 22,283

## Project Objectives
- Explore and understand gene expression data.
- Perform data cleaning and preprocessing.
- Visualize gene expression distributions.
- Identify variations and potential outliers.
- Interpret visualization results scientifically.

## Tools and Technologies
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib

## Visualizations

### 1. Histogram
Shows the distribution of gene expression measurements.

![Histogram](SWYNEX_Histogram.png)

### 2. Box Plot
Displays expression variability and potential outliers across the first ten samples.

![Box Plot](SWYNEX_Boxplot.png)

### 3. Bar Chart
Compares average gene expression values across the first ten samples.

![Bar Chart](SWYNEX_BarChart.png)

## Key Observations
- Gene expression measurements show a right-skewed distribution.
- Multiple potential outliers are visible.
- Average expression values vary across the selected samples.

## Limitations
These visualizations are descriptive. They do not establish causal relationships, statistical significance, or individual patient relapse predictions.

## Repository Contents
- Data cleaning notebook
- Visualization notebook
- Three visualization images
- Compressed cleaned dataset

## Conclusion
This project demonstrates the application of Python-based data analysis and visualization techniques to a breast cancer gene expression dataset.

## Dataset Source
NCBI GEO: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE2034
