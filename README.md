# Alejandro Feged-Rivadeneira

Never in history have we had so much information, and never have we failed so staggeringly to act on it.

Closing that gap is the core of my work: combining technology with stakeholder engagement on the last quarter mile of knowledge translation, the stretch where evidence either reaches the person who decides or does not. A model nobody runs, a map nobody opens and a report nobody reads are the same failure, and it is almost never a modelling failure.

Computational social scientist. Ph.D. Anthropology, Stanford. Professor and Program Director, Government and Public Transformation, Tecnológico de Monterrey, Mexico City. Founder of [Capybara Geek Center](https://capybaracenter.blogspot.com/).

<sub>This account holds reference implementations and replication materials, not day-to-day development. Team code for several of the projects below lives with collaborators and partner institutions, so the commit history here is sparse by design.</sub>

---

## What I work on

**AI and the production of evidence.** What changes when language models take part in research and public reporting, and how to keep the result auditable. JANUS turns that into code: claims that cannot be traced to evidence are blocked from export, model coding is benchmarked against a human gold standard, and seeded errors test whether the gates catch what they claim to catch.

**Public policy, end to end.** Designing an intervention from data, implementing it with government, measuring it and evaluating its impact.

**Democratic erosion and public discourse.** Measures of media framing and polarization built from the GDELT event record (872 million news events) and from electoral conversation networks across sixteen elections.

**Early warning systems, held to account.** Operational wildfire, flood and heat risk delivered as situation reports that fire brigades and municipalities use before a season rather than after it. Every report ends with binding tests that are scored in public, including when they fail.

**Method.** Calibrated detection with matched negative controls, topological data analysis, and auditability contracts for analysis pipelines. A screen is judged by what it correctly rejects.

---

## Research highlights

### Public policy, end to end

**Bogotá: pedestrianization in COVID-19 high-transmission zones.** We designed the intervention from mobile-phone mobility and contact-network data, implemented it, measured it and evaluated its impact as a quasi-experiment: pedestrianization is associated with reduced network centrality in the zones with the highest transmission risk. [Isaza Villamizar et al. 2020, *Desafíos*](https://doi.org/10.12804/revistas.urosario.edu.co/desafios/a.9205) · evaluation under review at the *Journal of Computational Social Science*.

**Capybara: early warning that gets scored.** Wildfire, flood and heat risk for municipalities and countries, published as [situation reports](https://capybaracenter.blogspot.com/) and held to the JANUS discipline in [capybara-ews](https://github.com/alejandrofeged/capybara-ews).

<table>
<tr>
<td width="50%"><img src="assets/capybara-tijuana-channels.jpg" alt="Populated channels and slopes in Tijuana, Playas de Rosarito and Tecate"></td>
<td width="50%"><img src="assets/capybara-barranquilla-heat-refuges.jpg" alt="Heat refuges in Barranquilla and the coverage curve"></td>
</tr>
<tr>
<td><sub>Populated channels and slopes in Tijuana, Playas de Rosarito and Tecate, published two days before the storm of 30 November 2026. The scoring of that report is in capybara-ews.</sub></td>
<td><sub>Heat refuges in Barranquilla for people over 60 and children under 5: hot blocks with no candidate building within 500 m, and how coverage grows with the number of refuges.</sub></td>
</tr>
</table>

### Pathogens and topology

<table>
<tr>
<td width="45%"><img src="https://media.springernature.com/lw685/springer-static/image/art%3A10.1038%2Fs41598-020-60676-1/MediaObjects/41598_2020_60676_Fig4_HTML.png" alt="Mapper network of Plasmodium falciparum cases in Guapi"></td>
<td><b>Guapi, Colombian Pacific: malaria at the scale where control happens.</b> Combining parasite genetics with case data, we defined the transmission unit served by one health facility (the area that contributes 95 % of its cases) and used topological data analysis to map the connectivity between the parasite populations circulating inside it. Our first application of TDA to pathogen data. It also sized the asymptomatic reservoir and the Pfhrp2/3 deletions that make rapid tests miss cases.<br><a href="https://doi.org/10.1038/s41598-020-60676-1">Knudson et al. 2020, <i>Scientific Reports</i></a><br><sub>Figure from the paper, CC BY 4.0.</sub></td>
</tr>
<tr>
<td><img src="https://github.com/alejandrofeged/shapesofevolution/raw/main/topological-evolution/figures/method_walkthrough.png" alt="From genomes to shape: the TDA pipeline"></td>
<td><b>The shape of evolution.</b> What persistent homology can and cannot recover from genetic-distance data, with an admissibility screen computed before any model is fitted and a detection threshold calibrated against 109 matrices with known ground truth. Applied to MalariaGEN Pf7 and <i>Arabidopsis</i>.<br><a href="https://www.biorxiv.org/content/10.1101/2026.06.18.733071v1">bioRxiv preprint</a> · in revision at <i>PLOS ONE</i> · <a href="https://github.com/alejandrofeged/shapesofevolution">code</a></td>
</tr>
</table>

<sub>Most of the data analysis and software for the Bogotá and Guapi projects was developed by Felipe González-Casabianca and Andrea Parra.</sub>

### Landscapes, fire and governance

<table>
<tr>
<td width="45%"><img src="assets/fire-heterogeneity-three-cities.jpg" alt="Vegetation heterogeneity and fires in Bogotá, Los Angeles and Mexico City"></td>
<td><b>Satellite embedding heterogeneity and wildfire size.</b> Local dispersion in 10 m AlphaEarth embeddings, measured the year before each fire, in three periurban mountain ranges. More heterogeneous vegetation goes with lower odds of a fire passing 5 ha in Bogotá and Mexico City, in every specification; in Los Angeles every specification goes the other way. The association is real and site-dependent, and the paper says plainly that it does not show heterogeneity limits spread.<br>Méndez-Atienza, Lozano Vélez, Escobedo, Feged-Rivadeneira · under review at the <i>Canadian Journal of Forest Research</i></td>
</tr>
<tr>
<td><img src="assets/eep-merge-tree.jpg" alt="Merge tree of habitat patches"></td>
<td><b>Measuring the connectivity that land-use plans promise.</b> A threshold-free method that reads ecological corridors from the merge tree of habitat quality: where patches join, how good the link is, and how strong the barrier. Applied to Bogotá's main ecological structure and to Singapore, Copenhagen, Curitiba and Lagos.<br>Feged-Rivadeneira and Escobedo · manuscript</td>
</tr>
<tr>
<td><img src="assets/brazilnut-fractal-governance.jpg" alt="Fractal dimension of governance boundaries"></td>
<td><b>Fractal governance of Brazil nut landscapes.</b> After matching on accessibility, the difference in resilience inside and outside protected areas disappears in the upper four quintiles. Governance boundaries are fractal, with a different dimension for each regime, and more irregular boundaries predict more uneven resilience inside them.<br>Lozano, Feged-Rivadeneira, Escobedo, Thomas · under review at <i>Global Environmental Change</i> · <a href="https://github.com/alejandrofeged/brazilnuts">code</a></td>
</tr>
</table>

### Democracy, media and AI

<table>
<tr>
<td width="45%"><img src="https://github.com/alejandrofeged/conflict-framing/raw/main/figures/pub_fig2_slope.png" alt="Conflict framing elasticity over time"></td>
<td><b>The conflict framing elasticity.</b> How strongly media tone reacts to conflict, across 40 countries and 872 million GDELT events: rising since 2016, fastest in hybrid regimes and flawed democracies.<br>Manuscript · <a href="https://github.com/alejandrofeged/conflict-framing">code</a></td>
</tr>
</table>

**The shape of democracy.** Topology of electoral conversation networks in sixteen elections and of asymmetric international cooperation in the GDELT record: structure that spectral measures of polarization cannot see, tested against degree-preserving and spectrum-preserving nulls. Submitted to *PNAS Nexus* · [code](https://github.com/alejandrofeged/shape-of-democracy). Builds on [Cárdenas-Sánchez et al. 2022, *Scientific Reports*](https://doi.org/10.1038/s41598-022-21861-6).

**JANUS: auditable LLM-assisted research.** A reference implementation whose validator blocks export unless every quality gate and the claim-evidence contract pass, so the contract runs in continuous integration. [Current manuscript](https://github.com/alejandrofeged/Janus/blob/main/paper/janus_peerj.pdf) · [earlier preprint](https://doi.org/10.21203/rs.3.rs-7580516/v1) · [code](https://github.com/alejandrofeged/Janus).

The multi-hazard early warning model can also be opened directly in Earth Engine [here](https://code.earthengine.google.com/?accept_repo=users/alejandrofeged/human-print).

---

## Publications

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
- Isaza Villamizar, González-Casabianca, Herrera, Rodríguez-Barraquer, Ángel, Corredor, **Feged-Rivadeneira** (2020). Políticas públicas, grandes datos, teoría de redes y COVID-19. *Desafíos* 32(2).

**Behavioural ecology**
- Wolovich, **Feged**, Evans, Green (2006). Social patterns of food sharing in monogamous owl monkeys. *American Journal of Primatology* 68, 1–12.

Full list on [Google Scholar](https://scholar.google.com/citations?user=gUOdmrkAAAAJ&hl=en).

---

## Tools

Python, R, SQL and BigQuery, Google Earth Engine, bash, LaTeX. Language-model pipelines with schema validation and CI gates. QGIS, ArcGIS, GRASS. CHIRPS, SMAP, ERA5, MODIS, Landsat, Sentinel, CMIP6, CFSv2, GFS, WeatherNext, and satellite foundation-model embeddings.

## Contact

[alejandrofeged@gmail.com](mailto:alejandrofeged@gmail.com) · [Website](https://alejandrofeged.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/alejandro-feged-b8a7121/) · [Capybara Geek Center](https://capybaracenter.blogspot.com/)
