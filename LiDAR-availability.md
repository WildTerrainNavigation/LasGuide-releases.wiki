# LiDAR availability (worldwide)

The map's basemap list includes **LiDAR availability**: a simple picture of where free national LiDAR is easier to get. The legend is titled **Free LiDAR available**. This page explains how those ratings are set, how often they are updated, and which sources sit behind them.

This is LasGuide's own rough guide to *free* LiDAR, at country level. Coverage inside a country still varies (for example Alaska compared with the rest of the USA). A rating is not a promise that LasGuide can download the data for you. For the in-app finder (United States and Canada), see [Finding LiDAR](Finding-LiDAR).

## How the ratings are checked

The colours come from a table shipped with the app (`grades.json`, dated November 2026), not from a live internet check.

- Countries LasGuide already downloads from, or had on its 1.4.8 download list, are graded from those official programmes: the United States (USGS 3DEP), Canada (NRCan and LidarBC), Sweden, Finland, Denmark, the Netherlands, Switzerland, France and Norway.
- A few other well-known open national programmes are graded from their public pages: Great Britain, Spain, Estonia, Poland, New Zealand, plus Germany and Australia as **Fair** (regional only).
- Where LiDAR is known to exist but access and coverage have not been checked enough, the grade is **Unknown**, not a guess.
- No country is graded **Poor** yet.
- Every other country is **Not assessed**.

Each graded country in the app can store a programme name and a source link. Those links are in the table below. In the current app they are not shown when you click the map; this page is the place to read them.

## How often this is updated

The map does **not** refresh itself. Opening the app does not re-download or re-score countries. A rating changes only when LasGuide edits the table and ships a new version.

The November 2026 table's links were not all re-checked when that build was made. The South America sources in the section below were opened and confirmed on 11 November 2026. The plan from here is: at each desktop release, re-check the existing source links (a simple check that the page still responds); do a deeper look when a grade is reported wrong, or when a new country is added. The table will keep an "as of" month.

If a grade looks wrong, the source page is the authority — check it before relying on the colour.

## What the colours mean

| Grade | Meaning |
|---|---|
| **Excellent** | Open, free LiDAR point clouds for (almost) the whole country from one national source |
| **Good** | Free LiDAR for most of the country, or national coverage with lower point density or older data |
| **Fair** | Patchy or regional: some states, provinces or cities have free LiDAR, many areas have none |
| **Poor** | Little free LiDAR known (this grade is not used for any country yet) |
| **Unknown** | Some LiDAR is known to exist, but it has not been checked enough to grade |
| **Not assessed** | Not looked at yet. In the app these countries have a light dashed outline. |

## Ratings in the current app (as of November 2026)

Programme links here are the ones bundled with the app. Not every link is re-checked for each release.

| Country | Grade | Programme (as cited in the app) | Source |
|---|---|---|---|
| Sweden | Excellent | Lantmäteriet Laserdata Nedladdning, skog | [lantmateriet.se](https://www.lantmateriet.se/) |
| Finland | Excellent | National Land Survey of Finland laser scanning data | [maanmittauslaitos.fi](https://www.maanmittauslaitos.fi/en) |
| Denmark | Excellent | Danmarks Højdemodel (DHM) point cloud, Datafordeler | [dataforsyningen.dk](https://dataforsyningen.dk/) |
| Netherlands | Excellent | Actueel Hoogtebestand Nederland (AHN) | [ahn.nl](https://www.ahn.nl/) |
| Switzerland | Excellent | swisstopo swissSURFACE3D | [swisstopo.admin.ch](https://www.swisstopo.admin.ch/) |
| Norway | Excellent | Kartverket Nasjonal detaljert høydemodell (hoydedata.no) | [hoydedata.no](https://hoydedata.no/) |
| United States | Good | USGS 3D Elevation Program (3DEP); Alaska is mostly IfSAR, not LiDAR | [USGS 3DEP](https://www.usgs.gov/3d-elevation-program) |
| France | Good | IGN LiDAR HD (national programme, still filling in) | [geoservices.ign.fr/lidarhd](https://geoservices.ign.fr/lidarhd) |
| Great Britain | Good | Environment Agency National LiDAR Programme (England); Scotland and Wales have their own portals | [environment.data.gov.uk/survey](https://environment.data.gov.uk/survey) |
| Spain | Good | IGN/CNIG PNOA-LiDAR (national, lower density) | [centrodedescargas.cnig.es](https://centrodedescargas.cnig.es/) |
| Estonia | Good | Estonian Land Board (Maa- ja Ruumiamet) ALS point clouds | [geoportaal.maaamet.ee](https://geoportaal.maaamet.ee/) |
| Poland | Good | GUGiK national ALS point clouds (ISOK and later) | [geoportal.gov.pl](https://www.geoportal.gov.pl/) |
| New Zealand | Good | LINZ New Zealand elevation programme | [linz.govt.nz](https://www.linz.govt.nz/) |
| Canada | Fair | NRCan CanElevation / HRDEM point clouds; British Columbia LidarBC | [open.canada.ca](https://open.canada.ca/) |
| Germany | Fair | Per state (Länder); several publish open point clouds, others do not | [adv-online.de](https://www.adv-online.de/) |
| Australia | Fair | Geoscience Australia ELVIS (mostly towns and coasts) | [elevation.fsdf.org.au](https://elevation.fsdf.org.au/) |
| Austria | Unknown | Per state; open terrain models known, point clouds not checked | — |
| Belgium | Unknown | Flanders and Wallonia each publish elevation data; not checked | — |
| Italy | Unknown | National and regional LiDAR exists; open access not checked | — |
| Czechia | Unknown | ČÚZK national ALS; open access not checked | — |
| Slovenia | Unknown | National LiDAR 2011–2015 (ARSO); not checked | — |
| Ireland | Unknown | Partial coverage (OPW, GSI); not checked | — |
| Iceland | Unknown | Partial coverage; not checked | — |
| Latvia | Unknown | LĢIA ALS; not checked | — |
| Lithuania | Unknown | National ALS; open access not checked | — |
| Japan | Unknown | GSI elevation data; LiDAR point clouds not checked | — |

**French Guiana** is drawn as part of France on this map, so it currently appears **Good**. That follows the country outlines, not a separate check of Guiana LiDAR. IGN LiDAR HD is a metropolitan France programme.

## Checks coming soon

These countries are **Not assessed** in the current app. Until they are looked at properly, treat them as **checks coming soon** — there is no grade and no source list in the app yet.

**South America:** Argentina, Bolivia, Brazil, Chile, Colombia, Ecuador, Guyana, Paraguay, Peru, Suriname, Uruguay, Venezuela, and the Falkland Islands. (See the findings below; they are not in the app table yet.)

**Everywhere else** not named in the table above is also not assessed yet, including most of Africa, Asia, the Middle East, Central America and the Pacific. Mexico and other Latin American countries outside the list above are in this group too.

## South America and Brazil

Brazil and several of its neighbours do have free public LiDAR in places. The app still paints the whole of South America as **Not assessed** (except French Guiana, as noted above). The sources below were confirmed on 11 November 2026. They are for you to download yourself and open in LasGuide; the Find LiDAR button does not fetch them yet.

A future app update may grade Brazil and Uruguay **Fair** (patchy or city-level, not a national programme). That change is not in the current app.

### Brazil

There is no national open LiDAR programme covering the whole country. What exists is regional: city surveys and research strips.

| Area | What it is | Link (confirmed 11 Nov 2026) |
|---|---|---|
| Brazilian Amazon (research strips) | INPE EBA airborne LiDAR transects, 2016–2018, about 12.5 km by 300 m strips (about 5,900 km² in total, not a national map). Classified point clouds on Zenodo, CC BY 4.0. | [zenodo.org/records/7689909](https://zenodo.org/records/7689909) |
| São Paulo (city) | Prefeitura de São Paulo / GeoSampa M3DC 2017 LiDAR. Full-density LAZ and Entwine tiles on the AWS Open Data Registry, and the same survey on OpenTopography. The AWS registry lists the licence as GPL-3.0; read the licence before you reuse it. | [AWS Open Data: PMSP LiDAR](https://registry.opendata.aws/pmsp-lidar/) · [OpenTopography: São Paulo 2017](https://portal.opentopography.org/datasetMetadata?otCollectionID=OT.062020.31983.1) |
| Salvador, Bahia | Municipal cartography site describes classified LAS point-cloud downloads by map sheet, plus terrain and surface models. Confirm the licence on the site. | [cartografia.salvador.ba.gov.br](https://cartografia.salvador.ba.gov.br/orientacoes/) |
| Niterói, Rio de Janeiro | The municipal SIGeo page states that the city's air survey and laser-scanning data are free to download. Confirm the file format and licence on the site. | [urbanismo.niteroi.rj.gov.br/biblioteca](https://urbanismo.niteroi.rj.gov.br/biblioteca) |

### Uruguay

| Area | What it is | Link (confirmed 11 Nov 2026) |
|---|---|---|
| Department of Montevideo | Intendencia de Montevideo LiDAR 2024, published as open data. Classified LAZ in 871 grid sheets (ground, vegetation, buildings, water). | [sig.montevideo.gub.uy/lidar-2024.html](https://sig.montevideo.gub.uy/lidar-2024.html) |
| Vergara, Treinta y Tres | Ministry of Transport and Public Works 2017 survey, 1 point per m², 1 km tiles. Uruguayan open-data licence. | [catalogodatos.gub.uy — LiDAR Vergara](https://catalogodatos.gub.uy/dataset/ministerio-de-transporte-y-obras-publicas-lidar-vergara) |

Uruguay also publishes a nationwide 2.5 m digital terrain model, but that product is photogrammetric, not a LiDAR point cloud.

### Chile

| Area | What it is | Link (confirmed 11 Nov 2026) |
|---|---|---|
| Four Coastal Cordillera research sites | EarthShape project airborne LiDAR (Pan de Azúcar, Santa Gracia, La Campana, Nahuelbuta), 2008–2020. Open research point clouds and derived terrain/surface models — small project sites, not country coverage. | [doi.org/10.5880/fidgeo.2022.002](https://doi.org/10.5880/fidgeo.2022.002) |

No national open point-cloud download was confirmed in this check.

### Argentina

Argentina's Instituto Geográfico Nacional publishes free 5 m elevation models, but they are photogrammetric DEMs, not LiDAR point clouds: [IGN — Modelos digitales de elevación](https://www.ign.gob.ar/NuestrasActividades/Geodesia/ModeloDigitalElevaciones/Busqueda). A nationwide free LiDAR point-cloud programme was not confirmed. **Checks coming soon** for a proper grade.

### Other South American countries

Bolivia, Colombia, Ecuador, Guyana, Paraguay, Peru, Suriname, Venezuela and the Falkland Islands remain **checks coming soon**. No national open airborne LiDAR programme for these was confirmed in this check. City or research sets may exist; they will be added here only after a source page and a usable download have been confirmed.

## See also

[Finding LiDAR](Finding-LiDAR) · [Finding and Downloading US LiDAR](Finding-and-Downloading-US-LiDAR) · [Getting Started](Getting-Started)
