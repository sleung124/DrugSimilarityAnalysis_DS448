# README

This project explores similarity between ranked drug-signature lists from multiple GSE datasets.

The main analysis lives in [bin/rbo.rmd](bin/rbo.rmd), where the workflow introduces:
- Preparing ranked drug lists from each dataset,
- Why correlation is limited for non-numeric ranked names,
- How to use finite Rank-Biased Overlap (RBO) to compare ranked lists.

## Project structure

```text
correlationStudy.Rproj
README.md
bin/
	worksheet.rmd
data/
	gse1560.csv
	gse19286.csv
	gse28829.csv
	gse363.csv
	gse41571.csv
	gse43292.csv
```

## Requirements

- R (recommended: 4.2+)
- R packages used in the worksheet:
	- `here`
	- `tidyverse`
	- `ggplot2`

The worksheet auto-installs missing packages.

## How to run

1. Open `correlationStudy.Rproj` in RStudio (or open this folder in VS Code with R support).
2. Open [bin/worksheet.rmd](bin/worksheet.rmd).
3. Run chunks interactively, or knit the document to HTML.

## Current workflow in worksheet

1. Load GSE datasets from `data/`.
2. Build ranked identifiers (`Drug.Name_Cell.Line`) for list comparison.
3. Demonstrate correlation on dummy numeric gene expression vectors.
4. Explain why correlation is not ideal for ranked drug-name lists.
5. Compute finite RBO for ranked list similarity:

$$
	ext{RBO}=(1-p)\sum_{d=1}^{k} p^{d-1}A_d
$$

Where:
- $p$ controls top-weighting (higher $p$ looks deeper into the list),
- $d$ is depth,
- $k$ is maximum depth considered,
- $A_d$ is overlap proportion at depth $d$.

## Notes

- In the current finite RBO implementation, duplicated entries are removed before scoring (first occurrence is kept).
- The current worksheet computes example results for `gse1560` vs `gse363`; extending to all pairwise dataset combinations is the next step.

## TODO

- [ ] Compute pairwise RBO across all GSE datasets in `data/`.
- [ ] Summarize results in a matrix/table.
- [ ] Visualize similarities with a heatmap and rank the most similar pairs.
