# Gene expression in lung cancer of non-smoking women (GSE19804)

## Biological question
Which genes differ in expression between lung tumour tissue and paired adjacent normal tissue in non-smoking female patients in Taiwan?

## Data
GEO accession GSE19804 (Lu et al., 2010). Affymetrix HG-U133 Plus 2.0 (GPL570), 60 tumour and 60 paired normal samples.

## Methods
- Checked expression distributions and sample clustering (PCA).
- Paired t-test per probe on log2 expression.
- Benjamini-Hochberg correction for multiple testing across all probes.
- Significant: FDR < 0.05 and absolute log2 fold change of at least 1.
- One probe per gene (highest mean expression) for the gene list.

## How to run
`pip install GEOparse pandas numpy scipy statsmodels scikit-learn matplotlib`
`python capstone_analysis.py`

## Results
- Upregulated genes: [number]
- Downregulated genes: [number]
- Top genes: [names]
- PCA: [do tumour and normal separate? any outliers?]

![PCA](pca.png)
![Volcano](volcano.png)

## Interpretation
[3-5 sentences in your own words: what the top genes are known to do, and how that might relate to cancer. Write "is associated with", not "causes".]

## Limitations and confounders
- Bulk tissue: differences may reflect a change in cell types (immune, stromal, epithelial), not regulation within a cell.
- "Normal" tissue is next to the tumour and may not be truly healthy.
- Pairing controls for patient-level factors such as age and genetics, but not for differences between the two tissue samples.
- Batch effects and sample handling were not examined or corrected.
- Tumour stage and subtype may add variation that this analysis does not model.
- Only non-smoking women from Taiwan, so results may not apply to other groups.
- Non-smoking does not rule out second-hand smoke or air pollution.
- mRNA level does not equal protein level, and there is no independent validation.
