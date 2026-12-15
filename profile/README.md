<p><img src="assets/data-lama.svg" alt="Data-Lama: geographical intelligence pipelines" width="100%"></p>

**Data-Lama builds geographical intelligence pipelines: raw mobility, contact, satellite and epidemiological data turned into maps, indicators and reports that a decision maker can act on the same week.**

We started during the COVID-19 emergency in Colombia. Every week from July to December 2020 the pipeline drafted national and subnational mobility reports from Facebook mobility data and case counts; the team reviewed and finished them, and they went to decision makers and to a public site. In Bogotá, contact networks built from anonymized mobile-device data ranked the zones where infection was most likely to spread, and the city used that ranking to choose where to pedestrianize streets as urban acupuncture; the same graphs measured what changed afterwards against control zones. The methods then travelled to malaria and dengue: study regions for a pathogen over a territory, and satellite maps of gold mining for the malaria work.

### Malaria and drug resistance

Behind the malaria repositories is the broader problem the group works on: how malaria parasites acquire resistance to antimalarial drugs. Colombia and Southeast Asia are two of the few places in the world where the parasite has evolved resistance on its own. Our topological data analysis, which brings epidemiology and bioinformatics together, helped us understand how heterogeneous transmission at the local level, with endemic and epidemic places side by side, favours both clonal persistence and recombination, and we use it to characterize the conditions under which the pathogen has repeatedly evolved resistance.

The anthropological side of the work, led by Alejandro Feged-Rivadeneira, asks how human movement and cultural and socioeconomic factors (indigenous communities, illegal armed groups, illegal mining) interact with the environment (land use, deforestation, climate) to create the conditions in which the pathogen evolves. It is the work of a multidisciplinary team.

### What is here

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Data-Lama/covid_geoinsights_pipeline"><img src="assets/covid_geoinsights_pipeline.svg" alt="covid_geoinsights_pipeline"></a><br><b><a href="https://github.com/Data-Lama/covid_geoinsights_pipeline">covid_geoinsights_pipeline</a></b><br><sub>Facebook mobility and case data to maps, effective reproductive number, alerts and weekly report templates for Colombian decision makers.</sub></td>
<td width="50%" valign="top"><a href="https://github.com/Data-Lama/covid_contact_graphs"><img src="assets/covid_contact_graphs.svg" alt="covid_contact_graphs"></a><br><b><a href="https://github.com/Data-Lama/covid_contact_graphs">covid_contact_graphs</a></b><br><sub>Contacts between anonymized devices (5 m, 2 minutes), daily contact graphs per study polygon, network attributes and difference-in-differences intervention analyses.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Data-Lama/COVID-reports"><img src="assets/COVID-reports.svg" alt="COVID-reports"></a><br><b><a href="https://github.com/Data-Lama/COVID-reports">COVID-reports</a></b><br><sub>The weekly national and subnational mobility reports, July to December 2020.</sub></td>
<td width="50%" valign="top"><a href="https://github.com/Data-Lama/reports"><img src="assets/reports.svg" alt="reports"></a><br><b><a href="https://github.com/Data-Lama/reports">reports</a></b><br><sub>The React website that published the current report and the archive.</sub></td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/Data-Lama/pathogen_study_regions_generator"><img src="assets/pathogen_study_regions_generator.svg" alt="pathogen_study_regions_generator"></a><br><b><a href="https://github.com/Data-Lama/pathogen_study_regions_generator">pathogen_study_regions_generator</a></b><br><sub>Study regions for a pathogen over a territory: dengue, malaria, river basins, mobility flows.</sub></td>
<td width="50%" valign="top"><a href="https://github.com/Data-Lama/gee_mining_malaria"><img src="assets/gee_mining_malaria.svg" alt="gee_mining_malaria"></a><br><b><a href="https://github.com/Data-Lama/gee_mining_malaria">gee_mining_malaria</a></b><br><sub>Earth Engine classifier that maps gold-mining areas, for the malaria work.</sub></td>
</tr>
</table>

### Papers

COVID-19 in Colombia, from these pipelines:

- Isaza Villamizar, González-Casabianca, Herrera, Rodríguez-Barraquer, Ángel, Corredor, Feged-Rivadeneira (2020). Políticas públicas, grandes datos, teoría de redes y COVID-19. *Desafíos* 32(2). [doi:10.12804/revistas.urosario.edu.co/desafios/a.9205](https://doi.org/10.12804/revistas.urosario.edu.co/desafios/a.9205)
- González-Casabianca, Feged, Ángel, Corredor (2020). Reporte de situación: movilidad y COVID-19 en Colombia (Situation report: mobility and COVID-19 in Colombia). SSRN working paper [3621769](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3621769)
- Feged-Rivadeneira, González-Casabianca, Parra-Salazar, et al. (2022). Using Big Data and Network Theory to Inform Decision-making on COVID-19 in Bogotá. *Research Square* preprint, not peer reviewed. [doi:10.21203/rs.3.rs-2148358/v1](https://doi.org/10.21203/rs.3.rs-2148358/v1)
- Parra-Salazar et al. The impact evaluation of the Bogotá pedestrianization pilots (contact-network centrality, difference-in-differences against control zones). Under review at the *Journal of Computational Social Science*.

Malaria, transmission and parasite evolution, by the same team (no paper from the pathogen and mining code yet):

- Knudson, González-Casabianca, Feged-Rivadeneira, et al. (2020). Spatio-temporal dynamics of *Plasmodium falciparum* transmission within a spatial unit on the Colombian Pacific Coast. *Scientific Reports* 10, 3756. [doi:10.1038/s41598-020-60676-1](https://doi.org/10.1038/s41598-020-60676-1)
- Feged-Rivadeneira, Ángel, González-Casabianca, Rivera (2018). Malaria intensity in Colombia by regions and populations. *PLoS ONE* 13(9), e0203673. [doi:10.1371/journal.pone.0203673](https://doi.org/10.1371/journal.pone.0203673) · data: [figshare](https://doi.org/10.6084/m9.figshare.6863780)
- Feged-Rivadeneira, González-Casabianca, Cárdenas Ramírez, Ángel, Corredor (2026). Scope and limits of genetic distance topology: evidence from malaria. *bioRxiv* preprint, in revision at *PLOS ONE*. [doi:10.1101/2026.06.18.733071](https://doi.org/10.1101/2026.06.18.733071) · code: [shapesofevolution](https://github.com/alejandrofeged/shapesofevolution)

### Who

Data-Lama is Felipe González-Casabianca ([@minigonche](https://github.com/minigonche)) and Andrea Parra ([@ap3rg](https://github.com/ap3rg)), with contributions from [@ChaosDonkey06](https://github.com/ChaosDonkey06) and [@samueltof](https://github.com/samueltof). The research projects behind this code were led by Alejandro Feged-Rivadeneira ([@alejandrofeged](https://github.com/alejandrofeged)) as principal investigator; he brought Felipe and Andrea onto them, and the three have worked together for years.

<p><img src="https://raw.githubusercontent.com/alejandrofeged/alejandrofeged/main/assets/remolinos-banda.jpg" alt="" width="100%"></p>
