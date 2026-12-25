# ITS Sequence and Phylogenetic Analysis

This section documents the ITS-based molecular identification and phylogenetic analysis of the two fungal isolates used in the study:

- *Candida albicans* CA26
- *Nannizzia incurvata* TI03

The workflow combines preliminary BLASTn identification, retrieval of related reference sequences from UNITE, MUSCLE multiple-sequence alignment in MEGA 12, neighbor-joining phylogenetic reconstruction using the maximum composite likelihood model, and tree visualization and annotation in iTOL v6.

## Directory structure

```text
02_ITS_sequence_and_phylogenetic_analysis/
├── README.md
├── METHODS.md
├── phylogenetic_analysis_and_results.md
├── file_inventory.tsv
├── 01_sequence_identification/
│   ├── 01_Candida_albicans_CA26/
│   └── 02_Nannizzia_incurvata_TI03/
├── 02_reference_sequence_retrieval/
│   ├── 01_Candida_albicans_CA26/
│   └── 02_Nannizzia_incurvata_TI03/
├── 03_multiple_sequence_alignment/
│   ├── 01_Candida_albicans_CA26/
│   └── 02_Nannizzia_incurvata_TI03/
├── 04_phylogenetic_trees/
│   ├── 01_Candida_albicans_CA26/
│   └── 02_Nannizzia_incurvata_TI03/
├── 05_final_figures/
└── 06_analysis_records/
```

## Workflow overview

1. ITS sequences of CA26 and TI03 were queried using BLASTn for preliminary species-level identification.
2. Each query was searched against UNITE, and the 20 closest reference sequences were retrieved in FASTA format.
3. Query and reference sequences were aligned using MUSCLE in MEGA 12.
4. Neighbor-joining trees were inferred using the maximum composite likelihood model, with 1,000 bootstrap replicates.
5. Trees were midpoint-rooted and visualized/annotated using iTOL v6.

## Isolate sequence accessions

| Isolate | Identification | GenBank accession |
|---|---|---|
| CA26 | *Candida albicans* | PV465594.1 |
| TI03 | *Nannizzia incurvata* | PV463161.1 |

## Figure description

**Figure 1. ITS-based phylogenetic analysis confirming the species identity of the clinical isolates.** (A) *C. albicans* CA26 clustered closely with reference strains AUMC 10189 and AUMC 8996, showing minimal divergence (0–0.001 substitutions per site). (B) *N. incurvata* TI03 formed a distinct clade with *N. incurvata* reference strains. Trees were constructed using the neighbor-joining method with the maximum composite likelihood model following MUSCLE alignment, with 1,000 bootstrap replicates in MEGA 12, and were midpoint-rooted and visualized in iTOL v6.

## Interpretation

The CA26 tree places the isolate among *C. albicans* reference strains, including AUMC 10189 and AUMC 8996. The TI03 tree places the isolate with *N. incurvata* references and separates this group from the *N. gypsea* references represented in the analysis. These placements support the ITS-based identification reported in the study.
