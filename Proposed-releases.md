# Proposed releases

Roadmap as of 8 November 2026. These are proposals, not shipped features or promised release dates. See [Version history](Version-History) for released work.

## Budgets

| Release | Development cap |
| --- | ---: |
| 1.4.5 | $70 |
| 1.4.6 | $40 |
| 1.4.7 | $20 |
| Total | $130 |

These are caps, not bills or new spending approval. Actual development spend is unverified. GitHub Actions is listed as a separate $6 monthly limit, not $6 per release. Billing scope, current spend, and enforcement still require verification before builds. No paid signing is planned.

Targets move to a later release or the unfunded backlog rather than increasing the caps automatically. Not every proposed feature is guaranteed to fit.

## 1.4.5

- Simplify menus and move main actions toward the left. Proposed process labels are "Select area", "Extract map data", "LiDAR analysis", and "Build map file". Rename the processing section "Advanced processing".
- Add quiet donation links in Help, About, the downloads README, and GitHub funding settings. LasGuide remains free. Explain that donations support builds, features, and country packs. No nags.
- Add account-free feedback with a required message. Name, reply email, initially unselected rating, club, and uses of LasGuide are optional. Include a privacy notice and server-validated reCAPTCHA. Verify hosting costs, anonymous submission, rejection, delivery, and confirmation before claiming the form is live. No paid subscription is included.
- Review aggregate feature counts, durations, errors, OS, and version statistics. No identifiers, retained IP addresses, or precise locations are proposed. Detailed aggregate statistics need separate opt-in consent. Privacy and consent review must precede telemetry; consent-free collection is not assumed.
- Count macOS and Linux asset downloads. GitHub alone cannot distinguish upgrades from new installs. No new daily polling routine is planned.
- Replace adjacent Simple and Advanced controls with one labelled toggle, preserving the saved mode.
- Disable Declination without a map file. Add advice about slow optional settings when moving to Advanced mode.
- Keep DEM processing optional, separate, and Advanced-only. Offer optional PDAL download with Whitebox fallback. Distinguish raster DEM from raw LiDAR.
- Add "CPU cores: Auto / Choose" for multicore DEM work. Process overlapping tiles, crop overlap, and merge. Compare output, seams, and alignment against one worker. Bound workers by CPU and RAM and leave capacity for other apps.
- Target unsigned macOS and Linux packages at release time, one manual build each per release, subject to tests and both caps.
- Propose a Karttapullautin accuracy check.
- Add hillshade settings and preview, contour tolerance controls with reset, and crop undo with a smaller toolbar.
- Add concise, dismissible Check file help.

If the cap is tight, move crop undo, the contour panel, hillshade, then the Karttapullautin check to 1.4.6. Other unfinished targets remain proposals.

### Native OCAD export

Target real `.ocd` export within the same $70 cap, starting with feasibility and licence compatibility. Review any reused exporter and symbol licences, including GPLv3-derived material.

Check current OCAD Reader availability and version support, then test opening, rendering, symbols, scale, rotation, and background alignment. Reader viewing does not establish editability. Separately verify editable contours, elevations, objects, symbols, and georeferencing through an editor or format inspection.

Only make `.ocd` the Simple default after validation passes. Keep `.omap` available and as the safe default if validation cannot be completed. Never rename `.omap` to `.ocd` or claim an untested export works. No paid OCAD purchase is included.

## 1.4.6

Priority order within $40:

1. Work deferred from 1.4.5.
2. Slope map with cliff threshold; legend and title block.
3. Language setup, remaining label wrapping, and language selector. Translation packs are separate work.
4. Selectable park outlines on the main map, highlight and zoom, use as LiDAR area, and a linked nearby Livelox event list.
5. Height colour ramps and legend if the cap allows.

Defer colour ramps first, then park outlines. Sparse early usage data does not hold up the release.

## 1.4.7

Within $20, build a shared download framework, detect country or region from the selected area, and show the best verified source first.

Then add Sweden, Finland, Denmark, Netherlands, Switzerland, France, and Norway, in that order, stopping at the cap. Verify each source's licence, access, formats, coordinate systems, and downloads. Distinguish raw LAS or LAZ from DEM coverage. Some portals may require a free account or key. Countries not reached remain in the backlog.

## Unfunded backlog

No additional budget or delivery date is attached to these candidates. All dollar ranges below are historical rough planning estimates, not quotes, bills, or new spending approval. Ranges overlap and must not be added as a project price. Older candidates need a current-state check before scheduling. Features already shipped are not new work.

### Sources and countries

- Eastern Europe, initially Poland, Estonia, Czechia, and Latvia, $20–40.
- England, Spain, and New Zealand; Australia; German and Austrian state sources.
- Japan with limited coverage, $6–12; Lithuania research. Hungary and Italy were previously assessed as not feasible, not permanently ruled out by verified current research.
- More US state sources, including Texas and checks of Montana, Washington, Oregon, Idaho, Wyoming, and North Carolina where they improve existing sources.
- More Canadian provincial sources, including Ontario, Québec, New Brunswick, and Nova Scotia. Research Mexico, Central America, South America, and other worldwide sources before promising downloads.
- County LiDAR coverage popup; international coverage map with map-type and region filters, absent and planned coverage, and verified quality ratings. International map estimate $8–16.
- Source health checks, scoring, data-trust metadata, and unresolved regional park regression tests.

### Mapping and field work

- Fit old JPEG, PNG, or PDF maps to at least four user-picked landmarks with affine or thin-plate-spline fitting, residual reports, and a local `.omap` template, $16–32.
- Park PDF or GeoPDF overlays with source credit.
- Livelox runner routes only after API terms and map and route rights checks, $8–16. Event-list permission is not route permission.
- Remaining park-outline integration, selection styling, selected-park information, and park-count verification, $4–8. Do not claim an unverified park count.
- Snap OSM streams to terrain valleys; derive streams from DTM flow accumulation, seasonal or permanent settings, and optional official hydrography alignment.
- Official trail sources and public GPS traces.
- Sentinel-2 NDVI and LiDAR vegetation comparison and merge; vegetation vectors, presets, calibration, and height maps. Height map estimate $12–24 after PDAL.
- DSM, DTM, and canopy-height tools; buildings from LiDAR and other lawful sources, meadows, boulders, ground fixes, and reference layers.
- Automatic rotation to magnetic north beyond existing declination guidance and north lines.
- Field packs with georeferenced maps and overlays, confidence tags, source metadata, grids, magnetic north, and sheet indexes. Safe re-import must preserve field edits.
- Thin 0.2 m DXF form lines, field-base export, and finished map sheets. Existing raster templates do not establish editable DXF support.
- Android companion for map search and selection, notes, crops, and `.lgd` handoff; versioned folder, cloud, or USB sync and backups. Test `.omap` notes in OpenOrienteering Mapper rather than assuming raster notes are editable. Latest estimate $24–48 replaces an overlapping $20–40 proposal.
- Project creation from saved templates; remaining export options including web viewer, image replacement, knoll files, and an OSM symbol table.

### Interface and guidance

- Translation packs after language setup, $2–4 each.
- Multi-tile picking, remaining toolbar and panel simplification, and optional panel visibility without docking.
- Clearer step icons, project-menu ordering, missing-file recovery buttons, and narrow-window text wrapping.
- Park-finder placement, checkable Include subfolders, and a Simple-mode user-guide link.
- Remaining crop-hint overlap, hover or hang test reliability, updater privacy wording, and stale guide details.
- Field-checking guidance, layout examples, remaining park tests, and a captioned how-to video.

### Historical estimates for targets already listed above

These are not duplicate backlog jobs or extra allocations. They are historical rough estimates, not bills or new spending approval:

| Component | Historical rough estimate |
| --- | ---: |
| Actions audit | $2–4 |
| Process labels | $1–2 |
| Donations | about $1 |
| Aggregate telemetry | $10–20 |
| Download counts | $1–2 |
| Declination availability | $1–2 |
| Optimization advice | $2–4 |
| Optional DEM add-on | $6–12 |
| Multicore DEM | $12–24 |
| First macOS packaging | $10–20 |
| First Linux packaging | $10–20 |
| Karttapullautin check | $2–4 |
| Hillshade settings | $2–4 |
| Contour controls | $2–4 |
| Crop undo and toolbar | $6–12 |
| Slope map | $6–12 |
| Language setup | $2–4 |
| Legend and title block | $6–12 |
| Colour ramps and legend | $6–12 |
| Country detection | $2–4 |
| Native OCAD feasibility only | $2–4; implementation unpriced |

Older platform estimates mixed development and CI assumptions. Actual Actions charges depend on runner type, duration, and included allowance. Billing scope, current spend, and enforcement still require verification before builds, and this page does not record them as already checked. No estimate overrides the caps.

## Not in this queue

Paid Apple signing, NOAA or state ordering flows, and a new email-update signup are not proposed. Direct downloads and existing update options remain the intended approach. Native OCAD export, telemetry review, multicore DEM, and platform builds are conditional 1.4.5 targets, not duplicate unfunded jobs.

## Updates after releases

After each release, distinguish shipped features from deferrals and the remaining backlog. Report verified costs separately from caps and estimates. Proposed work is not shipped until confirmed in release notes.
