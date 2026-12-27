# Differential_Gene_Expression_Analysis
 Exploratory differential gene expression analysis using GEO microarray data and Python.
# Differential Gene Expression Analysis (Male vs Female)

## Project Overview
This project performs an exploratory differential gene expression analysis using publicly available gene expression data from the NCBI Gene Expression Omnibus (GEO).

The objective is to compare gene expression patterns between male and female samples using Python and identify probes showing statistically significant differences.

## Dataset Information
- **GEO Accession:** [GSE41726](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE41726)
- **Platform:** GPL6480
- **Technology:** Agilent Whole Human Genome Microarray
- **Total Samples:** 134
- **Male Samples:** 69
- **Female Samples:** 65

## Tools and Technologies
- Python
- Google Colab
- GEOparse
- Pandas
- NumPy
- SciPy
- Statsmodels
- Matplotlib
- Seaborn

## Methodology
1. Retrieved gene expression data from GEO.
2. Extracted sample metadata and classified samples by sex.
3. Processed and cleaned the expression matrix.
4. Calculated mean expression values for male and female groups.
5. Performed Welch's independent two-sample t-test.
6. Applied Benjamini-Hochberg False Discovery Rate (FDR) correction.
7. Annotated probes using the GPL6480 platform annotation.
8. Visualized the results using volcano plots and heatmaps.

## Key Results
- **Total probes analysed:** 41,000
- **Probes with adjusted p-value below 0.05:** 2,161
- **Probes with higher mean expression in males:** 959
- **Probes with higher mean expression in females:** 1,202

These results represent exploratory probe-level differences and should not be interpreted as validated biological findings.

## Visualizations

### Volcano Plot
![Volcano Plot](volcano_plot.png)

### Differential Expression Heatmap
![Heatmap](differential_expression_heatmap.png)

## Repository Contents
- `Differential_Gene_Expression_Analysis.ipynb` – Google Colab analysis notebook
- `annotated_differential_expression_results.csv` – Annotated statistical results
- `clean_differential_expression_results.csv` – Clean differential expression results
- `sample_sex_metadata.csv` – Sample metadata and sex labels
- `volcano_plot.png` – Volcano plot
- `differential
