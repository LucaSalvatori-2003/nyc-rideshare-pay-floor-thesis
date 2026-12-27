# The Effect of Ride-Sharing Minimum Pay on Drivers' Pay: Evidence From Uber and Lyft

**Luca Salvatori** (Columbia University)
Advisors: Donald R. Davis, Cindy Linxi Zeng · Columbia Economics Honors Thesis, December 2026

**[📄 Read the full paper (PDF)](./LucaSalvatori_FinalPaper.pdf)**

## Key Findings

- Pooled pay-floor pass-through is **0.99 for Lyft** and **1.17 for Uber** — a 1% increase in the mandated floor raises driver pay by approximately 1%.
- **Lyft's** gains are concentrated at the floor: floor-bound trips rise to meet it, while above-floor pay is largely unchanged (beyond-compliance pay of $0.23/trip is not statistically significant).
- **Uber's** above-floor pay also rises with the floor: compliance alone cannot explain ~16% of trips paid 7.5–25% above the old floor, with $0.60/trip in beyond-compliance pay significant at the 95% level.
- No statistically significant evidence of platforms offsetting the gains through lower pay elsewhere in the distribution, up to the 90th percentile.

## Abstract

New York City's pay-floor sets a minimum per-trip pay for Uber and Lyft drivers, calibrated to approximate the municipal minimum wage after drivers' expenses. This paper estimates the extent to which four annual inflationary floor increases between 2022 and 2025 reached per-trip driver pay, employing a regression discontinuity design in time around each change and placebo-based inference on TLC trip records. Pooled pass-through is 0.99 for Lyft and 1.17 for Uber, implying that a 1% increase in the mandated floor increases driver pay by approximately 1%. Where the gains accrue varies between platforms. On Lyft, the gains go to trips at the floor: floor-bound trips are raised to the new floor while above-floor pay remains unchanged, a result corroborated by a supplementary speed-bin design, and pay beyond what compliance with the new floor alone would predict is small ($0.23 per trip, 31% of the pay rise) and not significant. On Uber, above-floor pay also rises with the floor: compliance alone cannot explain about 16% of trips paid 7.5%-25% above the old floor (against less than 1% for Lyft), and pay beyond compliance is $0.60 per trip, 58% of the pay rise and significant at the 95% level. The Uber above-floor shift persists with the exclusion of any single event. I find no statistically significant evidence of reductions in normalized trip pay up to the 90th percentile.

## Data

NYC TLC High-Volume For-Hire Vehicle (HVFHV) trip records, 2022–2025 (782 million trips after sample restrictions).

## Code

The three notebooks behind the analysis, run in order:

1. **`01_build_aggregates.ipynb`** — downloads the raw TLC HVFHV trip files and builds the aggregated tables the analysis reads (the only notebook that touches raw data).
2. **`02_analysis_main.ipynb`** — the main analysis and all headline results, with the outlier-day exclusion rule applied.
3. **`02_analysis_alldays_robustness.ipynb`** — the same analysis re-run keeping every day (no outlier exclusion), as a robustness check (Appendix A2 of the paper).
