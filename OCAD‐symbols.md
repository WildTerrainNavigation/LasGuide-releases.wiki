# Using LasGuide maps in OCAD: symbols

LasGuide is free for non-commercial use. This page explains how the `.ocd` file it exports works with OCAD's symbols.

> **If the Symbol Box looks empty:** that is expected when you first open a LasGuide `.ocd`. LasGuide tags each object with its ISOM 2017-2 symbol number, but it cannot ship OCAD's official symbol set. Use **Map → Symbol Set Conversion** (steps below) and OCAD loads the full set into the Symbol Box.

## Load the official ISOM symbols in OCAD

1. Open the LasGuide `.ocd` file in OCAD.
2. If the **Symbol Box** on the right looks empty (numbers with no pictures, or a blank grid), go to **Map → Symbol Set Conversion**.
3. Under **New symbol set**, pick your official ISOM 2017 set, for example `Orienteering Map ISOM 2017 10 000.ocd` (the file that came with your own OCAD).
4. For **CRT file**, pick `ISOM 2000 to ISOM 2017.ocdCrt`.
5. Click **OK**. OCAD loads the full symbol set into the Symbol Box.

![Map → Symbol Set Conversion in OCAD: the Map menu, the Symbol Set Conversion dialog with Orienteering Map ISOM 2017 10 000.ocd and ISOM 2000 to ISOM 2017.ocdCrt selected, OK, and an empty Symbol Box](images/ocad-symbol-set-conversion.png)
*In OCAD, open **Map → Symbol Set Conversion**, choose the ISOM 2017 symbol set and the **ISOM 2000 to ISOM 2017** CRT file, then click **OK**. The Symbol Box fills with the official symbols.*

The free OCAD Viewer can open and print the `.ocd`, but it does not appear to have these conversion commands.

## What LasGuide gives you

- Every export puts a map file (`.omap` for OpenOrienteering Mapper, `.ocd` for OCAD) in your output folder, unless you turn off **Also save .ocd (OCAD)** in Build map options.
- In the `.ocd`, each object is tagged with its ISOM 2017-2 symbol number.
- LasGuide also writes a symbol-mapping table (`.crt`) and a short how-to note next to the `.ocd`. Those sit beside the map for reference; OCAD does not apply official symbols just because those files are in the folder. Use **Map → Symbol Set Conversion** as above.

## What LasGuide does not do

- It does not include OCAD's official ISOM 2017-2 symbol set. OCAD's terms don't allow other programs to copy or pass on those files, so LasGuide can't ship them.
- It does not include OpenOrienteering Mapper's symbol files either. Those are under a different licence (GPL v3) that doesn't fit LasGuide's non-commercial licence.

## Optional: use Mapper instead

If you have OpenOrienteering Mapper installed, you can open the `.omap` in Mapper and choose File > Save as `.ocd`. Mapper draws its own community ISOM symbols, which are not OCAD's official set, and some details can change. LasGuide does not include or call Mapper.

See also: [Export to OOM](Export-to-OOM#ocad).
