# Using LasGuide maps in OCAD: symbols

> **Coming in LasGuide 1.5.4.** The symbol table and how-to note described below are added in 1.5.4. LasGuide 1.5.3 does not write them.

LasGuide is free for non-commercial use. This page explains how the `.ocd` file it exports works with OCAD's symbols.

## What LasGuide gives you
- Every export puts a map file (`.omap` for OpenOrienteering Mapper, `.ocd` for OCAD) in your output folder.
- In the `.ocd`, each object is tagged with its ISOM 2017-2 symbol number.
- LasGuide also writes a symbol-mapping table (`.crt`) and a short how-to note next to the `.ocd`.

## What LasGuide does not do
- It does not include OCAD's official ISOM 2017-2 symbol set. OCAD's terms don't allow other programs to copy or pass on those files, so LasGuide can't ship them.
- It does not include OpenOrienteering Mapper's symbol files either. Those are under a different licence (GPL v3) that doesn't fit LasGuide's non-commercial licence.

## Get the official ISOM symbols in OCAD
1. Open the `.ocd` in OCAD.
2. Use Map > Symbol Set Conversion (or Load Colors and Symbols From).
3. Choose the official ISOM 2017-2 set that comes with your own OCAD, and the `.crt` file LasGuide put in your output folder.

The free OCAD Viewer can open and print the `.ocd`, but it doesn't appear to have these conversion commands.

## Optional: use Mapper instead
If you have OpenOrienteering Mapper installed, you can open the `.omap` in Mapper and choose File > Save as `.ocd`. Mapper draws its own community ISOM symbols, which are not OCAD's official set, and some details can change.
