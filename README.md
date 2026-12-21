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

```
pip install GEOparse pandas numpy scipy statsmodels scikit-learn matplotlib
python capstone_analysis.py
```

## Results

- Paired patients: 60
- Upregulated genes: 377
- Downregulated genes: 799
- Top up (log2FC): SPP1 (4.50), COL10A1 (3.80), HS6ST2 (3.43), SPINK1 (3.34), COL11A1 (3.32)
- Top down (log2FC): AGER (-4.40), GPM6A (-4.20), WIF1 (-3.77), FABP4 (-3.75), SLC6A4 (-3.59)

PCA showed largely separate tumour and normal groups, with some overlap (PC1 20.0%, PC
