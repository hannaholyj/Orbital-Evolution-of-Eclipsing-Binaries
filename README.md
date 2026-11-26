## Orbital Period Evolution and Structure of Four Interacting Eclipsing Binaries

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![Astropy](https://img.shields.io/badge/Astropy-8C369B)
![PHOEBE](https://img.shields.io/badge/PHOEBE-2-34495E)
![Grade](https://img.shields.io/badge/Project_Grade-A-success)

**Final Year Research Project | BSc Physics with Astronomy & Space Science | University College Dublin | 2025–2026**

## Project Overview

This research investigates the orbital period evolution and physical structure of four interacting eclipsing binary systems, exploring the relationship between binary configuration, orbital decay and eventual stellar merger.

Using photometric observations from the Transiting Exoplanet Survey Satellite (TESS), historical eclipse timings and computational binary modelling, this project examines the physical mechanisms driving orbital evolution, including mass transfer, angular momentum loss and potential dynamical instability.

The four systems were selected to represent different stages of interacting binary evolution, ranging from semi-detached configurations to deep-contact systems with the potential to undergo stellar merger.

## Research Objectives

- Determine orbital periods and updated ephemerides using TESS photometry.
- Quantify secular and cyclic orbital period variations through O–C analysis.
- Model the physical structure and geometry of interacting binary systems using PHOEBE.
- Investigate the relationship between binary configuration and orbital period evolution.
- Assess the physical mechanisms driving orbital decay and the potential for eventual stellar merger.

## Selected Binary Systems

| System | Configuration |
| :--- | :--- |
| XZ Ursae Majoris (XZ UMa) | Semi-detached Algol binary |
| BS Vulpeculae (BS Vul) | Near-contact binary |
| CN Andromedae (CN And) | Shallow-contact binary |
| V405 Draconis (V405 Dra) | Deep-contact, low-mass-ratio binary |

## Methodology

### 1. Photometric Data Analysis

- Extraction and processing of TESS photometric data from FITS files.
- Light-curve cleaning and normalisation.
- Orbital period determination using Lomb–Scargle periodograms.
- Phase folding and eclipse minima determination.
- Construction of updated orbital ephemerides.

### 2. Orbital Period Evolution (O–C Analysis)

- Compilation of historical eclipse timings from VarAstro and newly determined TESS minima.
- Construction of observed-minus-calculated (O–C) diagrams.
- Quadratic fitting to quantify secular orbital period variations.
- Sinusoidal modelling of cyclic residuals.
- Investigation of potential third-body contributions through the light-time effect (LITE).
- Estimation of orbital period change rates and associated uncertainties.

### 3. Physical Binary Modelling

- Computational light-curve modelling using PHOEBE 2.
- Investigation of stellar masses, mass ratios, orbital inclinations and Roche geometry.
- Determination of binary configurations and fill-out factors.
- Evaluation of model fits through residual analysis.
- Visualisation of the physical geometry of each binary system.

### 4. Comparative Statistical Analysis

- Compilation of a wider literature sample of contact binary systems.
- Investigation of the relationship between fill-out factor and orbital period decay.
- Statistical comparison of shallow-contact and deep-contact binary populations using the Kolmogorov–Smirnov test.
- Assessment of evolutionary mechanisms and potential merger candidates.

## Key Findings

All four systems exhibited decreasing orbital periods, with the magnitude of orbital decay varying substantially between binary configurations.

| System | Orbital Period Change (days/year) | Mass Ratio |
| :--- | ---: | ---: |
| XZ UMa | −1.36 × 10⁻⁷ | 0.623 |
| BS Vul | −2.95 × 10⁻⁸ | 0.332 |
| CN And | −1.26 × 10⁻⁷ | 0.387 |
| V405 Dra | −4.59 × 10⁻⁶ | 0.175 |

- **V405 Dra:** Exhibited the most rapid orbital decay, with a low mass ratio and a fill-out factor of approximately 69%, making it a particularly interesting candidate for future Darwin instability and stellar merger.

- **BS Vul:** Exhibited comparatively slow orbital decay, with its configuration potentially consistent with thermal relaxation oscillations (TRO).

- **CN And:** Exhibited a secular orbital period decrease alongside cyclic variations, with orbital evolution potentially influenced by mass transfer and angular momentum loss.

- **XZ UMa:** Exhibited a continuous orbital period decrease potentially dominated by angular momentum loss, alongside evidence of cyclic orbital period variations.

The comparative statistical analysis investigated whether deeper-contact configurations are associated with enhanced orbital period decay.

These results highlight the complex interplay between mass transfer, angular momentum loss and binary structure in driving the evolution of interacting stellar systems.

## Repository Structure

```text
eclipsing-binary-orbital-evolution/
│
├── notebooks/
│   ├── bs_vul_lightcurve.ipynb
│   ├── bs_vul_OC.ipynb
│   ├── bs_vul_PHOEBE.ipynb
│   ├── cn_and_lightcurve.ipynb
│   ├── cn_and_OC.ipynb
│   ├── cn_and_PHOEBE.ipynb
│   ├── v405_dra_lightcurve.ipynb
│   ├── v405_dra_OC.ipynb
│   ├── v405_dra_PHOEBE.ipynb
│   ├── xz_uma_lightcurve.ipynb
│   ├── xz_uma_OC.ipynb
│   ├── xz_uma_PHOEBE.ipynb
│   └── comparison.ipynb
│
├── Data Sources/
│   ├── BS Vul/
│   ├── CN Andromedae/
│   ├── V405 Dra/
│   └── XZ Ursae Majoris/
│
├── outputs/
├── Sources 2.csv/
├── requirements.txt
├── .gitignore
└── README.md
```

The repository contains:

- **13 Jupyter notebooks** covering photometric analysis, orbital period evolution, physical modelling and comparative statistical analysis.
- **25 TESS FITS files** containing observational photometry.
- **4 VarAstro datasets** containing historical eclipse timings.
- **Intermediate analysis files** required for subsequent modelling.
- **A compiled literature dataset** for comparative statistical analysis.
## Technologies and Libraries

| Technology | Application |
| :--- | :--- |
| Python | Scientific programming and computational analysis |
| NumPy | Numerical computation and array manipulation |
| pandas | Data processing and manipulation |
| SciPy | Numerical optimisation, curve fitting and statistical analysis |
| Matplotlib | Scientific visualisation |
| Astropy | Astronomical data processing, FITS handling and periodograms |
| PHOEBE 2 | Physical modelling of eclipsing binary systems |
| Jupyter Notebook | Interactive scientific computing |
| Git & GitHub | Version control and research documentation |

## Data Sources

- [NASA Mikulski Archive for Space Telescopes (MAST)](https://archive.stsci.edu/) — TESS photometric observations.
- [VarAstro](https://var.astro.cz/) — Historical eclipse timing measurements.
- Published astronomical literature — Physical system parameters and comparative contact binary datasets.
- [PHOEBE](https://phoebe-project.org/) — Physical modelling of eclipsing binary systems.

## Academic Context

This research was completed as part of the final year of the BSc Physics with Astronomy & Space Science programme at University College Dublin
