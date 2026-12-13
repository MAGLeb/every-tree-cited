# Every-Tree-Cited

Team portfolio for **GenAI for Good: Cities Edition 2026**, use case *Green Infrastructure AI Assistant, Skopje*.

We propose an open-source assistant on GENIE.AI that turns permits, plans and drawings into proposed Green Cadastre updates. Every value keeps its source page and quote, code does the calculations and map matching, and an authorised expert approves each change.

| | Role | Background |
|---|---|---|
| **Gleb Maksimov** | Project Lead, AI Engineer | 8 years in software and machine learning, LLM systems in production; founder of MagLab, Belgrade |
| **Olga Gommershtadt** | Data Engineer (GIS) | Head of GIS; MSc in Geoinformatics (Salzburg) and Environmental Sciences; urban vegetation and heat |
| **Konstantin Melnik** | Domain and Stakeholder Lead | PhD in hydrology; 28 papers and a monograph on human impact on urban water; 12+ years of consulting, including KPMG |

## Most relevant work

### 1. An open-model system that cites every answer (2026)
Our solution to the challenge's technical assessment. One open 2.5-billion-parameter model reads 161 city data files in more than 15 formats, from scanned maps and PDF reports to spreadsheets, GIS layers, LiDAR and building models, and answers 600 questions on buildings and energy, greening and transport. The model reads and plans; code does the arithmetic and spatial checks; every answer names the file and the place it came from. It stays within 15 model calls and 12,000 generated tokens per question and runs on a 6 GB laptop GPU. The same split, the model reads and code computes, is the core of our Skopje design.

The code goes to the organisers for the technical review; we plan to publish it under Apache-2.0 after the review.

### 2. Trees and urban greenery, from the ground and from space (Olga Gommershtadt)
- **Belgrade's vegetation from satellite images, 2024–2026:** NDVI analysis of 70 Sentinel-2 images, seasonal dynamics of tree and grass cover, vegetation stress in hot summers.
  - [What three years of satellite images say about Belgrade's vegetation](https://medium.com/@olgagommershtadt/%D1%87%D1%82%D0%BE-%D1%82%D1%80%D0%B8-%D0%BB%D0%B5%D1%82%D0%B0-%D1%81%D0%BF%D1%83%D1%82%D0%BD%D0%B8%D0%BA%D0%BE%D0%B2%D1%8B%D1%85-%D1%81%D0%BD%D0%B8%D0%BC%D0%BA%D0%BE%D0%B2-%D0%B3%D0%BE%D0%B2%D0%BE%D1%80%D1%8F%D1%82-%D0%BE-%D1%80%D0%B0%D1%81%D1%82%D0%B8%D1%82%D0%B5%D0%BB%D1%8C%D0%BD%D0%BE%D1%81%D1%82%D0%B8-%D0%B1%D0%B5%D0%BB%D0%B3%D1%80%D0%B0%D0%B4%D0%B0-eb324447ccd2) (Medium, in Russian)
  - [Belgrade's green cover in crisis: how a June heatwave stripped the city's vegetation](https://newpolis.media/belgrades-green-cover-in-crisis-how-a-june-heatwave-stripped-the-citys-vegetation/) (New Polis, 2025)
  - [Urban heat and green infrastructure: lessons from Belgrade's record summer](https://newpolis.media/urban-heat-and-green-infrastructure-lessons-from-belgrades-record-summer/) (New Polis, 2025)
  - Syrova V.I., Gommershtadt O.M. [Analysis of the green framework of the City of Belgrade and its contribution to urban environmental comfort](https://www.elibrary.ru/item.asp?id=80520831) (conference paper, 2025)
- **Tree inventories with drones, 2018–2019:** on 39 forest plots the team recorded every tree's species, trunk diameter and height, and compared them with crowns and heights from UAV point clouds, in a UK–Russian project funded by the British Council. [Definition of forest feature types in Yakutia and the Kola Peninsula using UAV data](http://conf.rse.geosmis.ru/files/books/2019/7636.htm) (2019, in Russian)
- Maps and cartography: [Behance](https://www.behance.net/olyagommers)

### 3. Winning city and environmental data hackathons (Gleb Maksimov, 2021)
- **Leaders of Digital Transformation, Moscow: 1st of 100 teams.** Led the team and built a recommendation system for public libraries. [Code](https://github.com/MAGLeb/hackaton-2021-recsys)
- **Emergency DataHack: 1st place.** River water-level forecasting for the emergencies ministry. [Code](https://github.com/ITMO-NSS-team/emergency_datahack_nss). Published as Sarafanov M., Borisova Y., Maslyaev M., Revin I., Maksimov G., Nikitin N.O. [Short-term river flood forecasting using composite models and automated machine learning: the case study of Lena River](https://www.mdpi.com/2073-4441/13/24/3482), *Water* 13(24), 3482 (2021).

### 4. How cities change their environment (Konstantin Melnik)
PhD thesis (Russian Academy of Sciences, 2015): human impact on water ecosystems in Moscow, Berlin, London and Paris. Selected papers:
- World-wide urbanization impact assessment on annual runoff and water quality. *Izvestiya RAN, Geographical Series* (2022)
- Impact of urban areas on global water ecosystems. *Izvestiya of the Russian Geographical Society* 152(5), 58–67 (2020)
- Landscapes impact assessment on water ecosystems: Berlin, London, Moscow, Paris. *Geology, Geography and Global Energy* 1(64), 62–72 (2017)

## Other work

### Gleb Maksimov
- **MagLab, Belgrade (2026):** three AI products taken from the first client conversation to production. In GradoLead nothing reaches a client before a person approves it; Kvasir loads a restaurant chain's daily sales, invoices and bank records into one database and answers questions in plain language.
- **EleutherAI (2025–2026):** cut processing of 13,800 research papers from 720 hours to 3; built a 17 GB knowledge graph with vector search.
- **FEDOT**, open-source AutoML framework ([code](https://github.com/nccr-itmo/FEDOT)): Nikitin N.O., Vychuzhanin P., Polonskaia I.S., Maksimov G., Revin I., Barabanova I.V. [Automated evolutionary approach for the design of composite machine learning pipelines](https://doi.org/10.1016/j.future.2021.08.022), *Future Generation Computer Systems* (2022). [arXiv](https://arxiv.org/abs/2106.15397)
- [worldbytouch](https://github.com/MAGLeb/worldbytouch): 3D-printable tactile maps generated from elevation data.
- [Google Scholar](https://scholar.google.com/citations?hl=en&user=oVuKEhwAAAAJ) · [GitHub](https://github.com/MAGLeb)

### Olga Gommershtadt
- Gommershtadt O. et al. [Modeling technology for assessment of summer thermal comfort conditions of an Arctic city on microscale: application for the City of Apatity](https://doi.org/10.1007/978-3-030-16091-3_10). *Springer Geography, Smart and Sustainable Cities*, 66–75 (2020)
- Gommershtadt O. et al. [Modeling of summer thermal comfort conditions of Arctic city on microscale](https://meetingorganizer.copernicus.org/EMS2017/EMS2017-733.pdf). *EMS Annual Meeting Abstracts* 14 (2017)
- Ground and remote methods of canopy tree cover studies in the Kola Peninsula (2019); using UAV data for horizontal structure of northern forests (2019); modern geoecological state of Murmansk (2018)
- GIS analysis of green areas in 100 cities (Skolkovo, 2019); QGIS courses and webinars (Cartetika, since 2021)

### Konstantin Melnik
- Estimation of water ecological pressure in Central Russia. *Izvestiya RAN, Geographical Series* 85(3), 325–340 (2021)
- The influence of urban landscapes on water ecosystems in Europe. *Izvestiya RAN, Geographical Series* 3, 78–87 (2019)
- Specific features of the formation of water flow and pollution export from agricultural, forest, and urbanized landscapes. *Water Resources* 46(S1), 137–144 (2019)
- The contribution of natural-climatic and anthropogenic factors to changes in the volume of water resources. *Use and Protection of Natural Resources in Russia* 4, 3–6 (2018)
- The influence of urbanized landscapes on the annual runoff of the Spree, Thames, Moscow and Seine rivers. *Water Problems: Science and Technologies* 1, 7–18 (2018)
- Human impact assessment on the area of the Moscow River basin. *Water Resources* 44(1), 1–11 (2017)
- Hydrology and human impact assessment: formation, methods, results. *Izvestiya RAN, Geographical Series* 2, 8–23 (2017)
- Human impact assessment on Moscow River runoff. Monograph, MAKS Press, 168 pp. (2015)
- Runoff transformation under the effect of landscape changes in the Moscow region. *Water Resources and the Regime of Water Bodies* 42(2), 159–169 (2015)
- Further papers on hydraulic engineering impact on water resources (2015) and runoff change from landscape transformation (2014)
