# Independent Analysis of High-Redshift Galaxy Candidates Using JWST BEACON DR2

## Overview

An independent, exploratory analysis of the public BEACON DR2 high-redshift candidate catalogue: 164 photometric galaxy candidates in 23 fields. This project is not affiliated with the BEACON team.

## Objectives

- Describe the distributions of photometric redshift and UV absolute magnitude (M_UV).
- Compare the F090W and F115W dropout groups.
- Test for a relation between redshift and M_UV, including its sensitivity to magnified objects.

## Data source

BEACON High-Level Science Products (JWST PID 3990), MAST/STScI: https://doi.org/10.17909/f2rf-hc66 (licensed CC BY 4.0).

- [Raw data provenance](data/raw/README.md)
- [Analysed catalogue](data/processed/BEACON_DR2_Analysed_Catalogue.csv)

## Methodology

1. Data quality checks on the catalogue.
2. Histograms of redshift and M_UV.
3. Comparison of dropout groups (Mann-Whitney test).
4. Pearson and Spearman correlations between redshift and M_UV.
5. Repeat of the correlation test using only objects with magnification equal to 1.
6. Redshift uncertainty measured as the interval width z84 - z16.

## Tools

Python (NumPy, pandas, Matplotlib, Astropy, SciPy) in Google Colab.

## Key findings

| Quantity | All (164) | F090W group (150) | F115W group (14) |
|---|---|---|---|
| Median redshift | 7.56 | 7.47 | 10.14 |
| Median M_UV | -19.51 | -19.50 | -19.65 |
| Median z84 - z16 | 0.68 | 0.60 | 1.30 |

- No significant correlation between redshift and M_UV in the full sample (Pearson r = -0.14, p = 0.080; Spearman rho = -0.12, p = 0.11).
- Restricting to the 157 objects with magnification equal to 1 does not change this conclusion.
- Within the F090W group, the Pearson test is significant (p = 0.007) but the Spearman test is not (p = 0.084), so the trend is not robust.
- The M_UV distributions of the two dropout groups show no significant difference (p = 0.99).

Details: [results](results/README.md) and [statistical_results.csv](results/statistical_results.csv).

## Figures

![Redshift distribution](figures/redshift_distribution.png)
![UV luminosity distribution](figures/uv_luminosity_distribution.png)
![Redshift vs UV magnitude](figures/redshift_vs_uv_magnitude.png)
![Dropout comparison](figures/dropout_comparison.png)
![Redshift uncertainty](figures/redshift_uncertainty.png)
![Gravitational magnification](figures/gravitational_magnification.png)

## Limitations

- The objects are photometric candidates, not spectroscopically confirmed galaxies.
- Selection effects and survey depth are not corrected for, so these distributions are not luminosity functions.
- UV magnitude alone does not establish a galaxy's contribution to reionization.
- The F115W group is small (14 objects).
- 4 candidates have a best-fit redshift below 7.
- The analysis code is not included in this repository.

## Repository structure

```text
├── README.md
├── requirements.txt
├── data/
│   ├── raw/README.md
│   └── processed/BEACON_DR2_Analysed_Catalogue.csv
├── docs/BEACON_DR2_Independent_Report.pdf
├── figures/
├── results/
│   ├── README.md
│   └── statistical_results.csv
└── references/references.md
```

## Report

[Full report (PDF)](docs/BEACON_DR2_Independent_Report.pdf)

## References

See [references.md](references/references.md): Morishita et al. (2025), Zhang et al. (2026), Kreilgaard et al. (2026).
