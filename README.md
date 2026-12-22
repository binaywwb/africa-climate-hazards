# Africa Climate Hazard Atlas

[Explore the Africa Climate Hazard Atlas](https://binaywwb.github.io/africa-climate-hazards/)

The atlas shows aggregate disaster statistics for 2000–2026. To use it offline, download index.html and open it in a browser.

## Explore the map

1. The opening view shows 1,600 country records, including 710 with named Admin 2 links.
2. Choose Eastern Africa and Kenya. The panel should show 73 events.
3. Choose Central, then Kirinyaga. Check that the map shows ADM2_CODE 51334 and three events with all years and hazards selected.
4. Try a year bar and a hazard. Reset returns to the Africa view.

The map follows the historical afr_g2014_2013_2 attribute table. Kenya has eight first-level areas in this layer. Three of its 74 second-level codes have no usable place name. These boundaries should not be used as a current county map.

## Data and interpretation

The climate sample includes hydrological, meteorological and climatological records from the EM-DAT extract of 22 December 2026. The latest year may be incomplete. A disaster spanning countries contributes one record per reporting country. A record touching multiple localities contributes once in each locality and once in the common parent. Each annual bar counts records whose reported period overlapped the year. Unique dates include both endpoints of complete event periods.

Of 5,901 GAUL links, 5,721 matched the country, administrative level, numeric code and normalized place name. 180 links were withheld. No child units were assigned from a parent-only match. Admin 2 coverage includes 710 records, with 580 more linked at Admin 1 only. The remaining 310 contribute only to broader totals. Four territories with 18 records have no corresponding country polygon in this layer.

The public build contains simplified map paths and summary data. It excludes event narratives, event identifiers, individual event dates, reported losses, the original workbook and the original shapefile.

## Sources

- EM-DAT, CRED / UCLouvain, Brussels, Belgium. https://www.emdat.be/
- EM-DAT spatial coding. https://doc.emdat.be/docs/data-structure-and-content/spatial-information/
- FAO Global Administrative Unit Layers, Africa, afr_g2014_2013_2, WGS 84. Shapes simplified for display. Names and boundaries do not imply an opinion on territorial status.
