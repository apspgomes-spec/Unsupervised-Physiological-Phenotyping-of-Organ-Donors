# Validation record

The author executed the corrected notebook locally using credentialed ORCHID data. Stored outputs were inspected before stripping; no source data or executed outputs are included. The clean package has not itself been executed end-to-end.

## Agreement with published main article (rounded values)

| Check | S1 | S2 | S3 | S4 |
|---|---:|---:|---:|---:|
| Cohort N | 7025 | 1761 | 7974 | 3195 |
| Features | 54 | 46 | 55 | 30 |
| Silhouette | 0.111 | 0.149 | 0.129 | 0.266 |
| Bootstrap median ARI | 0.950 | 0.829 | 0.948 | 0.920 |
| ARI 95% vs 90% coverage | 1.000 | 0.764 | 1.000 | 0.403 |
| K-means vs GMM ARI | 0.152 | 0.181 | 0.167 | 0.320 |
| Model N | 7025 | 1761 | 7967 | 3125 |
| Events | 6780 | 1487 | 7025 | 1761 |
| Primary aOR | 2.179 | 0.657 | 2.383 | 1.336 |
| Adjusted probability difference (pp) | 2.6 | -5.1 | 8.9 | 6.9 |
| Global OPO p | 0.7909 | 0.0015 | 0.0174 | 0.0028 |
| Race-adjusted aOR | 2.159 | 0.647 | 2.404 | 1.330 |
| Missingness-adjusted aOR | 2.176 | 0.657 | 2.551 | 1.442 |
| Timing-complete baseline aOR | 2.27 | 0.58 | 2.41 | 1.30 |

Complete-case clustering ARI range 0.951–0.994 matches the article. All 18 estimable organ-specific aORs and reported confidence intervals agree at published precision; 16 of 18 global OPO tests are significant. Timing log-OR changes (1.5%, 2.7%, 0.3%, 9.9%) agree. Automated published reference checks passed in the author-run notebook.

## Corrections retained

- Restore conditional organ transplantation outcomes before organ-specific models.
- Explicitly convert binary donor outcomes to integer to prevent formula-based modeling of the opposite event for boolean outcomes.
- Remove four temporary diagnostic cells, stored outputs and execution counts; restore portable input path; add environment version reporting.
- Notebook format and Python syntax checked statically.

## Before public release

- Run this cleaned notebook from a fresh kernel locally; confirm all cells and reference checks pass.
- Direct library versions and Python 3.12.8 have been recorded from the author-reported environment and pinned in `requirements.txt`; fresh installation and transitive dependency resolution remain untested.
- Full supplementary tables were not provided separately; compare detailed feature lists, all supplementary results and timing tables if available. Timing optimizer uses model-based inference; verify against supplementary specifications. Dedicated final scripts for published Figure 2 and Figure S1 are not included.
- Confirm rights, code licensing and PhysioNet data-use compliance. No license selected yet.
- Upload only the clean package, never the executed notebook or generated files. The gitignore is not a security boundary and does not protect browser uploads.
