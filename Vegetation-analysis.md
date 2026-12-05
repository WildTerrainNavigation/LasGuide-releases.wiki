# Vegetation analysis

In LasGuide 1.6.2, **Vegetation** is a tool in the [Analysis Suite](Analysis-Suite), next to **Slope** and **Depressions**. It needs a DEM, not the CREATE **Contours** tool. Opening a project adopts the DEM already in the folder, so you can press **Vegetation** without making contours from the DEM again. It writes a georeferenced picture in `analysis/vegetation.png`. The Vegetation sliders can recolour that picture, and the preview square rebuilds vegetation in the map's own colours from the project files. **Add Fight / no-go as ISOM 411 on the map** (Expert, off by default) writes the darkest band as ISOM 411. Isolated trees have no symbol number until they are checked in the field.

In 1.6.2, Tune vegetation has three density cuts: Runnable forest (405), Slow running (406), Walk (408) and Fight (410), default 30 / 60 / 85. A fixed legend above the bar always shows the four words with the ISOM code underneath in grey. When the panel is too narrow for four columns, the legend switches to two rows of two so every word stays whole. A **Green opacity** slider (default 70 %) sets how strongly the greens cover the map. The live greens now update while you drag the Tune sliders, including over the Vegetation preview and in a Compare pane showing Vegetation. After Vegetation, a line shows how much of the area is each of the four classes; the shares add up to 100.

The first screenshot below is the Tune pane in 1.6.2; the second is the **Vegetation preview** (**Map files ▾ › Vegetation preview…**). The preview does not change the saved `.omap`. For the current tool placement see [Analysis Suite](Analysis-Suite).

![The Less runnable preset](images/panel-layers-less-runnable-light.png)
*The **Less runnable** preset: markers at 18 %, 40 % and 70 %, **Green opacity** 45 %, and a line under the sliders that says how much of the area falls in each class (here about 30 % Walk). The three markers set where Slow running, Walk and Fight start. Taken from LasGuide 1.6.2 on a Linux test machine with sample data (Helsingborg). *

![The Vegetation preview with the Custom ramp option](images/vegetation-preview-ramp-1-6-2.png)
*The Vegetation preview with the **Custom ramp** option: **Light…** and **Dark…** set the two ends of the colour ramp, and **ISOM classes** is the other choice. The line at the bottom says the preview is only a picture; the saved map keeps its own splits. This preview window has its own two sliders; the three density cuts are in the Tune pane. Shown here on a sample vegetation picture. Taken from LasGuide 1.6.2 on a Linux test machine.*

The rest of this page is background on the three ISOM greens (runnability) and how a density-from-LiDAR analysis is meant to work. The Vegetation tool, the sliders and the four-word legend are in 1.6.2 (the legend since 1.5.6). Still not working: Isolated trees and Open land with scattered trees (402) on the saved map. See [Analysis Suite](Analysis-Suite) and [Proposed releases](Proposed-releases).

LasGuide looks at how *dense* the vegetation is in the first 3 meters above the ground — the layer that actually gets in a runner’s way — and turn that into the three familiar greens on an orienteering map. The official rules do not set a height cut-off. The 3 m split is common mapping practice, not an IOF rule. [1][3][4][6][7]

The Vegetation tool runs **offline**, from the LiDAR file already on your computer.

## What changes the saved map (1.5.8 and later)

Before 1.5.8, the vegetation sliders recoloured the picture and the Preview square only. **From 1.5.8, forest density and the open-land edge change the vegetation the map program draws**, and the darker vegetation bands in the `.omap`. In 1.6.1 the control you drag for that edge is **Canopy cover: drag the marker where forest starts**; it also drives the open-land edge written into the saved map. In 1.6.2, moving the three **Forest density** cuts — Runnable forest (405), Slow running (406), Walk (408) and Fight (410), default 30 / 60 / 85 — and then running **④ Build map file** gives a different saved map. Fight reaches the `.omap` only when **Add Fight / no-go as ISOM 411 on the map** is on. Reopening a run restores your vegetation settings.

Still **preview only**: **Open land with scattered trees (402)**. Open yellow on the saved map is 403. **Isolated trees** is grey with the tip **Coming in a later version**; it does not work yet. **Add Fight / no-go as ISOM 411 on the map** is saved when ticked. The Tune row’s Vegetation slider moves the three forest-density cuts and leaves the canopy-cover marker alone. A **Green opacity** slider (default 70 %) sets how strongly the greens cover the map.

Full table: [Analysis Suite](Analysis-Suite#what-changes-the-saved-map-in-158).

## The three greens, in plain words

The IOF specification (ISOM 2017-2) classifies forest by **runnability**: how much the vegetation slows you down compared with easy, open forest. It does not say “green means vegetation of such-and-such a height.” [1]

If normal running speed in open forest is taken as 100 %:

| Symbol | Name | Running speed | How it is drawn |
| --- | --- | --- | --- |
| **406** | Slow running | 60–80 % of normal | Light green |
| **407** | Slow running, good visibility | 60–80 % | North–south green stripes |
| **408** | Walk | 20–60 % | Medium green |
| **409** | Walk, good visibility | 20–60 % | Darker north–south stripes |
| **410** | Fight | less than 20 % | Dark green |

406, 408 and 410 are the low-visibility greens: dense trees or thickets you cannot see through. 407 and 409 are the undergrowth-stripe symbols: brambles, heather, low bushes or slash that slow you down but leave the visibility good. Both kinds can block a runner. Neither is defined by a height in meters. 410 can be either trees or undergrowth. [1]

The sprint specification (ISSprOM 2019-2) uses the same speed bands. It also has **411**, uncrossable vegetation, which ISOM does not. [2]

## How LasGuide detects them

A LiDAR file is a cloud of laser returns: pulses that bounced back from leaves, branches or the ground. The Vegetation tool sorts those returns into three height bands:

![Height bands LasGuide uses: ground below 0.3 m, runner-blocking vegetation from 0.3 to 3 m, and canopy at 3 m and above, with a typical runner marked at about 1.8 m](images/veg-height-bands.png)

- **Below 0.3 m** — grass, heather and ground noise. These hits are the “ground” side of the density comparison, not a green. [6]
- **0.3–3 m** — the runner-blocking band. How *dense* the returns are here, compared with the ground, is used for 406, 408 and 410, and the 407 / 409 stripes. [3][4][6][7]
- **3 m and above** — treated as canopy (the forest roof). This is for a canopy-height view, not for the greens.

**Why 3 meters, if the rules never mention it?** It is a practical default that sits in the middle of what mapping tools already do. OCAD’s published “near-ground” range for a vegetation base map is ground to 3 m, and its documented vegetation-base-map example uses 0.3–3.0 m. [3] pullauta's default settings put almost all of their weight between about 1 and 2.65 m, with only a little above that. [4] Terje Mathisen’s method treats vegetation that affects runnability as 0.3–4 m. [6] British Orienteering guidance prefers 0.2–2 m for the undergrowth that slows a runner. [7] Every serious tool puts the runnability signal in a low band that ends around 2–4 m, and treats taller returns as canopy unless the “forest” is itself a short thicket.

An optional, lightly weighted 3–5 m zone for short trees is described in the sources below. It is not a separate control in 1.5.5. [4][5][8]

## Why density, not height

A 20-meter pine stand with clean trunks and no low branches is white forest: you run at full speed. A 2-meter thicket of brambles can be fight. Canopy height alone cannot tell those two apart.

What matters is how many LiDAR pulses hit something in the 0.3–3 m band, compared with how many reach the ground. A higher share of those mid-height hits means denser undergrowth, and a darker green. [4][5][6][7]

There is no universal table that says “this many points equals 60 % running speed.” Scan density, overlapping flight lines, tree species and whether the leaves were on all change the numbers. A study that compared pullauta greens with a field-checked map found that even after local tuning, exact class agreement stayed modest, and settings that worked in one forest did not transfer cleanly to another. [8]

LasGuide 1.6.2 ships the Vegetation tool with conservative starting thresholds and sliders, so you can recolour the analysis picture for your forest and your LiDAR. The sliders are not ISOM percentages; they are a starting point you adjust. **Add Fight / no-go as ISOM 411 on the map** (Expert, off by default) can write the darkest band onto the map.

A lower split inside the band (about 0.3–1.3 m, knee to chest) can hint at 407 / 409 stripes — undergrowth that slows you but does not block the view. That follows mapper practice, not a rule in the specification. [6]

## Leaf-on or leaf-off

The IOF specifications say nothing about the season the LiDAR was flown. The file itself has no standard “leaf-on / leaf-off” flag. [1][9]

Most national programs fly **leaf-off** (winter or early spring, before the leaves come out), because that gives a better ground model and cleaner contours. The downside is that deciduous undergrowth and leafless crowns return fewer mid-height hits than a summer runner will meet, so the greens can look too open, and bare trees can be mistaken for open land. [7] Evergreen patches can also look relatively too green next to bare deciduous forest. [5]

**Leaf-on** scans can look closer to summer runnability, but a closed leafy canopy can hide the understorey, and the ground model may be weaker. [7][14]

The file’s “creation date” is only a hint, not proof of the flight date. [9] Automatically reading the survey date from point timestamps, and warning on leaf-off scans, is not a confirmed 1.5.5 control. Some national datasets also publish flight dates or a leaf-condition note:

- The US 3DEP program prefers leaf-off; leaf-on collections need prior approval. [10]
- Denmark’s national model is flown in spring, before leaf-out. [11]
- The Dutch AHN is in principle acquired from 1 December to 1 April. [12]
- Sweden’s Laserdata skog carries a per-strip date, and the Forest Agency publishes a with-or-without-leaves assessment. [13]

A field check remains the way to judge leaf-on versus leaf-off effects. LasGuide does not invent summer fight from a winter flight.

## It works offline, and it is a snapshot

All of this runs **fully offline** from the LiDAR already on your computer. No internet is needed to classify the greens.

The greens are a snapshot of the survey date. Vegetation changes through the year and from year to year. [7] A field check remains essential.

## How other tools split the bands

Figures below are from the published sources, not from LasGuide measurements. ISOM itself specifies none of these heights. [1]

| Source | Treated as ground | Runner-blocking / undergrowth | Treated as canopy |
| --- | --- | --- | --- |
| ISOM / ISSprOM | not specified | not specified (speed only) | not specified |
| OCAD Vegetation Base Map | 0–0.3 m in the published XML range | **0.3–3.0 m** (the on-screen “near-ground” range is 0–3 m) | above 3 m |
| pullauta defaults | below 0.9 m | main weight 1.0–2.65 m, light weight to 3.4 m | higher forest via roof-height settings |
| Terje Mathisen | below 0.3 m | 0.3–1.3 m (stripes); 1.3–4 m (greens) | above 4 m |
| British Orienteering guide (Hore, 2021) | below 0.2 m | 0.2–2.0 m preferred | higher cover ignored for the undergrowth template |

pullauta's defaults also allow a special-case sliver up to 5.5 m when the trees themselves are short (below 8 m). [4] Jarkko Ryyppö’s vegetation-mapping guide says mappers are “mainly interested in points about 0.5 .. 5 metres above the ground,” because that is what may get in a runner’s way. [5]

## Sources

1. International Orienteering Federation, *International Specification for Orienteering Maps* (ISOM 2017-2), Revision 6, January 2024. Official vegetation and runnability definitions. [PDF](https://www.orienteeringaustria.at/wp-content/uploads/2025/01/IOF-ISOM-2017-2-Revision-6-January-2024.pdf)
2. International Orienteering Federation, *International Specification for Sprint Orienteering Maps* (ISSprOM 2019-2), Revision 6, January 2024. Sprint equivalents, including symbol 411. [PDF](https://www.orienteeringaustria.at/wp-content/uploads/2025/01/IOF-ISSprOM-2019-2-Revision-6-January-2024.pdf)
3. OCAD, [LiDAR Point Cloud Manager](https://ocad.com/wiki/ocad/en/index.php?title=LiDAR_Point_Cloud_Manager) (“near-ground means between ground and 3 m”) and the [XML Script Lidar and DTM Import](https://ocad.com/wiki/ocad/en/index.php?title=XML_Script_Lidar_and_DTM_Import) sample, which uses a 0.30–3.00 m vegetation range.
4. pullauta, default settings in [`pullauta.default.ini`](https://github.com/karttapullautin/karttapullautin/blob/master/pullauta.default.ini) (zone heights and greenshade ratios).
5. Jarkko Ryyppö, vegetation-mapping guide (0.5–5 m rationale). German translation: [Vegetationskartierung.pdf](https://ol-in-baden.de/karten/Vegetationskartierung.pdf).
6. Terje Mathisen, *[Using Lidar point clouds for Orienteering base map generation](https://www.tmsw.no/mapping/basemap_generation.html)* (0.3 / 1.3 / 4 m classes, density shares, field calibration).
7. Martin Hore / British Orienteering, *Creating Base Map Templates in OOM from LiDAR and other Sources*, March 2021 (0.2–2.0 m undergrowth, leaf-off pitfalls). [PDF](https://www.britishorienteering.org.uk/document/e7823ecc894e5b1a55b716b381d35b12.pdf/Creating%20Base%20Map%20Templates%20in%20OOM%20from%20LiDAR%20and%20other%20Sources.v2.pdf)
8. Dušan Petrovič, *Automatically Generated Vegetation Density Maps with LiDAR Survey for Orienteering Purpose*, Proc. ICA 1, 92, 2018 (pullauta versus a field-checked map; local calibration). [PDF](https://ica-proc.copernicus.org/articles/1/92/2018/ica-proc-1-92-2018.pdf) · [doi:10.5194/ica-proc-1-92-2018](https://doi.org/10.5194/ica-proc-1-92-2018)
9. ASPRS, [LAS 1.5 specification](https://asprslas.org/latest/02.00_definition.html). There is no standard leaf-on / leaf-off field. Point GPS time is the best in-file source for the survey date; the header “file creation” day and year are the date the file was written, not necessarily the flight date.
10. USGS 3DEP: [WESM data dictionary](https://www.usgs.gov/ngp-standards-and-specifications/wesm-data-dictionary-general-attributes) and [Lidar Mapping Report](https://www.usgs.gov/ngp-standards-and-specifications/lidar-mapping-report). Leaf-off is preferred; leaf-on collections need prior approval.
11. Danish Agency for Data Supply and Infrastructure, [Danmarks Højdemodel (DHM)](https://dataforsyningen.dk/data/3931): annual airborne scans in spring, before leaf-out.
12. AHN (Netherlands): discussion of acquisition date, [Geoforum](https://geoforum.nl/t/opnamedatum-in-wfs-ahn/1123), and the [AHN3 capture specification](https://cuatro.sim-cdn.nl/ahn/uploads/AHN3_inwinning_2016-2017.pdf?cb=mczqucO7). In principle acquired 1 December–1 April.
13. Lantmäteriet, [Laserdata skog product description](https://www.lantmateriet.se/globalassets/geodata/geodataprodukter/hojddata/pb_laserdata_nedladdning_skog.pdf) (per-strip date). Skogsstyrelsen publishes a with-or-without-leaves assessment: [metadata service](https://geodpags.skogsstyrelsen.se/arcgis/rest/services/Geodataportal/GeodataportalVisaSkogligaGrunddataMetadata/MapServer).
14. R. A. Hill and N. S. Broughton, *Mapping the understorey of deciduous woodland from leaf-on and leaf-off airborne LiDAR*, NERC. [Record](https://nora.nerc.ac.uk/id/eprint/6467/). Leaf-off last returns help map the understorey; a closed leafy canopy can hide it, and a simple height cut cannot always separate lower overstorey from understorey.

See also [DEMs and pullauta](DEMs-and-pullauta), which explains how pullauta estimates vegetation from the point cloud, and why a DEM or a canopy-height model is not a substitute.
