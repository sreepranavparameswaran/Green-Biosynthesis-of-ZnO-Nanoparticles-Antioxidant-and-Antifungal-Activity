# Methods: Antioxidant Assays

## 1. Assay panel

The antioxidant activity of biosynthesized zinc oxide nanoparticles (ZnO NPs) was assessed using five in-vitro radical-scavenging assays:

- 2,2-diphenyl-1-picrylhydrazyl (DPPH) radical scavenging
- 2,2′-azino-bis-(3-ethylbenzothiazoline-6-sulfonic acid) (ABTS) radical scavenging
- Nitric oxide (NO) radical scavenging
- Hydroxyl radical scavenging
- Superoxide radical scavenging

The assays followed established protocols with slight modifications to accommodate the nanoparticle suspensions. The article cites references [24, 40] for the assay procedures. The detailed reagent concentrations, incubation conditions, and wavelength settings are not reproduced in the supplied methods excerpt and should be transcribed from the cited protocols or laboratory records rather than inferred.

## 2. Reference antioxidants

The standards used for comparison were ascorbic acid and butylated hydroxytoluene (BHT). The comparator used for each assay is recorded in `data/antioxidant_ic50_summary.csv`.

## 3. Response calculation

Radical-scavenging activity was expressed as percentage inhibition relative to the control. IC₅₀ values were obtained by linear regression analysis of dose-response curves.

## 4. Replication and reporting

All antioxidant assays were performed in triplicate. Results were reported as mean ± standard deviation (SD).

## 5. Statistical analysis

Independent-samples t-tests were used to compare the IC₅₀ values of ZnO NPs with the corresponding standard antioxidants. A threshold of *p* < 0.001 was used for statistical significance.

Cohen's *d** was calculated to describe the standardized difference between the two groups:

\[
d = \\frac{M_1-M_2}{\\sqrt{\\frac{SD_1^2+SD_2^2}{2}}}
\]

where:

- \(M_1\) and \(M_2\) are the group means;
- \(SD_1\) and \(SD_2\) are the corresponding standard deviations.

The article describes effect sizes of 0.2, 0.5, and at least 0.8 as small, medium, and large, respectively.

Calculations were reported as performed using IBM SPSS Statistics version 26.0 and Microsoft Excel 2019. The article mentions calculation of t-statistics, degrees of freedom, and Cohen's *d*.

## 6. Reproducibility limitation

The supplied article excerpt contains summary means and SDs, but not the individual replicate measurements. These summary statistics are insufficient to independently reproduce the reported independent-samples t-tests or verify the reported degrees of freedom. The exact statistical outputs should be retained from the original SPSS/Excel analysis or Supplementary Table 2.
