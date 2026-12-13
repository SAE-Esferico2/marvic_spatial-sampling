# Smart Soil Sampling (SSS) Tool

**Decision support for soil sampling design in carbon farming at project level, aligned with the EU Carbon Removals and Carbon Farming (CRCF) framework**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18414147.svg)](https://doi.org/10.5281/zenodo.18414147)

**Online tool:** <https://spatial-sampling.project-marvic.eu/>

## What the tool does

Carbon farming activities that act on soil need sampling designs that are statistically sound, cost-effective and compliant with the CRCF certification methodologies. The CRCF sets common requirements (sample size calculation, minimum confidence level, resampling at the same locations, uncertainty deduction), but it does not prescribe one sampling strategy for every situation.

The SSS Tool translates these requirements into practical sampling designs for each land use and soil type (LUST). It has two parts that work together:

- **Interactive decision tree**: a step-by-step questionnaire that starts from the soil type (mineral or organic), the quantification approach and the land use, and leads to a recommended sampling design. Each step links to the relevant chapter of the Guidelines.
- **Guidelines**: the methodological background behind each decision, covering:
  - data requirements and stratification;
  - sample size and allocation;
  - sampling designs and spatial support;
  - field and laboratory procedures;
  - estimation, SOC stock change and uncertainty;
  - remeasurement and model verification;
  - managed peatlands.

Throughout the Guidelines, **CRCF requirements** are distinguished from **findings of practical testing** ("Evidence from MARVIC test cases") and from **literature-based recommendations** ("MARVIC recommendations").

## Who it is for

- **Project developers and MRV providers** designing sampling strategies for CRCF certification.
- **Certification bodies and auditors** assessing whether a sampling design meets the requirements.
- **Researchers and national authorities** exploring how stratified, probability-based and uncertainty-aware designs can support other monitoring needs, such as the EU Soil Monitoring Law.

## Scope

| Soil type | Land use | CRCF quantification approaches | Main sampling target |
|---|---|---|---|
| Mineral soils | Arable land | Approach 1 (models), Approach 2 (measurements) | SOC stock and stock change |
| Mineral soils | Grassland | Approaches 1 and 2 | SOC stock and stock change |
| Mineral soils | Agroforestry (alley cropping, orchards) | Approaches 1 and 2 | SOC stock and stock change |
| Organic soils | Managed peatlands | Approach 1 (models), Approach 3 (proxies) | Peat depth and water table depth (WTD) |

## How to use it

1. Open the **[online tool](https://spatial-sampling.project-marvic.eu/)**.
2. Read the Introduction for the quantification approaches and the role of soil sampling over time.
3. Go to **How to use the decision tree?**, answer the questions for your activity and follow the recommended design.
4. Use the links at each step to read the corresponding chapter of the Guidelines.

**The decision tree is a decision-support instrument, not a substitute for expert judgement. Site-specific conditions or cases not anticipated in the tree may require direct consultation of the Guidelines or specialist input.**

## Repository structure

```
├── _quarto.yml                              # Quarto book configuration
├── index.qmd                                # Preface
├── 01-introduction.qmd          
├── 02-how-to-use-the-decision-tree.qmd
├── 03-data-and-stratification.qmd           ┐
├── 04-sample-size-and-allocation.qmd        │
├── 05-sampling-designs-within-parcels.qmd   │ Part I: Mineral soils
├── 06-spatial-support.qmd                   │
├── 07-sample-collection-and-analysis.qmd    │
├── 08-estimation-change-and-uncertainty.qmd │
├── 09-remeasurement-and-verification.qmd    ┘
├── 10-managed-peatlands.qmd                 # Part II: Organic soils
├── references.qmd
├── decision_tree.html                       # Interactive decision tree
├── images/                                  # Figures
└── styles.css
```

## Contributing

Contributions from experts and users are welcome:

- **Report an issue or suggest an improvement** through [GitHub Issues](https://github.com/SAE-Esferico2/marvic_spatial-sampling/issues).
- **Discuss** methodological questions in [GitHub Discussions](https://github.com/SAE-Esferico2/marvic_spatial-sampling/discussions).
- **Propose changes** directly through a pull request. Pull requests are reviewed by the maintainers before being merged.

When proposing changes, please indicate whether they concern a CRCF requirement, a testing result or a recommendation, and add references where relevant.

## How to cite

> Marques, K.P.P., van Egmond, F., Ferrarini, A., Croci, M., Ruysschaert, G. (2026). *Smart soil sampling decision tool for carbon farming at project level*. MARVIC Project. Zenodo. <https://doi.org/10.5281/zenodo.18414147>

## Licence

This work is licensed under the **Creative Commons Attribution 4.0 International (CC BY 4.0) licence** (see [LICENSE](LICENSE)). You are free to share and adapt it for any purpose, provided that you give appropriate credit by citing the tool (see How to cite), provide a link to the licence and indicate if changes were made.

## Acknowledgement

This tool was developed within the **MARVIC project** (*Developing and testing a framework for the design of harmonized, context-specific Monitoring, Reporting and Verification systems for soil Carbon and greenhouse gas balances by agricultural activities*), which has received funding from the European Union's Horizon Europe research and innovation programme under the Mission "A Soil Deal for Europe", **grant agreement No 101112942**.

Views and opinions expressed are those of the authors only and do not necessarily reflect those of the European Union or the European Research Executive Agency. Neither the European Union nor the granting authority can be held responsible for them.