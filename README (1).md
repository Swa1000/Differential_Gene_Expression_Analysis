
# Differential Gene Expression Analysis

## Project Overview
This project explores gene expression differences between male and female samples using the GEO dataset GSE41726.

The analysis uses Python to process microarray expression data, perform statistical testing, identify significant probes, and visualise expression patterns.

## Dataset Information
- GEO Accession: GSE41726
- Platform: GPL6480
- Technology: Agilent Whole Human Genome Microarray
- Total Samples: 134
- Male Samples: 69
- Female Samples: 65

## Tools and Libraries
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
1. Downloaded and loaded the GEO dataset.
2. Extracted gene expression values.
3. Retrieved sample metadata.
4. Classified samples by sex.
5. Performed Welch's t-test.
6. Applied Benjamini-Hochberg FDR correction.
7. Annotated probes using GPL6480 platform information.
8. Generated volcano plot and heatmap.

## Results
- Probes analysed: 41,000
- Significant probes (FDR < 0.05): 2,161
- Higher expression in male samples: 959
- Higher expression in female samples: 1,202

## Visualisations
### Volcano Plot
![Volcano Plot](volcano_plot.png)

### Gene Expression Heatmap
![Heatmap](differential_expression_heatmap.png)

## Limitations
This is an exploratory analysis. Differences in tissue and incidence-site composition may confound the comparison between male and female samples. Further analysis controlling for these variables is required before drawing biological conclusions.

## Conclusion
This project demonstrates a computational workflow for exploratory microarray gene expression analysis, statistical testing, probe annotation, and data visualisation.

## Author
Bioinformatics Student
