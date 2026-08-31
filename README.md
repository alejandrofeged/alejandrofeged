# Alejandro Feged-Rivadeneira

Never in history have we had so much information, and never have we failed so staggeringly to act on it.

Closing that gap is the core of my work: combining technology with stakeholder engagement on the last quarter mile of knowledge translation, the stretch where evidence either reaches the person who decides or does not. A model nobody runs, a map nobody opens and a report nobody reads are the same failure, and it is almost never a modelling failure.

Ph.D. Anthropology, Stanford. Professor and Program Director, Government and Public Transformation, Tecnológico de Monterrey, Mexico City. Founder of [Capybara Geek Center](https://capybaracenter.blogspot.com/).

---

## What I work on

**Early warning systems.** Operational wildfire and flood risk over roughly five million square kilometres, calibrated as probabilities and expected exposure by asset class, delivered as situation reports that fire brigades and municipalities use before a season rather than after it.

**Credit scoring and financial inclusion.** Scoring for borrowers with no credit history, built from remote sensing, mobility data and hazard surfaces, refreshed as conditions change rather than annually.

**Democratic erosion and public discourse.** Measures of media framing and of polarization built from GDELT and from conversation networks.

**Method.** Calibrated detection with matched negative controls, topological data analysis, and auditability contracts for analysis pipelines. A screen is judged by what it correctly rejects.

**Public policy and precision agriculture.** Diagnosis, theory of change and measurement for public innovation; plot-level moisture, phenology and hazard exposure for smallholder production.

---

## Selected repositories

**[Janus](https://github.com/alejandrofeged/Janus)** · reference implementation
An enforceable, auditable reference implementation for LLM-assisted qualitative analysis. The validator ingests a bundle of analysis artefacts, checks each against a normative JSON schema, evaluates the quality gates and the claim-evidence and traceability contracts, and returns a single export decision that is permitted only when every gate passes. The command-line entry point exits non-zero when export is blocked, so the contract runs unchanged in continuous integration. Includes the ingestion and coding pipelines, the reliability benchmark and a seeded-error ablation. Preprint of the earlier conceptual version: [10.21203/rs.3.rs-7580516/v1](https://doi.org/10.21203/rs.3.rs-7580516/v1).

**[conflict-framing](https://github.com/alejandrofeged/conflict-framing)** · queries, analysis and figures
The Conflict Framing Elasticity: a three-layer diagnostic of media coverage and democratic erosion in 40 countries, 2017 to 2026, built on the GDELT Event Database of 872 million news events. Layer 1 is the regression slope of tone on the Goldstein conflict-cooperation scale, Layer 2 places each country in standardized tone by Goldstein space via a Rips 1-skeleton, and Layer 3 is the trend in that slope, which identifies the media environments deteriorating fastest.

**[shapesofevolution](https://github.com/alejandrofeged/shapesofevolution)** · manuscript and code
Persistent homology of genetic-distance data: what it recovers, what it cannot, and the conditions under which it can be read. Supplies an admissibility screen computed before any model is fitted and a detection threshold calibrated against 109 matrices with known ground truth, with matched negative controls at every setting. Under revision at PLOS ONE.

**[shape-of-democracy](https://github.com/alejandrofeged/shape-of-democracy)** · analysis
Topology of electoral conversation networks. Higher-dimensional structure that classical spectral measures of polarization cannot see, because modularity and global efficiency are functionals of the 1-skeleton.

**[brazilnuts](https://github.com/alejandrofeged/brazilnuts)** · analysis · **[Capybara](https://github.com/alejandrofeged/Capybara)** · working code
Resilience of Brazil nut production systems, and the analysis code behind the Capybara situation reports.

The multi-hazard wildfire and flood model runs on Google Earth Engine and is readable [here](https://code.earthengine.google.com/?accept_repo=users/alejandrofeged/human-print) without an account.

---

## Selected publications

- Feged-Rivadeneira, A., et al. (2022). Scaling patterns of human diseases and population size in Colombia. *Global Environmental Change* 75, 102546.
- Cárdenas-Sánchez, D., et al. (2022). A comparative framework to analyze convergence on Twitter electoral conversations. *Scientific Reports* 12, 19062.
- Knudson, A., González-Casabianca, F., Feged-Rivadeneira, A., et al. (2020). Spatio-temporal dynamics of *Plasmodium falciparum* transmission within a spatial unit on the Colombian Pacific coast. *Scientific Reports* 10, 3756.
- Escobedo, F. J., Clerici, N., Staudhammer, C. L., Feged-Rivadeneira, A., et al. (2018). Trees and crime in Bogotá, Colombia: is the link an ecosystem disservice or service? *Land Use Policy* 78, 583 to 592.

Full list on [Google Scholar](https://scholar.google.com/citations?user=gUOdmrkAAAAJ&hl=en).

---

## Tools

R, Python, Google Earth Engine, SQL and BigQuery, bash. QGIS, ArcGIS, GRASS. CHIRPS, SMAP, MODIS, Landsat, CMIP6, CFSv2, GFS, and satellite foundation-model embeddings.

## Contact

[alejandrofeged@tec.mx](mailto:alejandrofeged@tec.mx) · [ORCID 0000-0001-8649-4213](https://orcid.org/0000-0001-8649-4213) · [LinkedIn](https://www.linkedin.com/in/alejandro-feged-b8a7121/) · [Capybara Geek Center](https://capybaracenter.blogspot.com/)
