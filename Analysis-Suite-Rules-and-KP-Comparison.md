# Analysis Suite rules and pullauta comparison

This page lists the analysis rules of each LasGuide Analysis Suite tool, the **ISOM 2017-2 (Revision 6, January 2024)** regulations for every symbol those tools use, and how **pullauta (2.15.1)** does the same step.

**Sources.** Current LasGuide desktop source (PR #74 head `966d63d`) and the next-release branch `cursor/lasguide-182-418b` (`1e9922b`); the analysis modules are the same in both. pullauta 2.15.1 source and `pullauta.default.ini`. ISOM: the official *ISOM 2017-2 Revision 6 (January 2024)* PDF. All ISOM dimensions are in mm at the scale of 1:15 000. Anything not confirmed from these sources is marked **Unknown**.

## Start of the Analysis Suite: Forest or Sprint (planned product rule)

For the next release, **one of the first questions when entering the Analysis Suite asks whether the map is a Forest map (ISOM 2017-2) or a Sprint map (ISSprOM 2019-2).**

- **Forest (ISOM):** the detailed Analysis Suite tuning described on this page is offered.
- **Sprint (ISSprOM):** the default settings are used.

This is a product rule. It is **not implemented yet** in the next-release branch checked (`analysis_suite.py` has no Forest/Sprint question). Today the map type is chosen in **Set scale and symbol set**, and it already changes some defaults: the smallest lake or pond is **500 m²** on forest map types and **100 m²** on sprint map types (`lasguide_settings.MAP_TYPES`, `water_min_area`).

The regulations below are ISOM 2017-2. Sprint maps follow ISSprOM 2019-2, which has different sizes (for example, ISSprOM 202 has a minimum length of 1.1 mm).

## Summary comparison chart

| Analysis tool | ISOM 2017-2 symbol | ISOM 2017-2 regs (short) | LasGuide rule and defaults | pullauta (pullauta) equivalent and parameters | Key differences |
|---|---|---|---|---|---|
| Generate DEM | none (bare-earth grid) | none | Built-in engine. Lowest ground return (class 2) per cell; lowest point per cell if the file has no ground class. Default cell **1 m** (0.5, 1, 2 or 3 m). Holes filled from a mean pyramid. Grids over 25,000,000 cells are coarsened. | `xyz2heightmap` (`contours.rs`): **average** of ground (class 2) and water-class points on a **2 m** grid (`2.0 × scalefactor`). | LasGuide uses the lowest ground point at 1 m; pullauta averages ground points at 2 m. |
| Hillshade | none (template image) | none | Standard hillshade, light altitude 45°. **Multidirectional** (default on): azimuths 225°, 270°, 315°, 360° with weights 0.15, 0.25, 0.40, 0.20. Off: one light from 315°. No-return voids (lakes) drawn flat. | No hillshade in pullauta 2.15.1. | Hillshade is a LasGuide feature. |
| Contours | 101, 101.1 slope line, 102, 103; knolls 109/110 | 101 line 0.14; 102 line 0.25, every fifth contour; 103 line 0.1, dashes 2.0, gaps 0.2; depression contour at least 1.1 × 0.7 (OM) with a slope line | Map contours, index contours and form lines come from pullauta. **Contour shift** `shift_m` 0 (pullauta `zoffset`), **Form line sensitivity** `form_sens` 37 (`formlinesteepness` 0.37). **Form line position** `form_pos` 50 is stored only. The **Contours** tool runs WhiteboxTools `ContoursFromRaster`. The 0.2 m detail contour template is pullauta `basemapinterval` = 0.2. LasGuide adds a 101.1 slope line to each closed depression contour. | Contours from the 2 m heightmap at 0.3 m levels, then merged. `contour_interval=5`, `indexcontours=12.5` (only when `formline=0`), `formline=2`, `formlinesteepness=0.37`, `formlineaddition=17`, `smoothing=0.7`, `curviness=1.1`, `zoffset=0`. | Same contour engine. LasGuide adds the Tune sliders, the Whitebox contour tool, the 0.2 m template and depression slope lines. |
| Slope & Cliffs | 201 Impassable cliff, 202 Cliff | 201 top line 0.35, minimum length 0.6, gap between impassable cliffs > 0.25; 202 line 0.25, minimum height 1 m, minimum length 0.6, passage between two cliffs ≥ 0.15 | Slope image from the DEM. Cells at or above the **cliff angle**, default **35°** (slider 20–60°), are highlighted. Saved cliff ticks are kept only where the ground is at least that steep, has a real ground return within 2 m, and is not within 2 m of a building or water edge (`cliff_keep.py`). Ticks are joined into lines (`CLIFF_MIN_MM = 0.9`). All cliffs are written as **202**. | `makecliffs`: pairs of ground points, vertical drop per metre. `cliff1=1.15`, `cliff2=2.0`, `cliffthin=1`, `cliffsteepfactor=0.38`, `cliffflatplace=3.5`, `cliffnosmallciffs=5.5`. Writes 2.94 m ticks. | pullauta works in metres of drop; LasGuide filters pullauta's ticks by slope angle and joins them into lines. **LasGuide's 0.9 mm minimum does not match ISOM's 0.6 mm.** |
| Depressions | 111 Small depression (112 Pit), closed depression contours | 111: minimum depth 1 m, minimum width 2 m, footprint 12 × 6 m, shall not touch other brown symbols; depression contour at least 1.1 × 0.7 (OM) | Cells of each depression found: at least **0.5 m** deep (slider 0.2–2 m) and at least **9 m²** (slider 9–200 m²). Candidates are dips narrower than a 12 m window, 9–600 m², up to 5 m deep (`landforms.py`). Written as 111. | Small closed contour loops are tested; tiny ones become dot knolls or U-depressions (`knolls=0.6`, `depression_length=181`, `decorate_depressions=0`). | Different methods: LasGuide measures depth below the filled surroundings; pullauta works from small contour loops. |
| Knolls (Contours tool) | 109 Small knoll, 110 Small elongated knoll | 109 dot ø 0.5, minimum height 1 m, footprint 7.5 × 7.5 m; 110 footprint 12 × 6 m; neither shall touch or overlap contours | Knoll sensitivity `knoll` 50 = **1.0 m** high; 100 halves the height, 0 doubles it. Length/width ≥ 2.0 gives 110. | `knolls=0.6`; small loops under 15 vertices become dot knolls (`merge.rs`). | LasGuide also writes its own 109/110/111 from the ground grid. |
| Boulders | 204 Boulder, 205 Large boulder | 204 dot ø 0.4, "should be higher than 1 m", footprint 6 m; 205 dot ø 0.6, "should be more than 2 m high", footprint 9 m | **Boulder detection is off by default** (`boulder_on: False`). Sensitivity 50 = **1.0 m**; 100 halves it (0.5 m), 0 doubles it (2.0 m). **204** from the minimum height, **205** from **2.0 m**. Footprint up to 16 m² (`boulders.py`). | No boulder detection in pullauta 2.15.1. | Boulders are a LasGuide feature. |
| Small watercourse | 305 Small crossable watercourse (304 when large) | 305 line 0.18, under 2 m wide; 304 line 0.30, over 2 m wide; both minimum length (isolated) 1 mm | Drainage on a 2 m grid (priority flood). Channel from **1 ha** catchment. 305 on level, low ground or from the solid catchment (**5 ha** default), unless the bed is steeper than 6°. 304 from max(50 ha, 25 × threshold). A class never steps down downstream. | No stream tracing. Only optional `waterclass` / `waterelevation` paint water points blue (commented out by default). | Streams are a LasGuide feature. |
| Seasonal water channel | 306 Minor/seasonal water channel | line 0.18, dashes 1.25, gaps 0.25; minimum length (isolated) two dashes (2.75 mm) | Channels from 1 ha that are not 305/304. Minimum stream length **20 m** (5–100 m), never below the ISOM minimum for an isolated line. | None. | Seasonal channels are a LasGuide feature. |
| Ponds / lakes | 301 Uncrossable body of water | blue with black bank line 0.12; minimum width (inside) 0.3; minimum area (inside) 0.55 × 0.55 | Class 9 water, no-return voids, sparse low-intensity flat returns, flat low-return lakes. Shore heights vary by at most 1.5 m. Smallest lake: **500 m²** forest, **100 m²** sprint; slider up to 20,000 m². Written as 301. | `waterclass` and `waterelevation` only, commented out by default. | LasGuide detects lakes from several LiDAR cues and filters by size. |
| Marsh | 308 Marsh | blue lines 0.1 wide, 0.3 centre to centre; minimum area 0.5 × 0.4 | Open, flat, low ground that is not water, with lost or dark returns. Sensitivity **6** of 10. Minimum area **25 m²**. | None found. | Marsh from LiDAR is a LasGuide feature. |
| Dry ditch (**proposed, not in LasGuide**) | **108 Small erosion gully** | brown dots ø 0.25, 0.45 centre to centre; minimum depth 0.5 m; minimum length (isolated) two dots (0.7 mm); **contour lines shall be broken around this symbol** | Not implemented. The 1.8.2 mockup draws dry ditches as a proposal only. | None found. | Proposed only. |
| Vegetation | 401, 402, 403, 404, 405, 406, 408, 410 (411 optional) | see the regs table; 405 is white; 406 green 30%; 408 green 60%; 410 green | Understory density = share of returns 0.5–3 m above ground among returns up to 3 m; canopy cover = share of returns above 3 m; both smoothed over about 14 m. Defaults: slow from **30**, walk from **60**, fight from **85**; canopy open edge **20**, forest edge **50**. | Height zones `zone1=1.0\|2.65\|99\|1`, `zone2=2.65\|3.4\|99\|0.1`, `zone3=3.4\|5.5\|8\|0.2`; `greenshades=0.2\|0.35\|0.5\|0.7\|1.3\|2.6\|4\|99\|99\|99\|99`; `yellowheight=0.9`, `yellowthresold=0.9`; `undergrowth=0.35`, `undergrowth2=0.56`; `medianboxsize=9`. | pullauta builds weighted green tones from height zones; LasGuide adds its own density and canopy measurement. |

## ISOM 2017-2 regulations for every symbol used

From *ISOM 2017-2 Revision 6 (January 2024)*. Dimensions in mm at 1:15 000. OM = outside measure, IM = inside measure, CC = centre to centre.

**General minimum gaps (section 3, "Minimum gaps").** In general the minimum gap of **0.15 mm** applies; it is the minimum distance between the outlines of two symbols. Between line symbols of the same colour, including outlines of area symbols, the minimum gap is **0.15 mm**, with exceptions for joins and crossings of network symbols (watercourses, roads, paths and others), crossings such as contours with earth walls or erosion gullies, and contours with earth banks. Overlap between line symbols of different colours should be avoided, but contours and cliffs should at least partly overlap, and watercourses may cross contours. The gaps of dashed and dotted lines shall never be shorter than 0.8 times the given gap.

| Code | Symbol | Drawing | Minimum size | Contour / gap rules |
|---|---|---|---|---|
| 101 | Contour | brown line 0.14; slope line 0.4 (OM) long, 0.14 wide | Standard interval 5 m (2.5 m for flat terrain). Smallest bend 0.25 CC. Contour knoll at least 0.9 × 0.6 (OM). Depression contour at least 1.1 × 0.7 (OM). Minimum height/depth should be 1 m. | A depression contour has to have at least one slope line. Contours shall be adapted or broken so they do not touch 109 or 110. |
| 101.1 | Slope line, contour | brown tick 0.4 (OM) long, 0.14 wide | — | Drawn on the lower side of a contour to clarify the slope direction; should be placed in re-entrants. LasGuide puts one on each closed depression contour, pointing downhill. |
| 102 | Index contour | brown line 0.25; height label 1.5 high | Every fifth contour | Small contour knolls and depressions are normally not drawn as index contours. |
| 103 | Form line | brown dashed line 0.1 wide; dashes 2.0; gaps 0.2; slope line 0.4 (OM) | Minimum length (non-closed): two dashes. Form line knoll or depression at least 1.1 (OM). | Only where ordinary contours are not enough; shall not be used as intermediate contours; only one form line between neighbouring contours. |
| 108 | Small erosion gully (dry ditch) | **brown dots ø 0.25, 0.45 CC** | Minimum depth 0.5 m. Minimum length (isolated): two dots (0.7 mm, footprint 10.5 m). | **Contour lines shall be broken around this symbol.** |
| 109 | Small knoll | brown dot ø 0.5 | Minimum height 1 m. Footprint 7.5 × 7.5 m. | Shall not touch or overlap contours. |
| 110 | Small elongated knoll | brown elongated dot, 0.8 × 0.4 | Minimum height 1 m. Footprint 12 × 6 m. | Shall not touch or overlap contours. |
| 111 | Small depression | brown U, 1.1 × 0.8 (OM), line 0.18 | Minimum depth 1 m, minimum width 2 m. Footprint 12 × 6 m. | Shall not touch or overlap other brown symbols. Oriented to north. |
| 112 | Pit | brown V, 0.7 × 0.8 (OM), line 0.18 | Minimum depth 1 m, minimum width 1 m. Footprint 10.5 × 12 m. | Shall not touch or overlap other brown symbols. Oriented to north. LasGuide's depression detector writes 111, not 112. |
| 201 | Impassable cliff | black top line 0.35 with tags | Minimum length 0.6 (footprint 9 m). | Gap between two impassable cliffs, or between an impassable cliff and other impassable symbols, must exceed 0.25. Should interplay with the contour lines. |
| 202 | Cliff | black line 0.25, tags optional | Minimum height 1 m. Minimum length 0.6 (footprint 9 m). | A passage between two cliffs must be at least 0.15. Should interplay with the contour lines. |
| 204 | Boulder | black dot ø 0.4 | Should be higher than 1 m. Footprint 6 m diameter (7.5 m if enlarged). | May be enlarged to 0.5 to show size differences between boulders closer than 30 m. |
| 205 | Large boulder | black dot ø 0.6 | Should be more than 2 m high. Footprint 9 m diameter (7.5 m if reduced). | May be reduced to 0.5 to show size differences between large boulders closer than 30 m. |
| 301 | Uncrossable body of water | blue 100% with black bank line 0.12 | Minimum width (inside) 0.3. Minimum area (inside) 0.55 × 0.55 (footprint 8 × 8 m). | Dominant areas may use 70% blue; small areas always full colour. |
| 302 | Shallow body of water | blue outline 0.10, blue 50% | Minimum width (inside) 0.3. Minimum area (inside) 0.7 × 0.7 (footprint 10.5 × 10.5 m); full colour 0.55 × 0.55. | Should be less than 0.5 m deep and runnable. **LasGuide writes LiDAR lakes and ponds as 301, not 302.** |
| 304 | Crossable watercourse | blue line 0.30 | More than 2 m wide. Minimum length (isolated) 1 mm (footprint 15 m). | Watercourses may cross contours. |
| 305 | Small crossable watercourse | blue line 0.18 | Less than 2 m wide. Minimum length (isolated) 1 mm (footprint 15 m). | Watercourses may cross contours. |
| 306 | Minor/seasonal water channel | blue dashed line 0.18; dashes 1.25; gaps 0.25 | Minimum length (isolated): two dashes (2.75 mm, footprint 41 m). | — |
| 307 | Uncrossable marsh | blue lines with black outline 0.12 | Minimum width: 2 lines or 0.8 (inside). | Not written by LasGuide's LiDAR marsh detector. |
| 308 | Marsh | blue lines 0.1 wide, 0.3 CC; oriented to north | Minimum area 0.5 × 0.4 (footprint 7.5 × 6 m). | Shall be combined with other symbols to show runnability and openness. At least two blue lines shall be clearly visible. |
| 310 | Indistinct marsh | blue broken lines; oriented to north | Minimum area 2.0 × 0.7 (footprint 30 × 10.5 m). | Not written by LasGuide's LiDAR marsh detector. |
| 401 | Open land | yellow 100% (or 75%) | Minimum area 0.55 × 0.55 (footprint 8 × 8 m). | — |
| 402 | Open land with scattered trees | yellow (or 75%) with white or green 60% dots ø 0.4, 0.7 CC | Minimum width 1.5 (footprint 22.5 m). Minimum area 2 × 2 (footprint 30 × 30 m). | — |
| 403 | Rough open land | yellow 50% | Minimum area 1 × 1 (footprint 15 × 15 m). | LasGuide writes its open land as 403. |
| 404 | Rough open land with scattered trees | yellow 50% with white or green 60% dots ø 0.5, 0.8 CC | Minimum width 1.5 (footprint 22.5 m). Minimum area 2.5 × 2.5 (footprint 37.5 × 37.5 m). | Used only when the scattered-trees option is on. |
| 405 | Forest | white | Minimum area 1 × 1 (footprint 15 × 15 m) for openings in screens of other colours. | Typical open forest for the particular type of terrain. |
| 406 | Vegetation: slow running | green 30% | Minimum area 1 × 1 (footprint 15 × 15 m). Minimum width 0.4 (footprint 6 m). | Running reduced to about 60–80% of normal speed. |
| 408 | Vegetation: walk | green 60% | Minimum area 0.7 × 0.7 (footprint 10.5 × 10.5 m). Minimum width 0.3 (footprint 4.5 m). | Running reduced to about 20–60% of normal speed. |
| 410 | Vegetation: fight | green | Minimum area 0.55 × 0.55 (footprint 8 × 8 m). Minimum width 0.25 (footprint 3.8 m). | Running reduced to less than about 20% of normal speed. |
| 411 | Fight / no-go (LasGuide option) | copy of 410's green fill | — | **Not an ISOM 2017-2 symbol.** LasGuide adds 411 as a copy of 410 only when "Add Fight / no-go on the map" is on. |
| 417 | Prominent large tree | green circle, 1.1 (OM), line 0.18 | Footprint 13.5 × 13.5 m. | Written by the Expert option **Isolated trees** (off by default). |

## ISOM 2017-2 dry ditch rule (108 Small erosion gully)

- **108 Small erosion gully (L):** "A small erosion gully or dry ditch."
- **Minimum depth:** 0.5 m.
- **Minimum length (isolated):** two dots (0.7 mm, footprint 10.5 m).
- **Contour lines shall be broken around this symbol.**
- **Colour:** brown.
- **Drawing:** a line of brown dots, **0.25 mm** diameter, **0.45 mm** centre to centre.

So dry ditches are **always drawn as distinct brown dots**, and they **always break the contour lines where they cross them** ("shall"). Revision history: 23.01.2022 changed the minimum from 3 to 2 dots; 20.01.2024 set the wording "Contour lines shall be broken around this symbol". By contrast, 107 Erosion gully is a single brown line (0.25 wide, minimum depth 1 m, minimum length 1.15 mm), and its contours "may" be broken for better readability.

LasGuide's own symbol set already draws 108 this way (`symbol_sets.py`: brown dots of 0.25 mm every 0.45 mm). The bundled OpenOrienteering Mapper symbol set still carries the older description ("three dots", "should be broken").

**Dry ditch detection is proposed for a later release. LasGuide has no dry-ditch output today.**

## Detailed rules by tool

### Generate DEM
- **LasGuide** (`lidar_prep.build_ground_dem`, `_finalise_dem`): the lowest class 2 ground return in each cell; if a file has no ground class, the lowest point per cell (noise classes 7 and 18 are never used). Holes are filled from a mean pyramid. Default cell size 1 m. `MAX_CELLS = 25_000_000`. Output `dem/<name>_dtm.tif`.
- **pullauta** (`contours.xyz2heightmap`): 2 m grid, cell height = average of class 2 and water-class points.
- **ISOM regs:** none; the DEM is not a map symbol.

### Hillshade
- **LasGuide** (`lidar_prep.hillshade_array`): altitude 45°. Multidirectional blends 225°, 270°, 315° and 360° with weights 0.15, 0.25, 0.4 and 0.2 (default on). Single light: 315°. Voids are drawn flat.
- **pullauta:** no hillshade stage.
- **ISOM regs:** none; the hillshade is a template image.

### Contours
- **LasGuide:** the map's contours, index contours and form lines are pullauta's output, exported as 101, 102 and 103 (`omap_export.py`). LasGuide adds a **101.1 slope line** to each closed depression contour, pointing downhill. `shift_m` (default 0, step 0.5 m) is written to pullauta `zoffset`. `form_sens` (default 37) is written to `formlinesteepness` as 0.37. `form_pos` (default 50) is stored only. In the live preview, form lines are half-interval lines kept only where the slope is under `4.0 + form_sens × 0.16` degrees. The Contours tool runs WhiteboxTools `ContoursFromRaster` with a 3-point smoothing filter. The 0.2 m detail contour template drops closed loops under 8 m and open pieces under 3 m.
- **pullauta:** `smoothing=0.7`, `curviness=1.1`, `formline=2`, `formlinesteepness=0.37`, `formlineaddition=17`, `minimumgap=30`, `dashlength=60`, `gaplength=12`, `contour_interval=5`.
- **ISOM regs:** 101, 101.1, 102 and 103 in the table above. Contour interval 5 m; every fifth contour is an index contour; form lines are dashed and are not intermediate contours; a depression contour needs at least one slope line and is at least 1.1 × 0.7 mm (OM).

### Slope & Cliffs
- **LasGuide:** slope in degrees from the DEM. A cell is a cliff when slope ≥ cliff angle. Default `cliff_deg` **35°**, slider 20–60°. Presets: Gentle 50°, Normal 35°, Rugged 25°. `cliff_keep.py` keeps a pullauta tick only when the ground under it is at least that steep, a real ground return is within 2.0 m, and no building or water edge is within 2 m. `map_drive.cliff_factor` scales pullauta `cliff1`/`cliff2` by tan(angle)/tan(35°).
- **Cliff lines** (`omap_export.CliffLines`): `CLIFF_GAP_MM = 0.25`, `CLIFF_MIN_MM = 0.9`, `CLIFF_STEP_MM = 0.2`. Every cliff is exported as untagged **202**.
- **Mismatch:** `CLIFF_MIN_MM = 0.9` does not match **ISOM 2017-2, where 201 and 202 have a minimum length of 0.6 mm**, or **ISSprOM 2019-2, where 202 has a minimum length of 1.1 mm**. The code comment calls 0.9 mm the minimum in both specifications.
- **pullauta** (`cliffs.rs`): local relief in a 7 × 7 window; pairs of ground points; limits from `cliff1` (1.15) and `cliff2` (2.0) adjusted by steepness. Tick half-length 1.47 m.
- **ISOM regs:** 201 and 202 in the table above.

### Depressions and knolls
- **LasGuide** (`landforms.py`): opening/closing with a 12 m window. Candidates from 0.25 m relief, 9–600 m², up to 5 m high or deep. Depressions kept when depth ≥ max(0.25, `dep_depth`) and area ≥ max(9, `dep_min_m2`); defaults **0.5 m** and **9 m²**; written as 111. Knoll height = 1.0 × 2^((50 − sensitivity)/50); 110 when length/width ≥ 2.0. "Small knolls, depressions, pits and gullies" (`knolls_on`, on by default) turns knolls and depressions on or off. Closed depression contours also get a 101.1 slope line.
- **pullauta:** `merge.rs` turns small loops under 15 vertices into dot knolls or U-depressions using `knolls` (0.6). `depression_length=181`, `decorate_depressions=0`.
- **ISOM regs:** 111, 112, 109, 110 and the depression contour rules of 101 in the table above. Note that ISOM 111 asks for a minimum depth of 1 m, while LasGuide's default smallest depth is 0.5 m.

### Boulders
- **LasGuide** (`boulders.py`): a candidate is a small isolated bump above the median of 16 ring samples at 3.0 m, standing at least half its height above the opened ground (5 m opening), footprint ≤ 16 m², length/width ≤ 3.0, and not within 2.0 m of a drawn cliff. Candidates from 0.5 m relief are saved. Minimum drawn height = 1.0 × 2^((50 − sensitivity)/50): 25 → 1.41 m, 50 → 1.0 m, 75 → 0.71 m, 100 → 0.5 m. "Small boulders detection, from" (default 0.8 m, off) can lower the floor. 205 from 2.0 m, otherwise 204.
- **Default:** `boulder_on: False`.
- **pullauta:** none.
- **ISOM regs:** 204 and 205 in the table above.

### Water: watercourses, seasonal channels, ponds, marsh
- **Drainage** (`stream_lines.drainage`): 2 m grid, priority flood from edges and no-data cells.
- **Thresholds:** seasonal start `stream_m2` **1 ha** (slider 0.1–50 ha); solid `solid_m2` **5 ha**.
- **Classes** (`stream_lines.classify`): 304 from max(50 ha, 25 × threshold); 305 on level low ground (slope ≤ 4°, position ≤ 0.35) from a fifth of the solid catchment, or from the solid catchment when not steep (≥ 8°) and not high (position ≥ 0.5); everything else 306. A bed ≥ 6° is not promoted. Class never drops downstream.
- **Length:** channels under **20 m** from their head are dropped; the slider is 5–100 m in 5 m steps. Isolated lines must also meet the ISOM minimum: 306 two dashes = 2.75 mm, 305/304 = 1.0 mm, at 150% size at 1:7 500 and 1:10 000. ISOM wins if the slider is lower.
- **Clean-up:** seasonal gaps bridged up to 500 m; runs along data edges cut; straight runs of 150 m or more not in a valley dropped; parallel duplicates within 35 m removed; thalweg snap and smoothing.
- **Ponds/lakes** (`water.py`): see chart. Slider stops 100 m² to 20,000 m². Written as 301.
- **Marsh** (`water.marsh_params`): sensitivity 1 to 10. At 6: slope < 4.78°, roughness < 0.37 m, height < 0.80 m, dark < 0.72, returns at most 0.47 × the expected count, canopy ≤ 1.58 m. Minimum area 25 m². Never painted on open water. Written as 308.
- **pullauta:** no stream, lake-size or marsh analysis.
- **ISOM regs:** 301, 302, 304, 305, 306, 307, 308 and 310 in the table above.

### Dry ditch (proposed)
- Not in LasGuide code on either branch checked. The mockup proposal traces dry ditches upslope from the upper end of a 306 channel where water gathers from at least 0.2 ha (Fewer), 0.15 ha (normal) or 0.1 ha (More), keeping only lines whose far end is higher than the seasonal channel. These are mockup values, not product rules.
- **ISOM regs:** 108, brown dots ø 0.25 every 0.45 CC, minimum depth 0.5 m, at least two dots when isolated, and contour lines shall be broken around it (see above).

### Vegetation
- **LasGuide** (`veg_measure.py`): density = returns 0.5–3 m / returns 0–3 m; cover = returns > 3 m / all returns; smoothed over about 14 m. A cell is vegetated when height > 0.4 m, cover > 0.02 or density > 0.02. Forest when cover ≥ forest edge (default 50); scattered trees between the open edge (default 20) and the forest edge. In forest: runnable (405) below 30, slow (406) 30–60, walk (408) 60–85, fight (410) from 85.
- **Saved map:** open land and scattered as 403; 406 under forest; 408 over walk and fight; 410 fight; 410 becomes **411** only when "Add Fight / no-go on the map" is on (off by default). With the scattered-trees option on, scattered open land becomes 404. The Expert option **Isolated trees** (off by default) draws 417. When the measured grids are missing, the export falls back to splitting pullauta's `_vege.png` tones, and pullauta's undergrowth strokes give 407/409.
- `map_drive.py` scales pullauta `greenshades` by the first density cut / 30 and `yellowthresold` by sqrt(20 / open edge).
- Presets: Open 45/75/92 with forest edge 70; Mixed 30/60/85 with 50; Dense 18/40/70 with 35.
- **pullauta:** weighted vegetation hits per height zone, green shades by threshold list, yellow from low hits, undergrowth stripes.
- **ISOM regs:** 401, 402, 403, 404, 405, 406, 408, 410, 411 and 417 in the table above.

## Open points
- `CLIFF_MIN_MM = 0.9` does not match ISOM 2017-2 (0.6 mm) or ISSprOM 2019-2 (1.1 mm).
- The Forest/Sprint question and dry ditch detection are proposals for a later release, not yet in code.
- Whether the bundled OpenOrienteering Mapper symbol set for 108 should be updated to the Revision 6 wording is **Unknown** (not decided).

## See also

[Analysis Suite](Analysis-Suite) · [Vegetation analysis](Vegetation-analysis) · [DEM generation](DEM-Generation) · [Hillshade](Hillshade) · [How LasGuide compares](How-LasGuide-Compares)
