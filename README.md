# Unsupervised Physiological Phenotyping of Organ Donors Across the Procurement Process

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24697392.svg)](https://doi.org/10.5281/zenodo.24697392)

Analytical code accompanying Gomes A and Fernandes AP. *Clinical Transplantation* (2026), e70760. [Published article](https://doi.org/10.1111/ctr.70760).

## Status

Version 1.0.0 — Author-validated reproducibility pipeline.

The notebook was successfully executed from start to finish
in a fresh Python 3.12.8 kernel using ORCHID version 2.1.1.

The primary findings and selected secondary analyses were
verified against the published article, including cohort
sizes, physiological feature counts, phenotype distributions,
cluster stability, adjusted odds ratios, marginal probabilities,
organ-specific associations, and sensitivity analyses.

See [VALIDATION.md](VALIDATION.md) for validation details
and remaining limitations.


## Data access
The study uses ORCHID v2.1.1 ([PhysioNet](https://physionet.org/content/orchid/2.1.1/), DOI: 10.13026/rfeq-j318). Obtain access directly through PhysioNet and comply with its credentialing and data-use requirements. No source data, donor-level outputs, or fitted artifacts are distributed here.

## Setup
Use Python 3.12.8, as reported by the author in the local validation environment. From a local terminal, install dependencies:

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Place the CSV files in a local `ORCHID_CSV/` directory, or set `ORCHID_DATA_DIR` to their location. Open `ORCHID_reproducibility.ipynb`, select the Python environment, and restart the kernel and run all cells. Required CSV table names: `OPOReferrals`, `HemoEvents`, `ABGEvents`, `ChemistryEvents`, `CBCEvents`, `FluidBalanceEvents` (with `.csv` extension). Keep generated outputs on authorized local storage; do not commit an executed notebook, spreadsheets, embeddings, or donor-level information.

## Analytical scenarios

| Scenario | Population | Outcome | N | Features | Adjusted OR (P2 vs P1) |
|---|---|---|---:|---:|---:|
| 1 | Procured BD donors | Transplantation | 7,025 | 54 | 2.179 |
| 2 | Procured non-BD donors | Transplantation | 1,761 | 46 | 0.657 |
| 3 | Authorized BD donors | Procurement | 7,974 | 55 | 2.383 |
| 4 | Authorized non-BD donors | Procurement | 3,195 | 30 | 1.336 |

Phenotypes summarize observed donor-management trajectories, not discrete biological populations or a prospective donor-selection tool. Non-BD is not synonymous with confirmed DCD.

## Workflow
Cohort construction; physiological feature engineering; scenario-specific K-means; internal stability and sensitivity analyses; donor-level adjusted models; organ-specific models; operational timing; UMAP. See the article and its supplementary materials for definitions and full methodological detail.

## Reproducibility
Random seed 42; K-means 50 initializations; primary 95% coverage; 90% sensitivity; correlation pruning at |r| > 0.85; median imputation and standardization. Primary donor-level inference uses hospital-clustered robust covariance. The notebook includes reference checks from the published article. Direct package versions are pinned in `requirements.txt` to the author-reported validation environment. Fresh installation and transitive dependency resolution have not been independently tested; the notebook prints the local execution environment. See `VALIDATION.md` for outstanding checks.

## Citation
Please cite the published article (DOI above). Citation metadata is provided in `CITATION.cff`.

## License
No open-source license has yet been selected. Obtain author/rightsholder approval before licensing or redistribution of code. The ORCHID data are subject to separate access and use conditions.
