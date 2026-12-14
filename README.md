# AGIKS-Psi: Pulaski slash wall

A 3D tool for tracking forest regeneration where a slash wall keeps deer out, against the browsed ground beside it, from before the 2022 cut to today. The wall is RIDEM's deer exclosure in the Pulaski section of the George Washington Management Area, Glocester, Rhode Island. The March 2022 lidar is draped with NAIP and RIGIS 3-inch imagery from 2012 to 2026. The canopy the 2022 harvest removed, inferred from the orthophotos, is lifted out for the after-cut view. Land cover and successional stage are classified for each state and compared against the management prescription.

**Prescription (RIDEM):** exclude deer with a slash wall to encourage sapling regeneration and forest successional biodiversity.

Produced by PPLT-AGIKS, Pocasset Pokanoket Land Trust, December 2026. Questions: ryan@pocassetlandtrust.org

## Viewing the model

Serve the folder rather than opening `index.html` directly, because the page loads its data with `fetch`:

```
python3 -m http.server 8000
```

Then go to http://localhost:8000. The 3D view needs WebGL. Without it, the side panel, tables and figures still work.

- **Before the cut / After the cut** sets the state. The imagery list and colour options change with it.
- **Imagery** lists only the frames for that state:
  - before: NAIP 2012, 2014, 2016, 2018 and 2021, and RIGIS April 2018 to August 2021
  - after: RIGIS April 2022 to March 2026, and NAIP 2023 and 2025
  - "Play dates" steps through them.
- **Colour by:**
  - before: aerial imagery, land cover (2021), successional stage, regeneration step, the canopy the 2022 cut removed, height, comparison zones, ground relief
  - after: aerial imagery, land cover (2025–26), successional stage, regeneration step (summer 2022, 2023–24, 2025–26), harvest (cleared and kept), summer greenness change 2021–25, height, comparison zones, ground relief
- **Show** strips points above a height so the ground comes through; "ground only" lays the land cover or stage classes out as a map. Edge shading darkens depth breaks.
- **Inferred growth** switches on modelled regrowth point clouds on the cleared ground, one per date (summer 2022, 2023–24, December 2026, 2030 projected), each with its own toggle, in the after-the-cut state. They are a model, not lidar.
- **Ground fill** shows or hides the fill points placed on the lidar ground model where a 0.6 m cell had no ground return: the water, and patches under dense canopy.

## Against the prescription (2025–26, walled vs unwalled cut)

| | Walled | Unwalled cut | Difference (95% CI) |
|---|---|---|---|
| Dense leafy cover: saplings, shrubs or fern (share of cut ground) | 54% | 31% | +23 pts (16 to 31) |
| Pine regeneration (share of cut ground) | 11% | 27% | −16 pts (−22 to −10) |
| Sparse regrowth and slash (share of cut ground) | 24% | 28% | −4 pts (−9 to +1) |
| Young growth: dense leafy cover + pine regeneration (share of zone) | 52% | 35% | +17 pts (10 to 24) |
| Stage diversity before the cut, 2021 (Shannon H) | 0.83 | 0.90 | −0.07 (−0.12 to −0.01) |
| Stage diversity after the cut, 2025–26 (Shannon H) | 1.41 | 1.60 | −0.18 (−0.24 to −0.12) |

**Sapling regeneration: the imagery points that way; the site walk confirms it inside.** In August 2025, the fourth growing season after the cut, dense leafy cover holds more than half the cleared ground inside the wall and under a third outside, and pine regeneration holds more of it outside. From the air, dense leafy cover can be saplings, shrubs or fern; on the December 2026 site walk it was a hardwood sapling thicket inside the wall and fern outside the west wall. A sapling-versus-fern split from the low-sun November 2025 frame was tried and dropped, because tree and edge shadows reach over 90% of the cut ground in that frame.

**Successional biodiversity: more stages in both zones, less evenly inside.** The cut turned closed forest into a mix of stages on both sides of the wall. Inside, young deciduous growth covers 43% of the zone, so the mix is less even than outside, where the lighter cut kept more mature canopy and pine regeneration is a larger share. These are cover stages, not species.

**The confounds.** The inside was cut harder (53% of the zone by April 2022 vs 11%) and sooner, which favours fast hardwood sprouts, so part of the difference may come from the cut rather than the deer. The inside was also the more pine-heavy stand, yet it now has less pine regeneration, the opposite of what seed supply alone would give. Paired regeneration plots inside and outside the wall, with stem counts by species and browse counts, would separate the two and would tell saplings from fern.

## Regeneration steps over time

Share of the ground the 2022 cut cleared, in each step (summer 2022 was 100% cleared on both sides):

| Step | Walled, 2023–24 → 2025–26 | Unwalled cut, 2023–24 → 2025–26 |
|---|---|---|
| Cleared: slash and bare ground | 32% → 4% | 48% → 14% |
| Sparse regrowth: herbs, sprouts, seedlings | 7% → 20% | 5% → 14% |
| Dense leafy cover: shrubs, saplings or fern | 43% → 54% | 8% → 31% |
| Pine regeneration | 11% → 11% | 34% → 27% |
| In shade, not resolved | 7% → 11% | 6% → 14% |

Against the uncut forest, summer greenness (Sentinel-2) was back to its pre-cut level inside the wall by 2025 and outside by 2026. On the 12 December 2026 walk, the sapling and shrub layer inside the wall stood about 1–2 m and the tallest hardwood saplings 2–4 m, five growing seasons after the cut; white pine was 0.3–1.5 m, and the ground outside the west and north walls was fern.

**Inferred growth point clouds:** each cleared cell's regeneration step, inside or outside the wall, and the photo growth rates set a modelled height for every date. Dense leafy cover inside comes out at a median of 0.4 m in 2023–24, 1.0 m in December 2026 and 1.8 m in 2030, with the tallest saplings at 1.6, 3.9 and 7.1 m. Outside, dense leafy cover is drawn as fern-height cover (up to 0.3–0.6 m). They show likely structure, not measured heights.

**Next step (projection):** at the 0.4–0.8 m a year the photos imply, the tallest saplings inside would be about 4–7 m by 2030, closing into a sapling thicket (the start of stem exclusion) if deer stay out. Outside, pine and fern look set to hold more of the ground, but no photos were taken on the unwalled cut itself. Greenness has saturated, so the next change is in height, which needs a new lidar flight or plots to follow.

## Contents

| Path | What it is |
|---|---|
| `index.html`, `data/` | The viewer (three.js r128) and its data. `data/growth.png` holds the 666,750 modelled regrowth points of the four inferred growth layers. `data/points.png` holds 2.46 million 2022 lidar returns, chosen so that every 0.6 m land cover cell is drawn, plus 49,015 ground fill points, packed losslessly into a PNG. The other layers are the 19 RIGIS frames (0.4 m) and 7 NAIP frames (0.6 m), land cover and successional stage before and after the cut, ground relief, greenness change, and the wall line. |
| `figures/` | `landcover_before_after_maps.png`, `prescription_outcomes.png`, `regeneration_steps_maps.png`, `regeneration_steps_timeline.png`, `inferred_growth_cross_section.png`, `triangulation.png` |
| `tables/` | CSVs: harvest by zone, land cover before and after by zone, successional stages by zone, prescription metrics, regeneration steps by zone and date, Sentinel-2 summer NDVI by zone and its gap to the uncut forest, the photo growth profile, the inferred growth model and dates, RIGIS indices on cut ground per frame, and the evidence summary. |
| `gis/` | One zip per dataset, each with a README: land cover before the cut (2021), land cover after the cut (2025–26), regeneration steps at four dates (2021–2026), the inferred growth point clouds (one LAZ per date), and the 2022 harvest. Each zip has GeoTIFFs and shapefiles; the land cover and harvest zips add GeoJSON, and the land cover zips a successional-stage GeoTIFF. |
| `METHODS.md` | Sources, processing, accuracy and limits. |

## Data

- USGS 3DEP Rhode Island statewide lidar, QL1, 29 March 2022 (leaf-off), just before the harvest. USGS 2010 and CT 2016 lidar for the pre-cut comparison.
- RIGIS 3-inch orthophotos, 19 statewide frames from April 2018 to March 2026 (maps.edc.uri.edu ImageServer).
- USDA NAIP 4-band, 7 frames from July 2012 to August 2025, via Microsoft Planetary Computer.
- Sentinel-2 L2A 2017–2026, from the earlier PPLT-AGIKS slash-wall analysis.

Coordinates are EPSG:26919 (NAD83 / UTM zone 19N, metres). Elevations are NAVD88 metres.

## License

All rights reserved; see `LICENSE`. The source lidar and imagery are public data and remain available from their providers.
