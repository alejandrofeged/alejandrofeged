<p><img src="assets/banner.svg" alt="alejandro feged: spatial intelligence pipelines for decisions" width="100%"></p>

<p>
<a href="https://alejandrofeged.netlify.app/"><img src="assets/btn-website.svg" alt="Website" height="42"></a>
<a href="https://scholar.google.com/citations?user=gUOdmrkAAAAJ&hl=en"><img src="assets/btn-scholar.svg" alt="Google Scholar" height="42"></a>
<a href="https://orcid.org/0000-0001-8649-4213"><img src="assets/btn-orcid.svg" alt="ORCID" height="42"></a>
<a href="https://www.linkedin.com/in/alejandro-feged-b8a7121/"><img src="assets/btn-linkedin.svg" alt="LinkedIn" height="42"></a>
<a href="https://capybaracenter.blogspot.com/"><img src="assets/btn-capybara.svg" alt="Capybara Geek Center" height="42"></a>
<a href="https://supercontra.blogspot.com/"><img src="assets/btn-writing.svg" alt="supercontra (writing)" height="42"></a>
</p>

Never in history have we had so much information, and never have we failed so staggeringly to act on it.

Closing that gap is the core of my work: combining technology with stakeholder engagement on the last quarter mile of knowledge translation, the stretch where evidence either reaches the person who decides or does not. A model nobody runs, a map nobody opens and a report nobody reads are the same failure, and it is almost never a modelling failure.

Computational social scientist. Ph.D. Anthropology, Stanford. Professor and Program Director, Government and Public Transformation, Tecnológico de Monterrey, Mexico City. Founder of [Capybara Geek Center](https://capybaracenter.blogspot.com/).

**Most of the data analysis and software for the Bogotá and Guapi projects (the COVID-19 pedestrianization work in Bogotá, the spatiotemporal dynamics of malaria in Guapi and the topological data analysis of malaria in Colombia) was developed by Felipe González-Casabianca ([@minigonche](https://github.com/minigonche)) and Andrea Parra ([@ap3rg](https://github.com/ap3rg)); much of it lives in [Data-Lama](https://github.com/Data-Lama).**

<p><img src="assets/sec-work.svg" alt="01 What I work on" width="100%"></p>

**AI and the production of evidence.** What changes when language models take part in research and public reporting, and how to keep the result auditable. JANUS turns that into code: claims that cannot be traced to evidence are blocked from export, model coding is benchmarked against a human gold standard, and seeded errors test whether the gates catch what they claim to catch.

**Public policy, end to end.** Designing an intervention from data, implementing it with government, measuring it and evaluating its impact.

**Pathogen evolution and drug resistance.** How malaria parasites acquire resistance to antimalarial drugs, and the conditions under which they have repeatedly evolved it. My part is anthropological: how human movement, culture and the economy (indigenous communities, illegal armed groups, illegal mining) meet land use, deforestation and climate to create those conditions.

**Democratic erosion and public discourse.** Measures of media framing and polarization built from the GDELT event record and from electoral conversation networks in fourteen elections.

**Early warning systems, held to account.** Operational wildfire, flood and heat risk delivered as situation reports that fire brigades and municipalities use before a season rather than after it. Every report ends with binding tests that are scored in public, including when they fail.

**Method.** Calibrated detection with matched negative controls, topological data analysis, and auditability contracts for analysis pipelines. A screen is judged by what it correctly rejects.

<p><img src="assets/sec-decision.svg" alt="02 From data to decision" width="100%"></p>

<p><img src="assets/pipeline.svg" alt="Seven stages: collect, model, map and dashboard (machine); know when to stop, prioritize places, align people, decide (people)" width="100%"></p>

Most of what I build is a spatial intelligence pipeline: satellite, mobility, news and survey data turned into models, maps and dashboards that someone uses to decide. AI is now good at the first half of that chain. The second half is still human work. In the Bogotá project below, AI could have built much of the mobility pipeline and the dashboards; it could not have run the dialogue between city agencies, brought along the merchants on the streets that were pedestrianized, chosen which zones to intervene, or carried the ethical weight of decisions that touched millions of people. Knowing when to stop, and handing someone with no training in reading figures a simple output they can use, is a judgement call too.

<sub>Three end-to-end pipelines, each running from a raw signal to something a decision-maker can act on.</sub>

### End-to-end, information-based decision making in policy

**From mobile phone data to urban acupuncture: an impact evaluation design in the context of a humanitarian crisis.**

<p align="center"><img src="assets/bogota-pedestrianization-pipeline.jpg" alt="From prioritized super-spreading zones across Bogotá to the pedestrianized streets around Parque Guernica in Teusaquillo" width="100%"></p>

<sub>The pipeline for Teusaquillo, one of the three intervention zones. a) Super-spreading zones prioritized for pilots across Bogotá. b) Urban analysis and vulnerability of the high-risk zone. c) Actions by sector: pedestrianized and slow streets, risk communication, handwashing points and activities in public space. d) The city agencies that carried it out. Parra-Salazar et al., under review.</sub>

<code>mobile-phone mobility → contact networks → 13 high transmission-risk zones → urban analysis → pedestrianization with the city → difference-in-differences against control zones</code>

During the COVID-19 emergency in Bogotá we turned mobile-phone mobility data into contact networks and ranked the zones where infection was most likely to spread. With the Secretary of Health and the other city agencies involved, we analysed the 13 highest-ranked zones street by street, chose three (Teusaquillo, Engativá and Las Ferias), and from September 2021 temporarily turned streets next to parks and shops into walkable space, with risk communication and health monitoring: urban acupuncture. Against the ten remaining zones, network centrality fell in the treated zones, most in Teusaquillo; Engativá went the other way, and the paper says so.<br>
[Isaza Villamizar et al. 2020, *Desafíos*](https://doi.org/10.12804/revistas.urosario.edu.co/desafios/a.9205) (the data pipeline) · evaluation by Parra-Salazar et al., under review at the *Journal of Computational Social Science*
<br>Code, by Andrea Parra and Felipe González-Casabianca: [covid_contact_graphs](https://github.com/Data-Lama/covid_contact_graphs) (contact graphs from geolocated mobile-device data) · [covid_geoinsights_pipeline](https://github.com/Data-Lama/covid_geoinsights_pipeline) (automated mobility reports for decision makers) · [COVID-reports](https://github.com/Data-Lama/COVID-reports) (the weekly reports)

### Reading migration from space

**How armed conflict and the Venezuelan crisis shape land use, as we see it from space.**

<table>
<tr>
<td width="50%"><img src="https://journals.plos.org/plosone/article/figure/image?size=medium&id=10.1371/journal.pone.0242266.g003" alt="Geographically weighted coefficients of forced migration on anthropogenic expansion, 2006 to 2013"></td>
<td width="50%"><img src="https://journals.plos.org/plosone/article/figure/image?size=large&id=10.1371/journal.pone.0301552.g003" alt="Venezuelan migrants by municipality of Colombia, 2018 to 2021"></td>
</tr>
<tr>
<td><sub>How strongly forced migration drives the expansion of the anthropogenic footprint, by region, 2006 to 2013. Camargo et al. 2020, CC BY 4.0.</sub></td>
<td><sub>Venezuelan migrants by municipality, 2018 to 2021, estimated from social-network advertising data and set against urban growth seen in night-time lights. Silva Barbosa et al. 2024, CC BY 4.0.</sub></td>
</tr>
</table>

<code>Landsat and night-time lights (Earth Engine) → anthropogenic footprint → displacement and migration estimates → spatial econometrics</code>

- **Armed conflict.** Remote sensing of anthropogenic change from 1984 to 2013, set against forced displacement in a country with some 7 million internal migrants. Forced migration is positively related to rural-urban migration and negatively to interregional displacement, and geographically weighted regression shows the relationship changing by region and period. [Camargo et al. 2020, *PLoS ONE*](https://doi.org/10.1371/journal.pone.0242266)
- **The Venezuelan crisis.** Year-over-year urban growth from night-time imagery, migration estimated from social-network advertising data to get around underreporting and informal border crossings, and an econometric model of how migration and socioeconomic factors drive urban growth, 2018 to 2021. [Silva Barbosa et al. 2024, *PLoS ONE*](https://doi.org/10.1371/journal.pone.0301552)

### How humans move, how pathogens evolve

**Spatio-temporal analysis of genomic samples in a vulnerable region of Colombia.**

<table>
<tr>
<td width="50%"><img src="https://media.springernature.com/lw685/springer-static/image/art%3A10.1038%2Fs41598-020-60676-1/MediaObjects/41598_2020_60676_Fig2_HTML.png" alt="P. falciparum infections in Guapi by municipality or region of origin"></td>
<td width="50%"><img src="https://media.springernature.com/lw685/springer-static/image/art%3A10.1038%2Fs41598-020-60676-1/MediaObjects/41598_2020_60676_Fig4_HTML.png" alt="TDA network of the parasite population diagnosed in Guapi and the malaria transmission unit"></td>
</tr>
<tr>
<td><sub>Where infections diagnosed in Guapi came from: how people move shapes what the health post sees.</sub></td>
<td><sub>Topological (Mapper) network of the parasite population, 2014 to 2017, and the transmission unit it defines.</sub></td>
</tr>
</table>

<code>case records and travel origin → parasite genotyping → population structure → topological network → transmission unit</code>

On the Colombian Pacific coast, we combined case records, where each patient came from and parasite genetics to define the transmission unit served by one health facility (the area that contributes 95 % of its cases), and used topological data analysis to map the connectivity between the parasite populations circulating inside it. Our first application of TDA to pathogen data. It also sized the asymptomatic reservoir and the Pfhrp2/3 deletions that make rapid tests miss cases. [Knudson et al. 2020, *Scientific Reports*](https://doi.org/10.1038/s41598-020-60676-1) · <sub>figures CC BY 4.0</sub>
<br>Code, by Felipe González-Casabianca: [mapperKD](https://github.com/minigonche/mapperKD) and [tda_mapper](https://github.com/minigonche/tda_mapper), Mapper in k dimensions in R, the topological method behind the Guapi network and the TDA work on malaria in Colombia

**The larger question: drug resistance.** Our group works on the general problem of how malaria parasites acquire resistance to antimalarial drugs. Colombia and Southeast Asia are two of the few places in the world where the parasite has evolved resistance on its own. Our topological method, which combines epidemiology and bioinformatics, helped us understand how heterogeneous transmission at the local level, with endemic and epidemic places side by side, favours both clonal persistence and recombination, and we use it to characterize the conditions under which the pathogen has repeatedly evolved resistance.

My role is the anthropological part: how human movement and cultural and socioeconomic factors (indigenous communities, illegal armed groups, illegal mining) interact with the environmental context (land use, deforestation, climate) to produce the optimal conditions for pathogen evolution. It is the work of a multidisciplinary team.<br>
Code: [pathogen_study_regions_generator](https://github.com/Data-Lama/pathogen_study_regions_generator) (study regions for a pathogen over a territory) and [gee_mining_malaria](https://github.com/Data-Lama/gee_mining_malaria) (gold mining mapped from satellite imagery) in Data-Lama · [shapesofevolution](https://github.com/alejandrofeged/shapesofevolution) (what topology can and cannot recover from parasite genetic distance)


<p><img src="assets/sec-repos.svg" alt="03 Featured repositories" width="100%"></p>

<table>
<tr>
<td colspan="2" valign="top"><a href="https://github.com/Data-Lama"><img src="assets/card-data-lama.svg" alt="Data-Lama: geographical intelligence pipelines" width="100%"></a><br><b><a href="https://github.com/Data-Lama">Data-Lama</a></b> · geographical intelligence pipelines<br><sub>Pipelines built by Felipe González-Casabianca and Andrea Parra for the projects I led as principal investigator: the <a href="https://github.com/Data-Lama/covid_geoinsights_pipeline">GeoInsights pipeline</a>, contact graphs, Earth Engine analyses and situation reports for COVID-19, and the malaria and drug-resistance work in Colombia.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/alejandrofeged/Janus"><img src="assets/card-Janus.svg" alt="JANUS"></a><br><b><a href="https://github.com/alejandrofeged/Janus">Janus</a></b> · reference implementation<br><sub>A validator that blocks export unless every quality gate and the claim-evidence contract pass, so the contract can run in CI. Python.</sub></td>
<td width="50%" valign="top"><a href="https://github.com/alejandrofeged/capybara-ews"><img src="assets/card-capybara-ews.svg" alt="Capybara EWS"></a><br><b><a href="https://github.com/alejandrofeged/capybara-ews">capybara-ews</a></b> · operational model<br><sub>Multi-hazard wildfire and flood early warning in Earth Engine, with retractions and failed tests published. JavaScript.</sub></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/alejandrofeged/conflict-framing"><img src="assets/card-conflict-framing.svg" alt="Conflict Framing Elasticity"></a><br><b><a href="https://github.com/alejandrofeged/conflict-framing">conflict-framing</a></b> · manuscript and code<br><sub>How strongly media tone reacts to conflict across 40 countries, 2017 to 2026. BigQuery, Python.</sub></td>
<td valign="top"><a href="https://github.com/alejandrofeged/shape-of-democracy"><img src="assets/card-shape-of-democracy.svg" alt="The Shape of Democracy"></a><br><b><a href="https://github.com/alejandrofeged/shape-of-democracy">shape-of-democracy</a></b> · manuscript and code<br><sub>Higher-order structure in electoral conversation networks that modularity does not see, tested against degree-preserving nulls. Python.</sub></td>
</tr>
<tr>
<td valign="top"><a href="https://github.com/alejandrofeged/shapesofevolution"><img src="assets/card-shapesofevolution.svg" alt="The Shape of Evolution"></a><br><b><a href="https://github.com/alejandrofeged/shapesofevolution">shapesofevolution</a></b> · preprint and code<br><sub>What persistent homology can and cannot recover from genetic distance: simulations, a non-recombining control, MalariaGEN Pf7. Python.</sub></td>
<td valign="top"><a href="https://github.com/alejandrofeged/Capybara"><img src="assets/card-Capybara.svg" alt="Capybara TDA"></a><br><b><a href="https://github.com/alejandrofeged/Capybara">Capybara</a></b> · working code<br><sub>Where to cut a connected fuel bed: Liebig receptivity and the topology of fuel across three fire regimes. Python, Earth Engine.</sub></td>
</tr>
</table>

<sub>This account holds reference implementations and replication materials, not day-to-day development. Team code for several of the projects below lives with collaborators and partner institutions, so the commit history here is sparse by design.</sub>

<p><img src="assets/sec-highlights.svg" alt="04 Research highlights" width="100%"></p>

### Auditable AI and FAIR evidence

**JANUS: auditable LLM-assisted research.** A reference implementation whose validator blocks export unless every quality gate and the claim-evidence contract pass. The framework failed its own check first: the worked example was blocked on four of eight checks until it was corrected. [Current manuscript](https://github.com/alejandrofeged/Janus/blob/main/paper/janus_peerj.pdf) · [earlier preprint](https://doi.org/10.21203/rs.3.rs-7580516/v1) · [code](https://github.com/alejandrofeged/Janus).

**FAIR2Adapt: FAIR-by-design data for climate adaptation.** A European project that builds FAIR digital objects, an RO-Crate profile for climate adaptation and nanopublication workflows around six case studies. JANUS's provenance packaging is inspired by this work. Contributing author of *D6.1 Stocktaking report on adaptation data and knowledge needs* ([Zenodo, 10.5281/zenodo.18017945](https://doi.org/10.5281/zenodo.18017945)) · [project](https://fair2adapt-eosc.eu) · [code](https://github.com/FAIR2Adapt).

### Early warning that gets scored

**Capybara.** Wildfire, flood and heat risk for municipalities and countries, published as [situation reports](https://capybaracenter.blogspot.com/) and held to the JANUS discipline in [capybara-ews](https://github.com/alejandrofeged/capybara-ews).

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

### Topology of evolution

<table>
<tr>
<td><img src="https://github.com/alejandrofeged/shapesofevolution/raw/main/topological-evolution/figures/method_walkthrough.png" alt="From genomes to shape: the TDA pipeline"></td>
<td><b>The shape of evolution.</b> What persistent homology can and cannot recover from genetic-distance data, with an admissibility screen computed before any model is fitted and a detection threshold calibrated against 109 matrices with known ground truth. Applied to MalariaGEN Pf7 and <i>Arabidopsis</i>.<br><a href="https://www.biorxiv.org/content/10.1101/2026.06.18.733071v1">bioRxiv preprint</a> · in revision at <i>PLOS ONE</i> · <a href="https://github.com/alejandrofeged/shapesofevolution">code</a></td>
</tr>
</table>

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

### Democracy and media

<table>
<tr>
<td width="45%"><img src="https://github.com/alejandrofeged/conflict-framing/raw/main/figures/pub_fig2_slope.png" alt="Conflict framing elasticity over time"></td>
<td><b>The conflict framing elasticity.</b> How strongly media tone reacts to conflict, across 40 countries and 872 million GDELT events: rising since 2016, fastest in hybrid regimes and flawed democracies.<br>Manuscript · <a href="https://github.com/alejandrofeged/conflict-framing">code</a></td>
</tr>
</table>

**The shape of democracy.** Topology of electoral conversation networks in fourteen elections and of international cooperation in the GDELT record: higher-order structure that modularity and other spectral measures of polarization do not determine, tested against degree-preserving null models. Manuscript · [code](https://github.com/alejandrofeged/shape-of-democracy). Builds on [Cárdenas-Sánchez et al. 2022, *Scientific Reports*](https://doi.org/10.1038/s41598-022-21861-6).

The multi-hazard early warning model can also be opened directly in Earth Engine [here](https://code.earthengine.google.com/?accept_repo=users/alejandrofeged/human-print).

<p><img src="assets/sec-publications.svg" alt="05 Publications" width="100%"></p>

Twenty-four years across primate behavioural ecology, malaria in the Amazon, urban ecology, epidemic response and computational social science. The question underneath has not changed: how the behaviour of a population becomes visible in data, and what has to happen for that visibility to change a decision.

<details>
<summary><b>Selected peer-reviewed publications</b> (full list on <a href="https://scholar.google.com/citations?user=gUOdmrkAAAAJ&hl=en">Google Scholar</a>)</summary>

**Cities, ecosystems and well-being**
- Escobedo, Clerici, Staudhammer, **Feged-Rivadeneira**, Bohorquez, Tovar (2018). Trees and crime in Bogotá, Colombia: is the link an ecosystem disservice or service? *Land Use Policy* 78, 583–592.
- Camargo, Sampayo, Peña Galindo, Escobedo, Carriazo, **Feged-Rivadeneira** (2020). Exploring the dynamics of migration, armed conflict, urbanization and anthropogenic change in Colombia. *PLoS ONE* 15(11), e0242266.
- Escobedo, Bottin, Clerici, Camargo, **Feged-Rivadeneira** (2022). Evaluating the role of spatial landscape literacy in public participation processes and opinions on environmental issues and ecosystem services. *Environmental Management* 69(2), 244–257.
- Silva Barbosa, Peña-Galindo, Sampayo, Londoño-Méndez, et al. (2024). Estimating the incidence of Venezuelan migration and other socioeconomic factors on urban growth in Colombia. *PLoS ONE* 19(4), e0301552. Data and scripts: [pbtsilvab/migration_urbanization](https://github.com/pbtsilvab/migration_urbanization)

**Malaria, spatial epidemiology and genomics**
- **Feged-Rivadeneira**, Ángel, González-Casabianca, Rivera (2018). Malaria intensity in Colombia by regions and populations. *PLoS ONE* 13(9), e0203673. Data: [Malaria incidents by municipality, figshare](https://doi.org/10.6084/m9.figshare.6863780)
- Knudson, González-Casabianca, **Feged-Rivadeneira**, et al. (2020). Spatio-temporal dynamics of *Plasmodium falciparum* transmission within a spatial unit on the Colombian Pacific coast. *Scientific Reports* 10, 3756.
- Ballesteros, Muñoz, Patiño, Hernández, et al. (2021). Deciphering the introduction and transmission of SARS-CoV-2 in the Colombian Amazon Basin. *PLoS Neglected Tropical Diseases* 15(4), e0009327.
- **Feged-Rivadeneira**, Del Cairo, Vargas (2019). Demographic and epidemic transitions in peri-urban areas of Colombia: a multilevel study of malaria in San José del Guaviare. *Environment and Urbanization* 31(1), 325–348.
- **Feged-Rivadeneira**, Evans (2019). Ethnography of a parasite: a quantitative ethnographic observation of forest malaria in the Amazon basin. *Scandinavian Journal of Public Health* 47(8), 820–831.

**Scaling, networks and public decision-making**
- **Feged-Rivadeneira**, Andrade-Rivas, González-Casabianca, et al. (2022). Scaling patterns of human diseases and population size in Colombia. *Global Environmental Change* 75, 102546.
- Cárdenas-Sánchez, Sampayo, Rodríguez-Prieto, et al. (2022). A comparative framework to analyze convergence on Twitter electoral conversations. *Scientific Reports* 12, 19062. Code and data: [dcardenas11831/Twitter-elections-consensus](https://github.com/dcardenas11831/Twitter-elections-consensus)
- Isaza Villamizar, González-Casabianca, Herrera, Rodríguez-Barraquer, Ángel, Corredor, **Feged-Rivadeneira** (2020). Políticas públicas, grandes datos, teoría de redes y COVID-19. *Desafíos* 32(2).

**Behavioural ecology**
- Wolovich, **Feged**, Evans, Green (2006). Social patterns of food sharing in monogamous owl monkeys. *American Journal of Primatology* 68, 1–12.

**Reports**
- FAIR2Adapt (2025). D6.1 Stocktaking report on adaptation data and knowledge needs. Zenodo. [10.5281/zenodo.18017945](https://doi.org/10.5281/zenodo.18017945). Contributing author.

</details>

<p><img src="assets/sec-tools.svg" alt="06 Tools and links" width="100%"></p>

**Tools.** Python, R, SQL and BigQuery, Google Earth Engine, bash, LaTeX. Language-model pipelines with schema validation and CI gates. QGIS, ArcGIS, GRASS. CHIRPS, SMAP, ERA5, MODIS, Landsat, Sentinel, CMIP6, CFSv2, GFS, WeatherNext, and satellite foundation-model embeddings. FAIR digital objects, RO-Crate, PROV-O.

**Links.** [Website](https://alejandrofeged.netlify.app/) · [LinkedIn](https://www.linkedin.com/in/alejandro-feged-b8a7121/) · [Capybara Geek Center](https://capybaracenter.blogspot.com/) · Writing in Spanish at [supercontra](https://supercontra.blogspot.com/)

<p><img src="assets/remolinos-banda.jpg" alt="" width="100%"></p>
