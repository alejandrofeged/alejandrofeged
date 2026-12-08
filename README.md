# Alejandro Feged-Rivadeneira

Never in history have we had so much information, and never have we failed so staggeringly to act on it.

Closing that gap is the core of my work: combining technology with stakeholder engagement on the last quarter mile of knowledge translation, the stretch where evidence either reaches the person who decides or does not. A model nobody runs, a map nobody opens and a report nobody reads are the same failure, and it is almost never a modelling failure.

Computational social scientist. Ph.D. Anthropology, Stanford. Professor and Program Director, Government and Public Transformation, Tecnológico de Monterrey, Mexico City. Founder of [Capybara Geek Center](https://capybaracenter.blogspot.com/).

---

## What I work on

**AI and the production of evidence.** What changes when language models take part in research and public reporting, and how to keep the result auditable. JANUS turns that into code: claims that cannot be traced to evidence are blocked from export, model coding is benchmarked against a human gold standard, and seeded errors test whether the gates actually catch what they claim to catch.

**Democratic erosion and public discourse.** Measures of media framing and polarization built from the GDELT event record (872 million news events) and from electoral conversation networks across sixteen elections.

**Early warning systems, held to account.** Operational wildfire and flood risk over roughly five million square kilometres, calibrated as probabilities and expected exposure by asset class, delivered as situation reports that fire brigades and municipalities use before a season rather than after it. Every report ends with binding tests that are scored in public, including when they fail.

**Method.** Calibrated detection with matched negative controls, topological data analysis, and auditability contracts for analysis pipelines. A screen is judged by what it correctly rejects.

**Public policy, inclusion and land.** Diagnosis, theory of change and measurement for public innovation; credit scoring for borrowers with no credit history from remote sensing, mobility data and hazard surfaces; plot-level moisture, phenology and hazard exposure for smallholder production.

---

## Selected repositories

**[Janus](https://github.com/alejandrofeged/Janus)** · reference implementation
An enforceable, auditable reference implementation for LLM-assisted qualitative analysis. The validator ingests a bundle of analysis artefacts, checks each against a normative JSON schema, evaluates the quality gates and the claim-evidence and traceability contracts, and returns a single export decision that is permitted only when every gate passes. The command-line entry point exits non-zero when export is blocked, so the contract runs unchanged in continuous integration. Includes the ingestion and coding pipelines, the reliability benchmark against a human gold standard and a seeded-error ablation. Preprint of the framework: [10.21203/rs.3.rs-7580516/v1](https://doi.org/10.21203/rs.3.rs-7580516/v1).

**[capybara-ews](https://github.com/alejandrofeged/capybara-ews)** · Earth Engine model and reporting protocol
Multi-hazard wildfire and flood early warning as paste-and-run Google Earth Engine scripts, with the JANUS discipline applied to forecasting: every number carries its configuration string, every report ends with falsifiable tests, and the scoring, retractions and corrections are published. The repository documents the model's known limitations next to the code.

**[conflict-framing](https://github.com/alejandrofeged/conflict-framing)** · queries, analysis and figures
The Conflict Framing Elasticity: a three-layer diagnostic of media coverage and democratic erosion in 40 countries, 2017 to 2026, built on the GDELT Event Database. Layer 1 is the regression slope of tone on the Goldstein conflict-cooperation scale, Layer 2 places each country in standardized tone by Goldstein space via a Rips 1-skeleton, and Layer 3 is the trend in that slope, which identifies the media environments deteriorating fastest.

**[shape-of-democracy](https://github.com/alejandrofeged/shape-of-democracy)** · data, code and manuscript
Topology of electoral conversation networks in sixteen elections, and of asymmetric international cooperation in the GDELT record. Higher-dimensional structure that classical spectral measures of polarization cannot see, because modularity and global efficiency are functionals of the 1-skeleton; tested against degree-preserving and spectrum-preserving nulls.

**[shapesofevolution](https://github.com/alejandrofeged/shapesofevolution)** · manuscript and code
Persistent homology of genetic-distance data: what it recovers, what it cannot, and the conditions under which it can be read. Supplies an admissibility screen computed before any model is fitted and a detection threshold calibrated against 109 matrices with known ground truth, with matched negative controls at every setting. [Preprint on bioRxiv](https://www.biorxiv.org/content/10.1101/2026.06.18.733071v1); under revision at PLOS ONE.

**[Capybara](https://github.com/alejandrofeged/Capybara)** · wildfire topology · **[brazilnuts](https://github.com/alejandrofeged/brazilnuts)** · replication materials
Where to cut a connected fuel bed when fire occurrence cannot be predicted, run across three fire regimes with one method; and the resilience and fractal governance of Brazil nut landscapes across the Amazon basin.

The multi-hazard model can also be opened directly in Earth Engine [here](https://code.earthengine.google.com/?accept_repo=users/alejandrofeged/human-print).

---

## Research

Twenty-four years across primate behavioural ecology, malaria in the Amazon, urban ecology, epidemic response and computational social science. The question underneath has not changed: how the behaviour of a population becomes visible in data, and what has to happen for that visibility to change a decision.

[Google Scholar](https://scholar.google.com/citations?user=gUOdmrkAAAAJ&hl=en) · [ORCID 0000-0001-8649-4213](https://orcid.org/0000-0001-8649-4213)

**Cities, ecosystems and well-being**
- Escobedo, Clerici, Staudhammer, **Feged-Rivadeneira**, Bohorquez, Tovar (2018). Trees and crime in Bogotá, Colombia: is the link an ecosystem disservice or service? *Land Use Policy* 78, 583–592.
- Camargo, Sampayo, Peña Galindo, Escobedo, Carriazo, **Feged-Rivadeneira** (2020). Exploring the dynamics of migration, armed conflict, urbanization and anthropogenic change in Colombia. *PLoS ONE* 15(11), e0242266.
- Escobedo, Bottin, Clerici, Camargo, **Feged-Rivadeneira** (2022). Evaluating the role of spatial landscape literacy in public participation processes and opinions on environmental issues and ecosystem services. *Environmental Management* 69(2), 244–257.
- Silva Barbosa, Peña-Galindo, Sampayo, Londoño-Méndez, et al. (2024). Estimating the incidence of Venezuelan migration and other socioeconomic factors on urban growth in Colombia. *PLoS ONE* 19(4), e0301552.

**Malaria, spatial epidemiology and genomics**
- **Feged-Rivadeneira**, Ángel, González-Casabianca, Rivera (2018). Malaria intensity in Colombia by regions and populations. *PLoS ONE* 13(9), e0203673.
- Knudson, González-Casabianca, **Feged-Rivadeneira**, et al. (2020). Spatio-temporal dynamics of *Plasmodium falciparum* transmission within a spatial unit on the Colombian Pacific coast. *Scientific Reports* 10, 3756.
- Ballesteros, Muñoz, Patiño, Hernández, et al. (2021). Deciphering the introduction and transmission of SARS-CoV-2 in the Colombian Amazon Basin. *PLoS Neglected Tropical Diseases* 15(4), e0009327.
- **Feged-Rivadeneira**, Del Cairo, Vargas (2019). Demographic and epidemic transitions in peri-urban areas of Colombia: a multilevel study of malaria in San José del Guaviare. *Environment and Urbanization* 31(1), 325–348.
- **Feged-Rivadeneira**, Evans (2019). Ethnography of a parasite: a quantitative ethnographic observation of forest malaria in the Amazon basin. *Scandinavian Journal of Public Health* 47(8), 820–831.

**Scaling, networks and public decision-making**
- **Feged-Rivadeneira**, Andrade-Rivas, González-Casabianca, et al. (2022). Scaling patterns of human diseases and population size in Colombia. *Global Environmental Change* 75, 102546.
- Cárdenas-Sánchez, Sampayo, Rodríguez-Prieto, et al. (2022). A comparative framework to analyze convergence on Twitter electoral conversations. *Scientific Reports* 12, 19062.
- Isaza Villamizar, González-Casabianca, Herrera, **Feged-Rivadeneira**, et al. (2020). Public policy, big data, network theory and COVID-19. *Desafíos* 32(2), 322–339.

**Behavioural ecology**
- Wolovich, **Feged**, Evans, Green (2006). Social patterns of food sharing in monogamous owl monkeys. *American Journal of Primatology* 68, 1–12.

Full list on [Google Scholar](https://scholar.google.com/citations?user=gUOdmrkAAAAJ&hl=en).

---

## Tools

Python, R, SQL and BigQuery, Google Earth Engine, bash, LaTeX. Language-model pipelines with schema validation and CI gates. QGIS, ArcGIS, GRASS. CHIRPS, SMAP, ERA5, MODIS, Landsat, Sentinel, CMIP6, CFSv2, GFS, WeatherNext, and satellite foundation-model embeddings.

## Contact

[alejandrofeged@gmail.com](mailto:alejandrofeged@gmail.com) · [Website](https://alejandrofeged.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/alejandro-feged-b8a7121/) · [Capybara Geek Center](https://capybaracenter.blogspot.com/)
