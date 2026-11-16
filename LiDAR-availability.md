# LiDAR availability (worldwide)

The map's basemap list includes **LiDAR availability**: a simple picture of where free national LiDAR is easier to get. The legend is titled **Free LiDAR available**. This page explains how those ratings are set, how often they are updated, and which sources sit behind them.

This is LasGuide's own rough guide to *free* LiDAR, at country level. Coverage inside a country still varies (for example Alaska compared with the rest of the USA). A rating is not a promise that LasGuide can download the data for you. For the in-app finder (United States, Canada, parts of Europe and the UK), see [Finding LiDAR](Finding-LiDAR).

## Contents

- [How the ratings are checked](#how-the-ratings-are-checked)
- [How often this is updated](#how-often-this-is-updated)
- [What the colors mean](#what-the-colors-mean)
- [Ratings by region (as of November 2026)](#ratings-by-region-as-of-november-2026)
  - [Europe](#europe)
  - [North America](#north-america)
  - [South America](#south-america)
  - [Asia](#asia)
  - [Australia and New Zealand](#australia-and-new-zealand)
  - [Pacific](#pacific)
  - [Africa and the Middle East](#africa-and-the-middle-east)
  - [Antarctica and the Southern Ocean](#antarctica-and-the-southern-ocean)
- [See also](#see-also)

## How the ratings are checked

The colors come from a table shipped with the app (`grades.json`, dated November 2026), not from a live internet check.

- Countries LasGuide already downloads from, or had on its download list, are graded from those official programs: the United States (USGS 3DEP), Canada (NRCan and LidarBC), Sweden, Finland, Denmark, the Netherlands, Switzerland, France, Norway, Germany (North Rhine-Westphalia and Bavaria) and the United Kingdom (Scotland and England).
- A few other well-known open national programs are graded from their public pages: Great Britain, Spain, Estonia, Poland, New Zealand, plus Germany and Australia as **Fair** (regional only).
- Where LiDAR is known to exist but access and coverage have not been checked enough, the grade is **Unknown**, not a guess.
- No country is graded **Poor** yet.
- Every other country is **Not assessed**.

Each graded country in the app can store a program name and a source link. Those links are in the tables below. In the current app they are not shown when you click the map; this page is the place to read them.

## How often this is updated

The map does **not** refresh itself. Opening the app does not re-download or re-score countries. A rating changes only when LasGuide edits the table and ships a new version.

The November 2026 table's links were not all re-checked when that build was made. The South America sources in the section below were opened and confirmed on 11 November 2026. The plan from here is: at each desktop release, re-check the existing source links (a simple check that the page still responds); do a deeper look when a grade is reported wrong, or when a new country is added. The table will keep an "as of" month.

If a grade looks wrong, the source page is the authority — check it before relying on the color.

## What the colors mean

| Grade | Meaning |
|---|---|
| **Excellent** | Open, free LiDAR point clouds for (almost) the whole country from one national source |
| **Good** | Free LiDAR for most of the country, or national coverage with lower point density or older data |
| **Fair** | Patchy or regional: some states, provinces or cities have free LiDAR, many areas have none |
| **Poor** | Little free LiDAR known (this grade is not used for any country yet) |
| **Unknown** | Some LiDAR is known to exist, but it has not been checked enough to grade |
| **Not assessed** | Not looked at yet. In the app these countries have a light dashed outline. |

## Ratings by region (as of November 2026)

The list below is the same 177 countries and territories as the in-app map. The outlines come from [Natural Earth 1:110m Admin 0 – Countries](https://www.naturalearthdata.com/) (public domain). Smaller places that are not in that basemap are not listed here.

Regions follow Natural Earth's continents, with two practical groupings for this page: UN/Natural Earth **Western Asia** is listed with **Africa and the Middle East**, and Oceania is split into **Australia and New Zealand** and the **Pacific**. North America includes Central America, the Caribbean and Greenland.

Programme links here are the ones bundled with the app, unless a note says they were confirmed later (South America, 11 November 2026). Not every link is re-checked for each release. Countries not yet looked at are **Not assessed**, with source **Checks coming soon**.

| Region | Countries | Excellent | Good | Fair | Poor | Unknown | Not assessed |
|---|---|---|---|---|---|---|---|
| Europe | 39 | 6 | 5 | 1 | 0 | 9 | 18 |
| North America | 18 | 0 | 1 | 1 | 0 | 0 | 16 |
| South America | 13 | 0 | 0 | 0 | 0 | 0 | 13 |
| Asia | 29 | 0 | 0 | 0 | 0 | 1 | 28 |
| Australia and New Zealand | 2 | 0 | 1 | 1 | 0 | 0 | 0 |
| Pacific | 5 | 0 | 0 | 0 | 0 | 0 | 5 |
| Africa and the Middle East | 69 | 0 | 0 | 0 | 0 | 0 | 69 |
| Antarctica and the Southern Ocean | 2 | 0 | 0 | 0 | 0 | 0 | 2 |
| **Total** | **177** | **6** | **7** | **3** | **0** | **10** | **151** |

### Europe

39 countries and territories.

| Country | Grade | Source |
|---|---|---|
| Albania | Not assessed | Checks coming soon |
| Austria | Unknown | Per state; open terrain models known, point clouds not checked (no source link in the app) |
| Belarus | Not assessed | Checks coming soon |
| Belgium | Unknown | Flanders and Wallonia each publish elevation data; not checked (no source link in the app) |
| Bosnia and Herz. | Not assessed | Checks coming soon |
| Bulgaria | Not assessed | Checks coming soon |
| Croatia | Not assessed | Checks coming soon |
| Czechia | Unknown | ČÚZK national ALS; open access not checked (no source link in the app) |
| Denmark | Excellent | Danmarks Højdemodel (DHM) point cloud, Datafordeler ([dataforsyningen.dk](https://dataforsyningen.dk/)) |
| Estonia | Good | Estonian Land Board (Maa- ja Ruumiamet) ALS point clouds ([geoportaal.maaamet.ee](https://geoportaal.maaamet.ee/)) |
| Finland | Excellent | National Land Survey of Finland laser scanning data ([maanmittauslaitos.fi](https://www.maanmittauslaitos.fi/en)) |
| France | Good | IGN LiDAR HD (national program, still filling in) ([geoservices.ign.fr/lidarhd](https://geoservices.ign.fr/lidarhd)) |
| Germany | Fair | Per state (Länder); several publish open point clouds, others do not ([adv-online.de](https://www.adv-online.de/)) |
| Greece | Not assessed | Checks coming soon |
| Hungary | Not assessed | Checks coming soon |
| Iceland | Unknown | Partial coverage; not checked (no source link in the app) |
| Ireland | Unknown | Partial coverage (OPW, GSI); not checked (no source link in the app) |
| Italy | Unknown | National and regional LiDAR exists; open access not checked (no source link in the app) |
| Kosovo | Not assessed | Checks coming soon |
| Latvia | Unknown | LĢIA ALS; not checked (no source link in the app) |
| Lithuania | Unknown | National ALS; open access not checked (no source link in the app) |
| Luxembourg | Not assessed | Checks coming soon |
| Moldova | Not assessed | Checks coming soon |
| Montenegro | Not assessed | Checks coming soon |
| Netherlands | Excellent | Actueel Hoogtebestand Nederland (AHN) ([ahn.nl](https://www.ahn.nl/)) |
| North Macedonia | Not assessed | Checks coming soon |
| Norway | Excellent | Kartverket Nasjonal detaljert høydemodell (hoydedata.no) ([hoydedata.no](https://hoydedata.no/)) |
| Poland | Good | GUGiK national ALS point clouds (ISOK and later) ([geoportal.gov.pl](https://www.geoportal.gov.pl/)) |
| Portugal | Not assessed | Checks coming soon |
| Romania | Not assessed | Checks coming soon |
| Russia | Not assessed | Checks coming soon |
| Serbia | Not assessed | Checks coming soon |
| Slovakia | Not assessed | Checks coming soon |
| Slovenia | Unknown | National LiDAR 2011–2015 (ARSO); not checked (no source link in the app) |
| Spain | Good | IGN/CNIG PNOA-LiDAR (national, lower density) ([centrodedescargas.cnig.es](https://centrodedescargas.cnig.es/)) |
| Sweden | Excellent | Lantmäteriet Laserdata Nedladdning, skog ([lantmateriet.se](https://www.lantmateriet.se/)) |
| Switzerland | Excellent | swisstopo swissSURFACE3D ([swisstopo.admin.ch](https://www.swisstopo.admin.ch/)) |
| Ukraine | Not assessed | Checks coming soon |
| United Kingdom | Good | Environment Agency National LiDAR Programme (England); Scotland and Wales have their own portals ([environment.data.gov.uk/survey](https://environment.data.gov.uk/survey)) |

**French Guiana** is drawn as part of France on this map, so it currently appears **Good**. That follows the country outlines, not a separate check of Guiana LiDAR. IGN LiDAR HD is a metropolitan France program.

### North America

18 countries and territories, including Central America, the Caribbean and Greenland. Apart from the United States and Canada, these are **Not assessed**. Checks coming soon.

| Country | Grade | Source |
|---|---|---|
| Bahamas | Not assessed | Checks coming soon |
| Belize | Not assessed | Checks coming soon |
| Canada | Fair | NRCan CanElevation / HRDEM point clouds; British Columbia LidarBC ([open.canada.ca](https://open.canada.ca/)) |
| Costa Rica | Not assessed | Checks coming soon |
| Cuba | Not assessed | Checks coming soon |
| Dominican Rep. | Not assessed | Checks coming soon |
| El Salvador | Not assessed | Checks coming soon |
| Greenland | Not assessed | Checks coming soon |
| Guatemala | Not assessed | Checks coming soon |
| Haiti | Not assessed | Checks coming soon |
| Honduras | Not assessed | Checks coming soon |
| Jamaica | Not assessed | Checks coming soon |
| Mexico | Not assessed | Checks coming soon |
| Nicaragua | Not assessed | Checks coming soon |
| Panama | Not assessed | Checks coming soon |
| Puerto Rico | Not assessed | Checks coming soon |
| Trinidad and Tobago | Not assessed | Checks coming soon |
| United States of America | Good | USGS 3D Elevation Program (3DEP); Alaska is mostly IfSAR, not LiDAR ([USGS 3DEP](https://www.usgs.gov/3d-elevation-program)) |

### South America

13 countries and territories. The app still paints the whole of South America as **Not assessed** (except French Guiana, which is drawn as part of France — see the note under Europe). Brazil and several of its neighbours do have free public LiDAR in places. The sources below were confirmed on 11 November 2026. They are for you to download yourself and open in LasGuide; the Find LiDAR button does not fetch them yet.

A future app update may grade Brazil and Uruguay **Fair** (patchy or city-level, not a national program). That change is not in the current app.

| Country | Grade | Source |
|---|---|---|
| Argentina | Not assessed | Not assessed in the app. Argentina's Instituto Geográfico Nacional publishes free 5 m elevation models, but they are photogrammetric DEMs, not LiDAR point clouds: [IGN — Modelos digitales de elevación](https://www.ign.gob.ar/NuestrasActividades/Geodesia/ModeloDigitalElevaciones/Busqueda). A nationwide free LiDAR point-cloud program was not confirmed. Checks coming soon for a proper grade. |
| Bolivia | Not assessed | Checks coming soon |
| Brazil | Not assessed | Not assessed in the app. Regional sources confirmed 11 November 2026 — see the Brazil notes below: [zenodo.org/records/7689909](https://zenodo.org/records/7689909) · [AWS Open Data: PMSP LiDAR](https://registry.opendata.aws/pmsp-lidar/) · [OpenTopography: São Paulo 2017](https://portal.opentopography.org/datasetMetadata?otCollectionID=OT.062020.31983.1) · [cartografia.salvador.ba.gov.br](https://cartografia.salvador.ba.gov.br/orientacoes/) · [urbanismo.niteroi.rj.gov.br/biblioteca](https://urbanismo.niteroi.rj.gov.br/biblioteca) |
| Chile | Not assessed | Not assessed in the app. Research-site source confirmed 11 November 2026 — see the Chile notes below: [doi.org/10.5880/fidgeo.2022.002](https://doi.org/10.5880/fidgeo.2022.002) |
| Colombia | Not assessed | Checks coming soon |
| Ecuador | Not assessed | Checks coming soon |
| Falkland Is. | Not assessed | Checks coming soon |
| Guyana | Not assessed | Checks coming soon |
| Paraguay | Not assessed | Checks coming soon |
| Peru | Not assessed | Checks coming soon |
| Suriname | Not assessed | Checks coming soon |
| Uruguay | Not assessed | Not assessed in the app. Regional sources confirmed 11 November 2026 — see the Uruguay notes below: [sig.montevideo.gub.uy/lidar-2024.html](https://sig.montevideo.gub.uy/lidar-2024.html) · [catalogodatos.gub.uy — LiDAR Vergara](https://catalogodatos.gub.uy/dataset/ministerio-de-transporte-y-obras-publicas-lidar-vergara) |
| Venezuela | Not assessed | Checks coming soon |

#### Brazil

There is no national open LiDAR program covering the whole country. What exists is regional: city surveys and research strips.

| Area | What it is | Link (confirmed 11 Nov 2026) |
|---|---|---|
| Brazilian Amazon (research strips) | INPE EBA airborne LiDAR transects, 2016–2018, about 12.5 km by 300 m strips (about 5,900 km² in total, not a national map). Classified point clouds on Zenodo, CC BY 4.0. | [zenodo.org/records/7689909](https://zenodo.org/records/7689909) |
| São Paulo (city) | Prefeitura de São Paulo / GeoSampa M3DC 2017 LiDAR. Full-density LAZ and Entwine tiles on the AWS Open Data Registry, and the same survey on OpenTopography. The AWS registry lists the license as GPL-3.0; read the license before you reuse it. | [AWS Open Data: PMSP LiDAR](https://registry.opendata.aws/pmsp-lidar/) · [OpenTopography: São Paulo 2017](https://portal.opentopography.org/datasetMetadata?otCollectionID=OT.062020.31983.1) |
| Salvador, Bahia | Municipal cartography site describes classified LAS point-cloud downloads by map sheet, plus terrain and surface models. Confirm the license on the site. | [cartografia.salvador.ba.gov.br](https://cartografia.salvador.ba.gov.br/orientacoes/) |
| Niterói, Rio de Janeiro | The municipal SIGeo page states that the city's air survey and laser-scanning data are free to download. Confirm the file format and license on the site. | [urbanismo.niteroi.rj.gov.br/biblioteca](https://urbanismo.niteroi.rj.gov.br/biblioteca) |

#### Uruguay

| Area | What it is | Link (confirmed 11 Nov 2026) |
|---|---|---|
| Department of Montevideo | Intendencia de Montevideo LiDAR 2024, published as open data. Classified LAZ in 871 grid sheets (ground, vegetation, buildings, water). | [sig.montevideo.gub.uy/lidar-2024.html](https://sig.montevideo.gub.uy/lidar-2024.html) |
| Vergara, Treinta y Tres | Ministry of Transport and Public Works 2017 survey, 1 point per m², 1 km tiles. Uruguayan open-data license. | [catalogodatos.gub.uy — LiDAR Vergara](https://catalogodatos.gub.uy/dataset/ministerio-de-transporte-y-obras-publicas-lidar-vergara) |

Uruguay also publishes a nationwide 2.5 m digital terrain model, but that product is photogrammetric, not a LiDAR point cloud.

#### Chile

| Area | What it is | Link (confirmed 11 Nov 2026) |
|---|---|---|
| Four Coastal Cordillera research sites | EarthShape project airborne LiDAR (Pan de Azúcar, Santa Gracia, La Campana, Nahuelbuta), 2008–2020. Open research point clouds and derived terrain/surface models — small project sites, not country coverage. | [doi.org/10.5880/fidgeo.2022.002](https://doi.org/10.5880/fidgeo.2022.002) |

No national open point-cloud download was confirmed in this check.

#### Argentina

Argentina's Instituto Geográfico Nacional publishes free 5 m elevation models, but they are photogrammetric DEMs, not LiDAR point clouds: [IGN — Modelos digitales de elevación](https://www.ign.gob.ar/NuestrasActividades/Geodesia/ModeloDigitalElevaciones/Busqueda). A nationwide free LiDAR point-cloud program was not confirmed. **Checks coming soon** for a proper grade.

#### Other South American countries

Bolivia, Colombia, Ecuador, Guyana, Paraguay, Peru, Suriname, Venezuela and the Falkland Islands remain **checks coming soon**. No national open airborne LiDAR program for these was confirmed in this check. City or research sets may exist; they will be added here only after a source page and a usable download have been confirmed.

### Asia

29 countries and territories. Japan is **Unknown**. The rest are **Not assessed**. Checks coming soon.

| Country | Grade | Source |
|---|---|---|
| Afghanistan | Not assessed | Checks coming soon |
| Bangladesh | Not assessed | Checks coming soon |
| Bhutan | Not assessed | Checks coming soon |
| Brunei | Not assessed | Checks coming soon |
| Cambodia | Not assessed | Checks coming soon |
| China | Not assessed | Checks coming soon |
| India | Not assessed | Checks coming soon |
| Indonesia | Not assessed | Checks coming soon |
| Iran | Not assessed | Checks coming soon |
| Japan | Unknown | GSI elevation data; LiDAR point clouds not checked (no source link in the app) |
| Kazakhstan | Not assessed | Checks coming soon |
| Kyrgyzstan | Not assessed | Checks coming soon |
| Laos | Not assessed | Checks coming soon |
| Malaysia | Not assessed | Checks coming soon |
| Mongolia | Not assessed | Checks coming soon |
| Myanmar | Not assessed | Checks coming soon |
| Nepal | Not assessed | Checks coming soon |
| North Korea | Not assessed | Checks coming soon |
| Pakistan | Not assessed | Checks coming soon |
| Philippines | Not assessed | Checks coming soon |
| South Korea | Not assessed | Checks coming soon |
| Sri Lanka | Not assessed | Checks coming soon |
| Taiwan | Not assessed | Checks coming soon |
| Tajikistan | Not assessed | Checks coming soon |
| Thailand | Not assessed | Checks coming soon |
| Timor-Leste | Not assessed | Checks coming soon |
| Turkmenistan | Not assessed | Checks coming soon |
| Uzbekistan | Not assessed | Checks coming soon |
| Vietnam | Not assessed | Checks coming soon |

### Australia and New Zealand

2 countries.

| Country | Grade | Source |
|---|---|---|
| Australia | Fair | Geoscience Australia ELVIS (mostly towns and coasts) ([elevation.fsdf.org.au](https://elevation.fsdf.org.au/)) |
| New Zealand | Good | LINZ New Zealand elevation program ([linz.govt.nz](https://www.linz.govt.nz/)) |

### Pacific

5 countries and territories on the in-app map (Melanesia in Natural Earth). All are **Not assessed**. Checks coming soon.

| Country | Grade | Source |
|---|---|---|
| Fiji | Not assessed | Checks coming soon |
| New Caledonia | Not assessed | Checks coming soon |
| Papua New Guinea | Not assessed | Checks coming soon |
| Solomon Is. | Not assessed | Checks coming soon |
| Vanuatu | Not assessed | Checks coming soon |

### Africa and the Middle East

69 countries and territories: the African continent, plus Natural Earth's **Western Asia** (including Turkey, the Caucasus, the Arabian Peninsula, the Levant and Cyprus). All are **Not assessed**. Checks coming soon.

| Country | Grade | Source |
|---|---|---|
| Algeria | Not assessed | Checks coming soon |
| Angola | Not assessed | Checks coming soon |
| Armenia | Not assessed | Checks coming soon |
| Azerbaijan | Not assessed | Checks coming soon |
| Benin | Not assessed | Checks coming soon |
| Botswana | Not assessed | Checks coming soon |
| Burkina Faso | Not assessed | Checks coming soon |
| Burundi | Not assessed | Checks coming soon |
| Cameroon | Not assessed | Checks coming soon |
| Central African Rep. | Not assessed | Checks coming soon |
| Chad | Not assessed | Checks coming soon |
| Congo | Not assessed | Checks coming soon |
| Côte d'Ivoire | Not assessed | Checks coming soon |
| Cyprus | Not assessed | Checks coming soon |
| Dem. Rep. Congo | Not assessed | Checks coming soon |
| Djibouti | Not assessed | Checks coming soon |
| Egypt | Not assessed | Checks coming soon |
| Eq. Guinea | Not assessed | Checks coming soon |
| Eritrea | Not assessed | Checks coming soon |
| eSwatini | Not assessed | Checks coming soon |
| Ethiopia | Not assessed | Checks coming soon |
| Gabon | Not assessed | Checks coming soon |
| Gambia | Not assessed | Checks coming soon |
| Georgia | Not assessed | Checks coming soon |
| Ghana | Not assessed | Checks coming soon |
| Guinea | Not assessed | Checks coming soon |
| Guinea-Bissau | Not assessed | Checks coming soon |
| Iraq | Not assessed | Checks coming soon |
| Israel | Not assessed | Checks coming soon |
| Jordan | Not assessed | Checks coming soon |
| Kenya | Not assessed | Checks coming soon |
| Kuwait | Not assessed | Checks coming soon |
| Lebanon | Not assessed | Checks coming soon |
| Lesotho | Not assessed | Checks coming soon |
| Liberia | Not assessed | Checks coming soon |
| Libya | Not assessed | Checks coming soon |
| Madagascar | Not assessed | Checks coming soon |
| Malawi | Not assessed | Checks coming soon |
| Mali | Not assessed | Checks coming soon |
| Mauritania | Not assessed | Checks coming soon |
| Morocco | Not assessed | Checks coming soon |
| Mozambique | Not assessed | Checks coming soon |
| N. Cyprus | Not assessed | Checks coming soon |
| Namibia | Not assessed | Checks coming soon |
| Niger | Not assessed | Checks coming soon |
| Nigeria | Not assessed | Checks coming soon |
| Oman | Not assessed | Checks coming soon |
| Palestine | Not assessed | Checks coming soon |
| Qatar | Not assessed | Checks coming soon |
| Rwanda | Not assessed | Checks coming soon |
| S. Sudan | Not assessed | Checks coming soon |
| Saudi Arabia | Not assessed | Checks coming soon |
| Senegal | Not assessed | Checks coming soon |
| Sierra Leone | Not assessed | Checks coming soon |
| Somalia | Not assessed | Checks coming soon |
| Somaliland | Not assessed | Checks coming soon |
| South Africa | Not assessed | Checks coming soon |
| Sudan | Not assessed | Checks coming soon |
| Syria | Not assessed | Checks coming soon |
| Tanzania | Not assessed | Checks coming soon |
| Togo | Not assessed | Checks coming soon |
| Tunisia | Not assessed | Checks coming soon |
| Turkey | Not assessed | Checks coming soon |
| Uganda | Not assessed | Checks coming soon |
| United Arab Emirates | Not assessed | Checks coming soon |
| W. Sahara | Not assessed | Checks coming soon |
| Yemen | Not assessed | Checks coming soon |
| Zambia | Not assessed | Checks coming soon |
| Zimbabwe | Not assessed | Checks coming soon |

### Antarctica and the Southern Ocean

2 entries on the in-app map. Both are **Not assessed**. Checks coming soon.

| Country | Grade | Source |
|---|---|---|
| Antarctica | Not assessed | Checks coming soon |
| Fr. S. Antarctic Lands | Not assessed | Checks coming soon |

## See also

[Finding LiDAR](Finding-LiDAR) · [How US LiDAR download works](Finding-and-Downloading-US-LiDAR) · [Getting started](Getting-Started)
