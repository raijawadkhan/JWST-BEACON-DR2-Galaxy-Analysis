# Statistical Results

All values in `statistical_results.csv` were calculated from the analysed catalogue (164 candidates, 23 fields).

## Summary

| Quantity | All (164) | F090W group (150) | F115W group (14) |
|---|---|---|---|
| Median zbest | 7.56 | 7.47 | 10.14 |
| Median M_UV | -19.51 | -19.50 | -19.65 |
| Median z84 - z16 | 0.68 | 0.60 | 1.30 |

- **Redshift vs M_UV (all):** Pearson r = -0.14 (p = 0.080); Spearman rho = -0.12 (p = 0.11). No significant correlation at the 0.05 level.
- **Without magnified objects (157):** Pearson r = -0.13 (p = 0.12); the conclusion is unchanged.
- **F090W group alone:** Pearson p = 0.007 but Spearman p = 0.084, so the trend is not robust.
- **Group comparison (Mann-Whitney):** M_UV distributions show no significant difference (p = 0.99). The redshift difference (p < 0.001) is expected from the dropout selection.

## Caveats

- These are photometric candidates, not spectroscopically confirmed galaxies.
- 4 candidates have zbest < 7 (minimum 6.82).
- `mF200W` equals 99 for 95 objects and is missing for 1. The value 99 is treated as a placeholder, not a measured magnitude.
- The dropout group labels are taken from the `dropout_type` column of the analysed catalogue.
- Selection effects and survey depth are not corrected for.
