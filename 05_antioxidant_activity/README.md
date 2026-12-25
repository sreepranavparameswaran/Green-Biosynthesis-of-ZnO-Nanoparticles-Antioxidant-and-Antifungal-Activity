# Antioxidant Activity of CA26-Derived ZnO Nanoparticles

This directory contains the documented antioxidant-assay workflow and reported results for zinc oxide nanoparticles (ZnO NPs) biosynthesized using *Candida albicans* CA26.

## Study scope

The antioxidant capacity was evaluated using five in-vitro radical-scavenging assays:

1. DPPH radical scavenging
2. ABTS radical scavenging
3. Nitric oxide (NO) radical scavenging
4. Hydroxyl radical scavenging
5. Superoxide radical scavenging

Ascorbic acid and butylated hydroxytoluene (BHT) were used as reference antioxidants, depending on the assay.

## Directory guide

```text
antioxidant_activity/
├── README.md
├── METHODS.md
├── RESULTS.md
├── STATISTICAL_ANALYSIS.md
├── data/
│   └── antioxidant_ic50_summary.csv
├── results/
│   └── README.md
├── figures/
│   └── README.md
└── scripts/
    └── README.md
```

## Key reported findings

- ZnO NPs showed measurable scavenging activity in all five assays.
- Their IC₅₀ values were higher than those of the corresponding standard antioxidants, indicating lower antioxidant potency under the tested conditions.
- All five comparisons were reported as statistically significant at *p* < 0.001.
- Cohen's *d* was reported to exceed 17 for every comparison.

The numerical summary in `data/antioxidant_ic50_summary.csv` reproduces the values reported in Table 2 of the article. It is a summary table, not raw replicate-level data.

## Important data-handling note

The article reports triplicate measurements as mean ± SD but does not provide the three individual replicate values in the supplied material. Do not reconstruct or fabricate replicate-level observations from the means and standard deviations. Exact t statistics, degrees of freedom, confidence intervals, and recalculated effect sizes should only be added when the original replicate data or the complete Supplementary Table 2 is available.

## Primary source

Selokar, Y. N., Sree Pranav, P., & Thakare, R. U. (2025). *Green Synthesis of ZnO Nanoparticles Using Candida albicans CA26: Antioxidant and Antifungal Activity against Nannizzia incurvata*. **BioNanoScience, 15**, 596. https://doi.org/10.1007/s12668-025-02247-0
