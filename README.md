# The Roman Empire, AD 125 – zoomable map

A zoomable web version of Mark Vickery's large-format print map of the Roman Empire in AD 125, early in the
reign of Hadrian. It is shown on https://www.winchesterrtt.com/roman-maps, which embeds this folder's
`index.html` from GitHub Pages (repository winchesterrtt-sudo/Roman-Maps).

## What is on the map

From a gazetteer of over 16,000 records, the 125CE filtered map shows the following:

- 43 Roman provinces and their boundaries as they stood in AD 125, from Britannia and the Mauretanias to
  Dacia, Cappadocia, Syria and Aegyptus.
- The Roman road network, the main routes of the Empire and the roads of the Antonine Itinerary and the Peutinger map.
- 12,911 settlements, from Roma itself through provincial capitals, towns, mansiones and forts to 3,111
  villages, each marked by type.
- 171 tribal capitals, and over 500 peoples and tribes, both inside the Empire and beyond its frontiers in
  Germania, Sarmatia and Africa.
- All 30 legionary fortresses, each labelled with the legion stationed there.
- Neighbouring kingdoms and peoples, including the Parthian Empire, Armenia, the Bosporan Kingdom, the
  Garamantes and Hibernia.
- Sea routes across the Mediterranean, the Black Sea and the Atlantic coast to Britannia, labelled with
  their ports and typical sailing time in days.
- Bases of the imperial fleets (Classis Misenensis, Ravennas, Alexandrina, Syriaca, Pontica, Britannica, Germanica, Pannonica and Moesica), each marked by a galley icon and labelled with the fleet name, with thirty-five smaller fleet stations (among them Ostia, Centumcellae, Dubris, Portus Lemanis, the iron works of the British fleet in the Weald, the Rhine mouth, the lower Danube, Piraeus and Salonae) shown as small unlabelled galley icons.
- Rivers and seas with their Latin names, such as Rhenus, Danuvius, Mare Internum and Oceanus Atlanticus,
  on shaded relief of the land and sea floor.

Due to space limitations we have only added settlement names where we have a reasonable certainty it was the correct name in antiquity.

This edition is drawn for the screen: settlement symbols and names are half the size of those on the
printed map, so nearly a thousand more places are named. The sheet is 1.7 × 1.2 metres, in a Lambert conformal conic projection (standard parallels 30°N and
50°N).

## Using the viewer

- Zoom: scroll the mouse wheel, pinch on a phone, tablet or trackpad, double-click, or use the + and −
  buttons. When the map is embedded in a page (`?embed=1`), hold Ctrl (⌘ on a Mac) while scrolling to
  zoom; plain scrolling moves the page.
- Drag to move around. The small overview map shows where you are.
- The house button resets the view; the corner button goes full screen.
- "About & credits" opens a short summary of the map and its sources.

## Files

| File | What it is |
|---|---|
| `index.html` | The viewer page (OpenSeadragon 4.1.1, loaded from jsDelivr). Add `?embed=1` to the address for the Squarespace iframe: this hides the title bar, and plain scrolling then scrolls the page. |
| `tiles/map.dzi`, `tiles/map_files/` | Deep Zoom tiles (WebP, 512 px, levels 0–16) of the map at 600 dpi (40,851 × 28,347 px): 5,988 tiles, about 142 MB. |
| `tiles/info.json` | Size and tile settings written by the tiling script, and the map edition the tiles were made from. |
| `Page_Blurb.txt` | The text shown on the web page, above and below the map. |
| `README.md`, `readme.txt` | This description. |

## Sources and credits

- Coastline, rivers and inland water: Ancient World Mapping Center, University of North Carolina at Chapel
  Hill (github.com/AWMC/geodata), derived from the Barrington Atlas of the Greek and Roman World, with AWMC
  modifications to OpenStreetMap data © OpenStreetMap contributors, licensed under the Open Database
  License (ODbL) 1.0.
- Relief: produced using Copernicus WorldDEM-90 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved. The organisations in charge of the Copernicus programme by law or by delegation do not incur any liability for any use of the Copernicus WorldDEM-90.
- Sea depths: GEBCO 2026 Grid, GEBCO Compilation Group.
- Roman roads: Itiner-e (de Soto, Pažout, Brughmans et al. 2025), CC BY 4.0, https://itiner-e.org; Cirta to Rusicade after Gsell 1911;
  simplified and clipped to the map extent.
- Settlement coordinates: Pleiades gazetteer (pleiades.stoa.org), CC BY 3.0, derived from the Barrington
  Atlas of the Greek and Roman World (Talbert, ed., 2000).
- Other settlement locations: GeoNames (geonames.org), CC BY 4.0; OpenStreetMap, (c) OpenStreetMap contributors, ODbL 1.0; Wikidata, CC0; ToposText (topostext.org); Vici.org, CC BY-SA 3.0; Wikipedia, CC BY-SA 4.0; Tabula Imperii Byzantini 13 (Belke 2020), CC BY 4.0; Geoportale Nazionale per l'Archeologia, Ministero della Cultura (Italy), CC BY 4.0; archaeological atlases of Tunisia (1893-1913) and Algeria (Gsell 1911).
- Some settlement locations and identifications in Britannia: Digital Britannia (c) Mike Haken 2026, Roman Roads Research Association (RRRA), CC BY-NC 4.0, https://roadsofromanbritain.org/digital-britannia/ (non-commercial licence).
- Station names: Antonine Itinerary (ed. O. Cuntz, Itineraria Romana I, 1929).
- Inscription find-places: GIST v1.1 and LIST v1.2 (Kase, Hermankova, Sobotkova, SDAM, Aarhus University), CC BY 4.0, https://zenodo.org/records/10139110 and https://zenodo.org/records/10473706, built from EDCS, EDH, PHI and Trismegistos.
- Asia Minor milestones: D.H. French, Roman Roads and Milestones of Asia Minor (British Institute at Ankara, 2012-), used as evidence for province boundaries.
- Road stations of the Peutinger Table: OmnesViae (Rene Voorburg), https://omnesviae.org, MIT licence.
- Other find-places: EDR and IOSPE (CC BY), Papyri.info (CC BY 3.0), IIP (CC BY-NC 4.0).
- Sea routes and sailing times: ORBIS, the Stanford Geospatial Network Model of the Roman World (Meeks,
  Scheidel, Weiland and Arcenas 2014), CC BY 3.0, https://purl.stanford.edu/mn425tz9757; route geometry from github.com/emeeks/orbis_v2
  (Elijah Meeks, MIT licence). ORBIS models sailing conditions around AD 200.
- Zoom viewer: OpenSeadragon (BSD licence).

Map © 2026 Mark Vickery.

## See also

- Roman Map of Britannia, AD 125: https://www.winchesterrtt.com/roman-map-of-britannia
- People of the Roman World (about 288,000 attested people): https://www.winchesterrtt.com/roman-names
