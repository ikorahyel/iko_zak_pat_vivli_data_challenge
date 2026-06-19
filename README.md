# Antimicrobial Resistance in Nigeria: A Longitudinal Analysis (2013–2024)

This repository contains the analytical R code used to generate the results 
reported in:

**Antimicrobial Resistance in Nigeria: A Longitudinal Analysis of Resistance 
Trends, Multi-Drug Resistance Emergence, and Implications for Nigeria's 
National Action Plan on Antimicrobial Resistance**

Submitted as part of the 2026 Vivli AMR Surveillance Data Challenge 
(AMR Register Data Request ID: 00013301).

## Authors

- Iko Musa¹'² — Department of Community Medicine, University of Jos; Department of Epidemiology, MSF, WaCA
- Zakka Musa³ — Department of Community Medicine, Federal University of Health Sciences Azare
- Patience Ungut Kanhu⁴ — Department of Paediatrics, Jos University Teaching Hospital

**Corresponding author:** Iko Musa (2021pgcs0002@unijos.edu.ng, ORCID: 0000-0002-0476-7458)

## Study Summary

This study characterised longitudinal AMR trends and multi-drug resistance 
(MDR) emergence among four priority pathogens — *Escherichia coli*, 
*Klebsiella pneumoniae*, *Pseudomonas aeruginosa*, and *Staphylococcus aureus* 
— in Nigerian clinical isolates between 2013 and 2024, and assessed the 
extent to which Nigeria's National Action Plan on Antimicrobial Resistance 
(NAP-AMR 1.0, 2017–2022) was associated with measurable shifts in resistance 
trajectories.

Three analytical approaches were applied:
1. **MDR/XDR/PDR classification** (Magiorakos et al., 2012) and logistic regression for temporal trend analysis
2. **Generalised additive models (GAMs)** with Metropolis-Hastings posterior draws for change-point detection in resistance growth rate dynamics
3. **Interrupted time series (ITS) analysis** (phase-out gap design, Bernal et al., 2017) to evaluate the impact of NAP-AMR 1.0

## Data Source

Data were obtained from the Pfizer ATLAS Antibiotics dataset, accessed through 
the Vivli AMR Register.

- **Dataset Identifier:** ATLAS_Antibiotics
- **DOI:** https://doi.org/10.25934/PR00007930
- **AMR ID:** 00013301

The dataset is proprietary and held under licence by Pfizer Inc.; it is 
**not included in this repository**. Researchers wishing to access the data 
may submit a formal request through the [Vivli AMR Register](https://amr.vivli.org).

> This publication is based on research using data from Pfizer, obtained 
> through https://amr.vivli.org

## Repository Structure

```
.
├── Nigeria_AMR_Analysis.qmd   # Full analysis source (prose + executable R code)
├── Nigeria_AMR_Analysis.html  # Rendered, self-contained output (all tables/figures embedded)
├── README.md                  # This file
└── session_info.txt           # R session info (generated on render)
```

Running the document will create two additional local folders (not tracked in 
this repository, as they contain isolate-level outputs):
```
├── data/      # Cleaned/derived datasets (.rds)
└── outputs/   # Tables (.docx) and figures (.tiff)
```

## Requirements

- **R version:** 4.5.2 or later
- **Quarto:** 1.4 or later (<https://quarto.org/docs/get-started/>)
- **Packages:** Managed automatically via `pacman::p_load()` at the top of 
  the document. Required packages: `tidyverse`, `rio`, `scales`, `patchwork`, 
  `ggtext`, `mgcv`, `lmtest`, `broom`, `gtsummary`, `flextable`

## How to Run

1. Obtain the granted ATLAS_Antibiotics dataset via the Vivli AMR Register 
   (see Data Source above) and save it as `atlas_vivli_2004_2024.csv` in 
   the same folder as `Nigeria_AMR_Analysis.qmd`. This is the **global** 
   dataset (all countries, 2004–2024) as granted by Vivli — the document 
   filters it to the Nigeria subset internally, so no pre-filtering is 
   required.
2. Open `Nigeria_AMR_Analysis.qmd` in RStudio, Positron, or any Quarto-aware 
   editor.
3. Click **Render** (or run `quarto render Nigeria_AMR_Analysis.qmd` from 
   the command line). Required packages will install automatically if not 
   already present.
4. A self-contained `Nigeria_AMR_Analysis.html` will be produced, with all 
   tables and figures embedded directly in the file (`embed-resources: true`) 
   — no external dependencies needed to view it. Tables (`.docx`) and 
   figures (`.tiff`) will also be saved to the `outputs/` folder; derived 
   datasets and model objects will be saved to the `data/` folder.

## Methodology Notes

- **Surveillance gap:** No Nigerian ATLAS isolates were recorded for 
  2015–2017, coinciding with the NAP-AMR 1.0 implementation window. This 
  gap is incorporated explicitly into the ITS design.
- **GAM specification:** Binomial family, logit link, `k = 3` (reduced 
  from `k = 5` used in prior European analyses, to prevent overfitting 
  given nine annual data points). Sensitivity analyses at `k = 4` confirmed 
  robustness of the main findings.
- **ITS design:** Phase-out gap design (pre-period 2013–2014; gap 
  2015–2017; post-period 2018–2024), Model b (slope change only), 
  quasi-binomial GLM.

## Citation

If you use this code, please cite the associated manuscript (citation to 
be added upon publication) and acknowledge the data source as specified 
above.

## License

MIT License — see [LICENSE](LICENSE) for details.

## Acknowledgements

This publication is based on research using data from Pfizer, obtained 
through https://amr.vivli.org. The authors thank Vivli for facilitating 
access to the ATLAS Antibiotics dataset through the AMR Register.
