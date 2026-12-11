# Features and settings

A reference for every main feature in LasGuide: what it does, how the app handles it, and the settings (default and range).

LasGuide is a desktop app for making orienteering base maps from LiDAR, free for non-commercial use. Site: [lasguide.app](https://lasguide.app).

**Three rules that are easy to miss**

1. **Most analysis settings are written into the saved map** (`.omap` / `.ocd`) when you next **Make map** / **④ Build map file**: forest **density**, **Canopy cover** (the marker where forest starts, which also drives the open-land edge), **Green opacity**, **cliff angle**, **marsh sensitivity** (0 removes marsh from the last run), **knoll sensitivity**, the **Small knolls** and **Form lines** check boxes, the **Templates** choices, the Water tool (**Seasonal streams from**, **Solid streams from**, minimum stream length, smallest lake), **boulder detection** when it is on, **Add Fight / no-go as ISOM 411**, and **Keep small vegetation**. **Rough open land with scattered trees (404)** is saved too: 404 on rough open land (403), 402 only on open land (401). Details: [Analysis Suite](Analysis-Suite#what-changes-the-saved-map) · [The workflow](Workflow#7-tune-the-layers).
2. Controls that have no engine yet are greyed and tip **Coming in a later version**: **Form line position**, **Extra contours**, and **Add the roofs found in the points to OpenStreetMap's buildings**. They do not work yet. **Boulder detection** and **Isolated trees** (Expert, 417) work and are off to start.
3. **Buildings come from OpenStreetMap**, from **② Extract map data**. LasGuide does not pick buildings out of the LiDAR points. (Settings › Map defaults has an experimental, Expert-only box that paints building blocks onto the map image; it is not saved in the `.omap`.)

For a short walk-through, see the [Help Guide](Help-Guide) and [the workflow](Workflow). Terms are in the [glossary](Glossary).

---

## Find LiDAR

**What it does.** Opens **Find LiDAR for an area** so you can pick a place, see public datasets, and download the LAS/LAZ files you need.

**How it is handled.** The finder has three steps: **1 Search or select**, **2 Choose your data**, **3 Download**. You search a place, draw a box (**Draw area**) or use a park outline, optionally add a buffer, then press **Continue to choose your data**. LasGuide queries the public catalogues for that box and lists matching datasets. You pick one (on US data you may also pick a quality level), then **Download the files**. Files land in a local folder and are added as input. You can also skip the finder and drop files you already have onto the window, or use **Files › Open files…**. **Files › Work offline** skips network lookups.

**Sources.** The in-app countries list (and the Find LiDAR tip) names:

- **United States:** USGS
- **Canada:** NRCan; **British Columbia:** LidarBC
- **In the app:** Sweden, Finland, Denmark, Switzerland, France, Germany (NRW, Bavaria, Brandenburg), the UK, Latvia, Estonia, Luxembourg, Czechia and Poland
- **Official pages** (linked, not a one-click download): the Netherlands, Norway, New Zealand and Rhineland-Palatinate

Coverage and licences are the data owner's, not LasGuide's. Some services need you to accept their terms in a browser.

### Livelox

The finder always shows a **Livelox events** box on step 1. After you set an area, the title is **Livelox events in this area**; after a park pick it is **Livelox events near this park**. Events near the box are listed, grouped by year (up to 200). Empty states: **Pick or draw an area to see Livelox events here.** / **Loading Livelox events…** / **Livelox events unavailable offline.** Livelox is a hint that orienteers already use the place; it is not a LiDAR source.

### Park outline

**Show parks** draws park outlines on the finder map. **Use park outline** sets the search area to the picked park (instead of a hand-drawn box). **Clear** removes the area.

### Find LiDAR settings

| Setting | Default | Range / choices | Notes |
|---|---|---|---|
| **Add a buffer around the area** | Off; amount **100 m** | 0–5000 m, spinbox step 50 m | Expands the park or drawn box so edge tiles are included. |
| **1 Search or select** / **2 Choose your data** / **3 Download** | Step 1 | — | The three finder steps. |
| Buttons | — | **Search**, **Draw area**, **Clear**, **Show parks**, **Use park outline**, **Continue to choose your data**, **Download the files**, **‹ Back**, **‹ Change area**, **Retry the search**, **Retry the download**, **Close**, **Cancel** | Retry appears if a search or download fails. |

**Tips.** Draw the area first, then Continue — the dataset list stays empty until there is a box. A 100 m buffer is usually enough. Prefer a recent, higher quality-level dataset when several cover the same box. You can close the finder and use files you already have.

---

## Extract map data (②)

**What it does.** Downloads OpenStreetMap roads, paths, buildings and water for the selected area, and shows them on the map.

**How it is handled.** One download for the current selection, saved with the project. It is skippable (the hint in the app says you can skip it). Buildings on the later map come from this OSM download, not from LiDAR. **Extracted** opacity on the map (default 60) only affects how strongly those lines show on screen.

**Settings.** No extra sliders on this step. **Extracted** opacity: default **60**, range **0–100** (display only).

**Tips.** Run it before **Make map** if you want roads and buildings in the `.omap`. If you skip it, you can still build terrain and vegetation from LiDAR alone.

---

## LiDAR analysis (③) — run progress

**What it does.** In Expert mode this is **③ LiDAR analysis** (in Simple mode the same work is inside **Make map**). The left **Run progress** chips show each preparation step: **Info**, **Reproject**, **Merge**, **Crop**, **Hillshade**, **Map terrain**, **Map**.

**How it is handled.** LasGuide prepares the LAS/LAZ tiles, then runs the map program on each 2×2 km tile and merges the pictures. In Expert mode the app **pauses** when the LiDAR work is done so you can review layers and analysis tools; you then press **④ Build map file**. In Simple mode it continues and writes the `.omap` for you. **Pause** / **Resume** / **Stop** apply while a run is in progress.

### Info

Reads each file: point count, CRS and units. Nothing is rewritten. Use it to confirm feet vs metres and that ground class 2 is present. The Info / CRS window lists each file. **Count point classes** is a **button** (not a tick): it counts classes in the selected file when you press it. **Show center in OpenStreetMap** opens the tile’s centre in a browser. In Expert mode the same window also has **Check alignment on map**, **Use extent for crop**, and a change-area button. If ground points are stored in unusual classes (for example 19 or 20), the CRS check can offer **Choose classes…** so you can mark them as ground.

### Reproject

**Default: on.** Converts the points to UTM in metres when the file is in feet, lat/lon, or another non-UTM CRS. The map program expects metres in a UTM zone. The data stay on their own datum (NAD83 stays NAD83). Leave this on unless the files are already UTM metres.

### Merge

**Default: off.** Optionally merges overlapping or adjacent files before the map run. Leave off for normal tiled downloads; turn on only if you have a reason to combine files first.

### Crop

**Default: off** as a run-progress step. You can also crop on the map with **Crop**, **Clear crop**, **Undo crop** (dashed box). Cropping limits work to your area so unused points are not processed. A crop is required before some later steps that need a defined box.

### Hillshade (run step)

**Default: off.** Writes a shaded-relief image as part of the run. You can also build a hillshade yourself with **CREATE › Hillshade** or as a side-effect of **Generate DEM**.

| Setting | Default | Range / choices |
|---|---|---|
| Grid size (shared with **Generate DEM**) | **1.0 m** | **0.5**, **1.0**, **2.0**, **3.0** m |
| **Multidirectional (softer shadows)** | **On** | On / off |
| Cores (shared with the map run) | Suggested: about one less than your CPU, also capped at about 2 GB of RAM per process | 1 to your CPU count. Label: **Using N of M cores**. |

### Map terrain (DEM step)

This chip is the **DEM** step, labelled **Map terrain**. **Default: off.** When **Make a DEM after each run (expert DEM step)** is ticked, LasGuide writes a GeoTIFF ground grid and its hillshade after the map is made. This is separate from pressing **Generate DEM** yourself.

| Setting | Default | Range |
|---|---|---|
| **Make a DEM after each run (expert DEM step)** | Off | On / off |
| Grid size | Same as Hillshade, **1.0 m** | 0.5 / 1.0 / 2.0 / 3.0 m |

### Map

**Default: on** (`Run the map program` is ticked). This is the main mapping step: each tile is sent to the map program, then the tile pictures are merged. **Re-process tiles that already have a map** (default **off**) forces tiles that already have a result to be made again; otherwise they are skipped.

---

## Analysis tools

These are in the **Layers ▾** picker at the top of the right panel (Expert mode). There is no tool row under the steps any more. In a short window (about 1024 × 540) the picker sits in the panel's header strip. The one blue button reads **Generate DEM** until a DEM exists, then **Make map**. With Expert mode off, **Analysis ▾** says **Switch to Expert for analysis tools**. In Expert mode the Analysis menu waits for the same moment as the row.

Pressing a tool opens its own panel: the tool's name, only its controls, and Run / Show pinned at the top. **All layers** brings back every layer, with a tick and a state (Done, Computing, Queued, Off, Stale, Failed or Not run yet).

Most tools write a layer you can turn on in **Layers**. They help you **read** the ground. Forest density, canopy, cliffs, marsh, knolls, streams, lakes and boulders also change the saved map, as the tables below say. **Advanced ▾** Whitebox parameters (smoothing iterations, the contours interval, the cliff threshold, and the streams catchment) write tool output files. They do not change symbols in the saved `.omap` by themselves.

### Generate DEM

Builds a bare-ground elevation grid (DTM) from class 2 (and related ground) points, plus a hillshade, as a GeoTIFF. It does **not** start a map run.

| Setting | Default | Range |
|---|---|---|
| Grid size | **1.0 m** | 0.5, 1.0, 2.0, 3.0 m (same box as Hillshade) |

**Tip.** A 1 m grid is the usual start. Use 0.5 m on a small, dense area; 2–3 m on a very large one if you only need a quick look.

### Hillshade (CREATE)

Same grid size and **Multidirectional (softer shadows)** as above. Needs a DEM (Generate DEM, or the expert DEM step).

### Contours (CREATE)

Builds contour lines from the DEM with **WhiteboxTools** (`ContoursFromRaster`). Shows a **WBT** mark. Needs WhiteboxTools downloaded and a DEM.

**Interval** choices on the expert land / contours controls include **1, 2, 2.5, 5, 10** m. The map **type** still sets the interval used in the saved map (5 m forest, 2.5 m sprint) — see [Scale and symbol sets](#scale-and-symbol-sets).

### Advanced ▾

Header in the app: **Whitebox tools · Expert mode**. These need a DEM first (status: **Needs a DEM – press Generate DEM**), and most need WhiteboxTools. **Vegetation** is built-in and does not use WhiteboxTools.

**Relief:** Smoothed contours, Slope, Knolls & depressions, Terrain shape (geomorphons), Cliff candidates, Openness, Ruggedness (TRI), Multiscale TPI, Multi-direction hillshade. Since 1.6.5 **Openness** is made by LasGuide from the DEM itself, with no paid Whitebox extension.

**Vegetation & water:** Vegetation (built-in), Canopy height, Streams & drainage.

| Shared Advanced setting | Default | Range |
|---|---|---|
| **Smooth** (iterations) | **3** | **1–10** |

### Slope

A slope layer from the DEM, for finding steep ground, cliffs and earthbanks. **Cliffs sensitivity** (default 50, 0–100) and **Min. slope (deg)** (default **35**, **20–60**) control how the **Cliffs** preview is drawn. The cliff angle (the slope that counts as a cliff) is also written into the saved map; the slider and the Expert field stay in step. **Show cliffs** default is off.

### Depressions

Highlights pits, knolls and small hollows. Pairs with the landform sliders. **Knoll sensitivity** reaches the map program, and the **Small knolls** and **Form lines** check boxes are saved in the `.omap`.

| Setting | Default | Range | Written to the saved map? |
|---|---|---|---|
| **Small knolls, depressions, pits and gullies** (on) | On | On / off | **Saved in the `.omap`**. |
| **Knoll sensitivity** (landform slider) | **50** | 0–100 | **Saved:** reaches the map program. |
| **Form lines** on | On | On / off | **Saved in the `.omap`**. The Process options preset **Off** also turns them off. |
| Form sensitivity | **37** (matches form-line steepness 0.37) | 0–100 | **Yes, on the next map run** — synced to the map program's `formlinesteepness`. |
| Form line position | **50** | 0–100 | **Grey: Coming in a later version.** Does nothing yet. |

Form-line **presets** on Process options (these *are* used by the map program): **Off** (formline 0), **Normal** (default: formline 2, steepness 0.37), **Extra in flat areas** (steepness 0.55).

### Vegetation

Shows a vegetation picture from the points. Needs a DEM, not the **Contours** tool; opening a project adopts the DEM already in the folder. Forest density and the **Canopy cover** marker (where forest starts) change the vegetation the map program draws and the darker vegetation bands in the `.omap`. The **Rough open land with scattered trees (404)** tick is saved: 404 on rough open land (403), 402 only on open land (401). **Isolated trees** (Expert) is live and off to start: when it is on, lone trees are drawn as 417 on the preview and written into the map file. **Add Fight / no-go as ISOM 411 on the map**, when ticked, is written into the saved `.omap` (the darkest band is saved as 411 instead of 410). The Vegetation picture itself still draws brown guide contours as part of its own render; that is not the Contours tool. After vegetation is computed, the Vegetation button opens Tune.

| Setting | Default | Range / meaning | Preview or saved map? |
|---|---|---|---|
| Forest density cuts | **30 / 60 / 85** | Runnable forest (405), Slow running (406), Walk (408) and Fight (410). The Default, More runnable and Less runnable presets set all three. A fixed legend above the bar shows the four words with the ISOM code underneath in grey; on a narrow panel it uses two rows of two so every word stays whole. | **Saved:** changes the vegetation drawn and the darker bands in the `.omap`. The live greens update while you drag the cuts. |
| **Green opacity** | **70 %** | Sets how strongly the greens cover the map. | The live greens update while you drag, including over the Vegetation preview and in a Compare pane showing Vegetation. |
| **Canopy cover:** drag the marker where forest starts | **70** (open to the left, forest to the right) | 0–100. Bands: **401 open**, 405–408 forest | **Saved.** The marker you drag also drives the open-land edge the map program uses. |
| **Rough open land with scattered trees (404)** | Off | On / off | **Saved.** 404 on rough open land (403); 402 only on open land (401). |
| Fight threshold | **85** | 0–100 | Preview unless 411 is on |
| **Add Fight / no-go as ISOM 411 on the map** | Off | On / off | **Written to the saved map** when on |
| Vegetation threshold (Advanced Vegetation) | (same 0–100 slider) | 0–100 | Preview |
| **Isolated trees** (Expert) | Off | On / off | **Saved** when on. Lone trees are drawn as 417 on the preview and in the map file. |
| **Show vegetation** | On | On / off | Layer visibility |
| **Keep small vegetation** | Off | On / off | Export option — keeps small vegetation areas in the map file |

### Compare ◧

Two views side by side. When vegetation is ready, the left pane starts as **Before** (the saved vegetation picture) and the right as **Your changes** (the same picture with the current greens). **Linked** keeps pan and zoom together. The mouse wheel and + / − on the right pane zoom about the pointer. **⇄** swaps the pictures, captions and dropdowns. Entering Compare hides the file panels and the Log. **Full-screen map** (⤢, **View › Full-screen map**, or F11) hides the file panels; Esc restores them. This is a viewing tool; it does not write a map file until you press **Make map**. → [The workflow](Workflow#8-read-compare)

### Water

**Analysis › Water**, and **Water** in the **Layers ▾** picker. Every water setting is here, so Tune › Water is only a pointer. With Expert mode off, the same controls stay in Tune.

| Setting | Default | Range | Written to the saved map? |
|---|---|---|---|
| **Seasonal streams from** | **1 ha** (10,000 m²) | 1,000 m² to 50 ha | **Saved.** Where a dashed stream begins. In Expert the line adds the code: **Seasonal streams (306) from**. An area between the stops is shown to one decimal (7.9 ha). Raising it lifts **Solid streams from** if solid would otherwise sit below it. |
| **Solid streams from** | **5 ha** | Same scale; never below the seasonal start | In Expert the line adds the code: **Solid streams (304) from**. **Saved.** Where a seasonal stream turns solid (304 / 305). An older saved project keeps solid at five times its seasonal start. |
| **Minimum stream length** | **20 m** | 5–100 m, in 5 m steps | **Saved.** The preview and the `.omap` use the same value. The map rule can ask for more (a dashed 306 line is at least 2.75 mm on the paper). |
| **Marsh sensitivity (308)** | **6** | 0–10 | **Saved.** **0** removes marsh from the last run. |
| **Smallest lake or pond (301)** | The map type's own minimum | 100 m² to 2 ha | **Saved.** Can only raise the detector's minimum: Forest **500 m²**, Sprint **100 m²**. A project saved before keeps every lake. |

How the streams are drawn (1.6.4):

- Short side spurs (the 10–20 m legs off a stream) are left off the preview and the map file when they are shorter than the symbol's minimum length at the map scale.
- A dashed stream that stops and starts again is drawn as one line, following the ground downhill to the next stream. A dashed gap is joined along the flow for at most 500 m on the ground; that distance is not scaled by the map scale.
- A stream bends with the valley instead of running as long straights and sharp corners. The curve stays within 6 m of the traced channel, and a junction is not moved.
- Where two streams run side by side within 35 m for 40 m or more, only the larger one is kept, unless the ground between them rises at least 8 m (two deep valleys).
- A stream never steps down to a lighter symbol downstream, and streams are kept off roads. A steep stream bed stays seasonal 306.
- The preview and the map file use the same lines. When a project has no OpenStreetMap roads, the Log says so once, and the same sentence appears once on the Water panel.
- Moving the stream sliders redraws the preview faster: the ground slope and hill position are worked out once per area.

Since 1.6.5:

- A stream is not drawn along the edge of the data (a tile seam or a no-data edge): a straight run of 50 m or more within 25 m of the edge is left out. A stream that crosses into the edge is kept.
- On screen each line follows the zoom: its map width at the map scale (0.27 mm for 304 and 305, 0.18 mm for 306) in pixels, at least 1 px (2 px for 304), at most 4 px for 304 and 3 px for 305 and 306. Zoomed out to 1 km they no longer swamp the map, and seasonal 306 stays dashed. Small stream 305 is as thick as dashed 306, so 306 is the lighter line by its gaps.
- Panning, zooming and ticking **Streams** redraw the lines much faster, and moving a vegetation or canopy slider no longer re-traces them.

### Boulders

**Off** to start. Found boulders show on the preview and are written to the `.omap` as **204** and **205** (from 2 m).

| Setting | Default | Range |
|---|---|---|
| **Boulder detection** | Off | On / off |
| Sensitivity | **50** | 0–100 (higher finds more, including false ones) |
| **Small boulders** | Off | From **0.8 m**. ISOM's own minimum is 1 m. |

### Coming in a later version (greyed)

These widgets are shown but disabled, with the tip **Coming in a later version**. They have no engine yet:

| Control | Shown default (unused) |
|---|---|
| **Form line position** | Slider 50 (0–100) |
| **Extra contours** (template, not ISOM) + interval | Tick on, interval **0.2** m |
| **Add the roofs found in the points to OpenStreetMap's buildings** | Off |

---

## Layers

**What it does.** The layer list (and the **Show:** checkboxes) turns overlays on and off and sets how strongly they show.

**How it is handled.** Layers are pictures or vectors drawn on top of the map canvas. Opacity is display only. Vegetation / water / cliffs **visibility** changes what you see; the underlying preview rules are the sliders above.

| Setting | Default | Range | Notes |
|---|---|---|---|
| Map / layer opacity | **70** | 0–100 | Display only |
| **Extracted** opacity | **60** | 0–100 | OSM lines on screen |
| Finder layers (slope, depressions) | **100** | 0–100 | Display only |
| **Show:** checkboxes | — | **Hillshade**, **Vegetation**, **Slope**, **Water**, **Streams**, **Cliffs** | One row of ticks above the map (1.6.5; they replace the overlay chips). A tick redraws the picture at once from the layers it already has, and changes only what you see, never the map file. They are saved with the project and stay hidden until a map or analysis layer exists. A checkbox with nothing to show is greyed; its tip says why, and a click offers to run the analysis that makes it. |
| **Basemap** | OpenStreetMap | **None** or **OpenStreetMap** | Replaces the old **No basemap** button (1.6.5). |
| **Show vegetation** | On | | |
| **Show water** | Off | | Water / streams preview |
| **Seasonal streams from** | **1 ha** (10,000 m²) | **1,000 m²–50 ha** | **Saved.** See [Water](#water). |
| **Marsh sensitivity (308)** | **6** | 0–10 | **Saved:** applied when the map is saved; **0 removes marsh from the last run**. Marsh patches can be written into the `.omap` as 308. Also used in the preview. |
| **Show cliffs** | Off | | Cliffs preview |
| **Cliffs sensitivity** | **50** | 0–100 | Preview |
| **Min. slope (deg)** for cliffs (cliff angle) | **35** | 20–60 | **Saved:** how steep a slope has to be to be drawn as a cliff |
| Density cuts (Runnable forest **405**, Slow running **406**, Walk **408**, Fight **410**) | 30 / 60 / 85 | 0–100 | **Saved** — see Vegetation |
| Canopy **401 / 402 / 404 / 405–408** | Edge 70; 404 off | 0–100 | Saved — see Vegetation |

**Shift** (default **0 m**, range **−20 to 20**, snaps to the contour interval) nudges contour height. It is shown in the preview and is synced to the map program's height offset (`zoffset`), so it is used on the next map run.

**Tips.** Turn **Hillshade** on to read tracks and small earthworks. **Collapse all** / **Expand all** (left pane; also **View** menu) hide or show the sections. **Run progress**, **Input files** and **Process options** also fold to a one-line summary once each is finished. An error, a change, or a click opens that section again; **Expand all** pins them open.

Map toolbar (not the same as the Expert step **① Select area**): **Zoom to your area**, **Pan**, **Crop**, **Clear crop**, **Undo crop**, **Box/Polygon**, **Clear all**.

---

## Build map file / `.omap` (④)

**What it does.** Writes the orienteering map file into the run folder: a `.omap` for OpenOrienteering Mapper, and usually a `.ocd` for OCAD 12, plus the printed PNG and world file.

**How it is handled.** After the map program has built the tile images (and you have pressed **④ Build map file** in Expert mode, or after **Make map** in Basic mode), LasGuide packs contours, vegetation, OSM roads/buildings/water, and the layout into `.omap`. Before an `.omap` is saved, a preview shows exactly what Save writes: the objects inside the capture-area frame, the scale, symbol set, coordinate system, object count, approximate size, and a **Save to:** line with the folder and file name. **Save** and **Cancel** sit at the top and are large. Cancel writes nothing. The automatic save with Expert mode off skips the preview. **Declination…** stays grey until that file exists. **Output files ▾** then offers the results folder, logs folder, and **Vegetation preview…**.

| Setting | Default | Notes |
|---|---|---|
| **Also save .ocd (OCAD)** | On (typical) | Un-tick if you only want `.omap`. |
| **Keep small vegetation** | **Off** | When on, small vegetation areas are kept in the map file rather than dropped. |
| **Add Fight / no-go as ISOM 411 on the map** | Off | When on, the darkest vegetation band is saved as 411. |
| Field-check templates (Expert) | All on: hillshade, map image, 0.2 m contours, field check notes | These ticks are **not** remembered from Simple mode. |

**Tips.** Open the `.omap` in Mapper to finish the map. If an `.ocd` opens in OCAD with an empty Symbol Box, use **Map → Symbol Set Conversion**. Buildings are whatever OpenStreetMap had for the extract, so check them in the field.

---

## Scale and symbol sets

**What it does.** Sets the map scale and whether the symbol set is ISOM (forest) or ISSprOM (sprint).

**How it is handled.** The Expert step bar has **Scale:** and the symbol-set control. The symbol set **follows the scale** until you override it. **Process options** also has **Symbol set: Automatic (…)** plus the list of map types.

**Automatic rule:** scale **1:4,000** and **1:5,000** → **ISSprOM 2019-2**; **1:7,500**, **1:10,000** and **1:15,000** → **ISOM 2017-2**.

The UI default map type is **Forest 1:7500 (ISOM)**. If the area is over **5 km²** and you have not already picked a type, the app suggests **Forest 1:10000**.

| Map type | Scale | Contour interval | Index contour | Smallest water (m²) |
|---|---|---|---|---|
| Forest 1:15000 (ISOM) | 1:15,000 | 5 m | 25 m | 500 |
| Forest 1:10000 (ISOM) | 1:10,000 | 5 m | 25 m | 500 |
| Forest 1:7500 (ISOM) — default | 1:7,500 | 5 m | 25 m | 500 |
| Sprint 1:3000 (ISSprOM) | 1:3,000 | 2.5 m | 12.5 m | 100 |
| Sprint 1:4000 (ISSprOM) | 1:4,000 | 2.5 m | 12.5 m | 100 |
| Sprint 1:5000 (ISSprOM) | 1:5,000 | 2.5 m | 12.5 m | 100 |

Step-bar scale choices: **Scale: 1:4,000** … **1:15,000**.

**Tips.** Stay on 1:7,500 or 1:10,000 for a typical forest map. Use a sprint type only when you want 2.5 m contours and ISSprOM symbols.

---

## Expert mode

**What it does.** The **Expert mode** switch (Off / On) changes the step bar, which options are visible, and whether the app pauses after LiDAR analysis.

**How it is handled.**

- **Off (Simple):** **Find LiDAR** › **Extract map data** › **Make map** › **Adjust map** › **Output**. After LiDAR work, the `.omap` is saved for you.
- **On (Expert):** **① Select area** › **② Extract map data** › **③ LiDAR analysis** › **④ Build map file**, then **Scale**, the symbol set, **Declination…**, **Output files**. After LiDAR analysis the right pane is **Tune**, and the one blue button becomes **Make map** once a DEM exists. The analysis tools appear when **④ Build map file** is the current step, or the project already has a built map.

**Files / View / Analysis / Help** stay in the menu bar in both modes. **View** has **Collapse all sections** / **Expand all sections**.

---

## Settings and WhiteboxTools

**WhiteboxTools** is not included in the installer. **Whitebox setup** in the hillshade / DEM area, or **Download WhiteboxTools…** (or **Help › Download WhiteboxTools…** / **Install Whitebox Tools…** on some menus), fetches it once. You need it for **CREATE › Contours** and for the **Advanced ▾** tools other than **Vegetation**.

Other settings worth knowing:

| Setting | Default | Range / notes |
|---|---|---|
| Cores | Suggested automatically | 1–CPU count; about 2 GB RAM per process |
| **Reproject to UTM (metres)** | On | Leave on for US feet data |
| **Merge** / **Crop** / **Hillshade** run steps | Off | Optional |
| **Run the map program** | On | The **Map** chip |
| **Re-process tiles that already have a map** | Off | Force a remake |
| **Make a DEM after each run** | Off | Expert DEM / Map terrain step |
| Hillshade / DEM grid | 1.0 m | 0.5 / 1.0 / 2.0 / 3.0 m |
| **Multidirectional (softer shadows)** | On | |
| Form lines preset | **Normal** | Off / Normal / Extra in flat areas |
| **Output:** folder | Your chosen results folder | Where maps and DEMs are written |

Settings you change are remembered in the app's settings for the next session (Expert template ticks are not copied from Simple).

---

## Logs

**What it does.** LasGuide writes a text log of what it did and any errors.

**How it is handled.** **Help › Open logs folder** (and **Output files ▾ › Logs folder**) opens the app-wide log. A project saved in its own folder also writes `logs/run_YYYY-MM-DD_HHMM.log` inside that folder. The last 20 run logs are kept. Cleanup never deletes `logs/`.

| Platform | Folder | File |
|---|---|---|
| Windows | `%LOCALAPPDATA%\LasGuide\logs` | `lasguide.log` |
| macOS | `~/Library/Application Support/LasGuide/logs/` | `lasguide.log` |
| Linux | `~/.local/share/LasGuide/logs/` | `lasguide.log` |

**Tips.** If a download, reproject or map run fails, this log is the first place to look. You can attach it when asking for help. It may contain file paths from your computer — share with care.

---

## See also

[Help Guide](Help-Guide) · [The workflow](Workflow) · [Glossary](Glossary) · [Analysis tools](Analysis-Suite) · [Layers](Layers) · [Settings and advanced options](Settings-and-Advanced-Options) · [Menus](Menus)
