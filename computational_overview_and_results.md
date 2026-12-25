# Computational Overview and Results

## 1. Scope

This document summarizes the sequence analysis, analytical data processing, statistical evaluation, and visualization components of the CA26-derived ZnO nanoparticle study. It also consolidates the physicochemical, antioxidant, and antifungal results reported in the publication.

## 2. ITS sequence identification and phylogeny

### 2.1 *Candida albicans* CA26

The CA26 ITS sequence was deposited in GenBank under accession **PV465594.1**. The sequence was queried against UNITE, and the top 20 closest matches were retrieved for phylogenetic analysis. CA26 clustered closely with reference strains AUMC 10189 and AUMC 8996, with reported branch lengths of approximately 0–0.001 substitutions per site. This clustering supported the identification of CA26 as *C. albicans*.

### 2.2 *Nannizzia incurvata* TI03

The TI03 ITS sequence was deposited under accession **PV463161.1**. TI03 clustered with *N. incurvata* reference strains KX793108.1 and KX452080.1, with branch lengths of approximately 0.001–0.004 substitutions per site. The clade was distinct from the included *N. gypsea* reference strains, supporting the identification of TI03 as *N. incurvata*.

### 2.3 Phylogenetic workflow

The study used BLASTn for preliminary species identification, retrieved the top 20 closest UNITE sequences for each query, and aligned sequences using MUSCLE implemented in MEGA v12. Neighbor-joining trees were generated using the maximum composite likelihood model and uniform substitution rates, with 1,000 bootstrap replicates. Trees were midpoint-rooted and annotated in iTOL v6.

The repository reserves separate locations for query sequences, reference FASTA files, alignments, MEGA project files, Newick trees, bootstrap records, and final tree exports.

## 3. ZnO NP synthesis output

Extracellular synthesis used equal volumes of CA26 cell-free filtrate and 1 mM zinc nitrate hexahydrate solution. The reaction pH was adjusted to 8.0 and incubated in the dark at 30 °C for 72 h.

The reported synthesis yielded approximately **9.5 mg** of ZnO NPs, corresponding to a reaction yield of **58.3%**. The stock concentration was adjusted to **9.5 mg/mL**. A parallel uncalcined preparation was retained for FTIR examination of fungal-derived capping biomolecules.

## 4. Physicochemical characterization

### 4.1 UV-Vis

The biosynthesized ZnO NPs showed a distinct absorption peak at **361.75 nm**. No additional peaks were observed in the 400–900 nm region. Commercial ZnO showed a broader peak at **367 nm**.

### 4.2 FTIR

FTIR spectra showed functional groups associated with fungal biomolecules and ZnO lattice vibrations.

| Approximate peak (cm⁻¹) | Assignment reported |
|---:|---|
| 3400 | O-H / N-H stretching |
| 2920 | C-H stretching |
| 1630 | Amide I/II; C=O stretching and N-H bending |
| 1070 | C-O stretching |
| 500 | Zn-O stretching |

### 4.3 XRD

The XRD pattern contained peaks at **31.8°, 34.4°, 36.3°, 47.5°, and 56.6°**, corresponding to the (100), (002), (101), (102), and (110) planes of hexagonal wurtzite ZnO (JCPDS 36-1451; space group P6₃mc). No additional impurity peaks were reported. The estimated crystallite size was approximately **30 nm**.

### 4.4 TEM

TEM showed rod-to-bar-shaped particles approximately **75–99 nm** in size. Representative particle measurements were 95.4, 92.6, 75.1, and 93.2 nm. The paper described the particles as well dispersed, with smooth surfaces and minimal aggregation.

### 4.5 BET and BJH

| Parameter | Reported value |
|---|---:|
| BET surface area | 24.24 m²/g |
| BET constant (C) | 11.70 |
| BET fit R² | 0.99907 |
| BJH total pore volume | 0.0555 cm³/g |
| Average pore radius | 4.57 nm |

The nitrogen adsorption-desorption isotherm was Type IV with a prominent hysteresis loop, consistent with mesoporosity.

### 4.6 DLS and zeta potential

| Parameter | Reported result |
|---|---:|
| Mean hydrodynamic diameter | 357.6 ± 119.1 nm |
| Mode size | 298.1 nm |
| Z-average | 428.7 nm |
| Polydispersity index | 0.889 |
| Zeta potential | −32.0 mV |
| Electrophoretic mobility | −0.000248 cm²/V·s |

## 5. Antioxidant assay results

The ZnO NPs were evaluated using DPPH, ABTS, nitric oxide, hydroxyl-radical, and superoxide-radical scavenging assays. IC₅₀ values were estimated from dose-response curves and reported as mean ± SD for triplicate experiments.

| Assay | ZnO NP IC₅₀ (µg/mL) | Reference antioxidant | Reference IC₅₀ (µg/mL) | Mean difference (µg/mL) |
|---|---:|---|---:|---:|
| DPPH | 53.71 ± 1.75 | Ascorbic acid | 28.30 ± 0.75 | 25.41 |
| ABTS | 58.39 ± 1.77 | BHT | 32.67 ± 0.85 | 25.72 |
| Nitric oxide | 60.99 ± 1.90 | Ascorbic acid | 35.47 ± 0.90 | 25.52 |
| Hydroxyl radical | 62.88 ± 1.77 | BHT | 39.40 ± 0.85 | 23.48 |
| Superoxide radical | 56.39 ± 1.77 | Ascorbic acid | 30.17 ± 0.85 | 26.22 |

ZnO NPs showed measurable radical-scavenging activity in all five assays. Their IC₅₀ values were higher than the corresponding reference antioxidants. The paper reports p < 0.001 for each comparison and Cohen's d values greater than 17.

## 6. Antifungal results against *N. incurvata* TI03

### 6.1 Broth microdilution MIC

| Antifungal agent | MIC (µg/mL) | MIC₅₀ (µg/mL) | 2× MIC (µg/mL) | MIC range (µg/mL) | Geometric mean MIC (µg/mL) |
|---|---:|---:|---:|---|---:|
| Biogenic ZnO NPs | 0.96 | 0.86 | 1.07 | 0.0625–64 | 0.428 |
| Fluconazole | 0.99 | 0.67 | 1.87 | 0.125–65 | 0.269 |
| Miconazole | 0.98 | 0.81 | 1.50 | 0.125 | 0.332 |
| Clotrimazole | 0.99 | 0.91 | 1.69 | 0.125 | 0.749 |
| Itraconazole | 0.97 | 0.81 | 1.61 | 0.125 | 0.897 |

The reported MIC for ZnO NPs was **0.96 µg/mL**. The paper reports no statistically significant differences among agents in the MIC comparison (p > 0.05). The ZnO NP geometric mean MIC was **0.428 µg/mL**. It was statistically comparable with fluconazole (p = 0.696), clotrimazole (p = 0.523), and miconazole (p = 0.826), and significantly lower than itraconazole (p = 0.048).

The paper also reports a ZnO NP MIC₅₀ of **0.86 µg/mL** and 2× MIC of **1.07 µg/mL**.

### 6.2 Agar-well diffusion

At the reported ZnO NP concentration of **32 µg/mL**, the inhibition zone was **11.33 ± 0.58 mm**.

| Agent | Inhibition zone (mm) | Reported p-value |
|---|---:|---:|
| Biogenic ZnO NPs | 11.33 ± 0.58 | — |
| Fluconazole | 11.67 ± 0.58 | 0.512 |
| Itraconazole | 11.67 ± 0.58 | 0.512 |
| Miconazole | 12.33 ± 0.58 | 0.102 |
| Clotrimazole | 10.33 ± 0.58 | 0.102 |

The article describes these inhibition zones as statistically comparable to the commercial antifungal agents.

## 7. Data-processing and statistical workflow

The project structure is designed to preserve the relationship between raw data, processed tables, statistical tests, and final figures.

### Sequence analysis

Store Sanger chromatograms, consensus sequences, UNITE reference sequences, MUSCLE alignments, MEGA project files, Newick trees, bootstrap information, and iTOL exports.

### Physicochemical characterization

Preserve original UV-Vis and FTIR exports, XRD diffractograms, TEM images, ImageJ measurement tables, BET adsorption/desorption records, BJH outputs, DLS size distributions, and zeta-potential reports. Keep processed spectra and calculations in separate locations.

### Antioxidant assays

For each assay, retain replicate-level absorbance readings, concentration series, blank/control corrections, percentage-inhibition calculations, dose-response regressions, and IC₅₀ summaries. Keep the standard-antioxidant observations in the same analysis table with an explicit material label.

### Antifungal assays

For MIC testing, retain the plate map, dilution series, replicate observations, growth controls, and MIC endpoint. For agar-well diffusion, retain original plate images, well layouts, concentration records, replicate zone measurements, and summary statistics.

### Statistical analysis

The paper reports one-way ANOVA followed by Tukey HSD in GraphPad Prism v9.0.0, independent-sample t-tests for antioxidant IC₅₀ comparisons, and Cohen's d effect-size calculations. Antioxidant statistical calculations used IBM SPSS Statistics v26.0 and Microsoft Excel 2019.

## 8. Main figure set

| Figure | Content |
|---|---|
| Fig. 1 | ITS phylogenetic trees for CA26 and TI03 |
| Fig. 2 | UV-Vis absorption spectra of biosynthesized and commercial ZnO |
| Fig. 3 | FTIR spectra of SDB, ZnO NPs, and ZnO + SDB |
| Fig. 4 | XRD pattern and 3D wurtzite crystal visualization |
| Fig. 5 | TEM images of ZnO NPs |
| Fig. 6 | Nitrogen adsorption-desorption, BET plot, and BJH pore-size distribution |
| Fig. 7 | Comparative IC₅₀ values across the five antioxidant assays |

## 9. Integrated interpretation

The material-characterization results support the formation of crystalline wurtzite ZnO with rod-to-bar morphology, measurable surface area and porosity, and a negatively charged colloidal surface. The antioxidant results indicate moderate but consistent radical-scavenging activity across five assays. The antifungal assays show inhibition of *N. incurvata* TI03, with reported MIC and inhibition-zone measurements comparable to the commercial antifungal agents included in the study.

## 10. Primary publication

Selokar, Y. N., Pranav, P. S., & Thakare, R. U. (2025). Green Synthesis of ZnO Nanoparticles Using *Candida albicans* CA26: Antioxidant and Antifungal Activity against *Nannizzia incurvata*. *BioNanoScience*, 15, 596. https://doi.org/10.1007/s12668-025-02247-0
