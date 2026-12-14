# Pulaski slash wall: AGIKS-Psi model, land cover before and after the cut, methods and limits

PPLT-AGIKS, Pocasset Pokanoket Land Trust, December 2026. Questions: ryan@pocassetlandtrust.org. Coordinates are EPSG:26919 (NAD83 / UTM zone 19N, metres), and elevations are NAVD88 metres. The analysis grid is 0.6 m over a 520 m square centred on the wall (268440.2–268960.4 E, 4645120.0–4645640.2 N).

**Prescription (RIDEM):** exclude deer with a slash wall to encourage sapling regeneration and forest successional biodiversity. The measures below are chosen to test those two aims from what the lidar and imagery can see.

## Data

| Source | Dates | Use |
|---|---|---|
| USGS 3DEP RI statewide QL1 lidar | 29 Mar 2022 (leaf-off), ~32 returns/m² | 3D points, ground, canopy height before the cut |
| USGS RI 2010 and CT statewide 2016 lidar | Nov 2010, Mar 2016 | pre-cut comparison; canopy where 2022 already showed a fresh strip |
| RIGIS 3-inch orthophotos (RGB) | Apr, Oct and Nov 2018; Apr, Jul and Nov 2019; Apr and Sep 2020; Mar and Aug 2021; Apr, Jul and Nov 2022; Mar 2023; Mar and Dec 2024; Apr and Nov 2025; Mar 2026 | cut footprint and timing; leaf type; evergreen cover after the cut; drapes |
| USDA NAIP 4-band (Microsoft Planetary Computer) | 21 Jul 2012 (1 m), 12 Jul 2014 (1 m), 3 Jul 2016 (0.6 m), 30 Sep 2018 (0.6 m), 26 Sep 2021 (0.6 m), 12 Jul 2023 (0.3 m), 3 Aug 2025 (0.6 m) | regrowth classes after the cut (Aug 2025); greenness change; drapes |
| Sentinel-2 L2A | 2017–2026 | summer greenness, from the earlier PPLT-AGIKS slash-wall analysis |
| Site walk | 12 Dec 2026 | naming and checking the regrowth groups (phone GPS positions, most within 5–10 m) |

The RIGIS frames were requested from the RIGIS ImageServer at 0.15 m in EPSG:26919, all on one grid, and are named by flight month (for example RI_202603); the day within the month is not in the service name. NAIP was resampled to the 0.6 m grid. NAIP NDVI is computed from the delivered digital numbers, not surface reflectance, so it is compared between zones within a frame, never between frames.

## Processing

1. **Registration.** A sunlit crown is brighter on its south side, so correlating summer brightness with lidar canopy height peaks about 2 m north of zero on every summer frame. That is illumination, not misregistration, so no shift was applied. On ground features (lidar first-return intensity against leaf-off frames) the best shifts were 0.2–0.7 m E and 0.5–1.1 m N, with weak peaks, so RIGIS and the lidar are taken to agree within about 1 m. For NAIP, brightness correlation against RIGIS suggested shifts of 6–13 m, but a side-by-side check showed cut edges and retained clumps in the same cells in both, so those peaks were driven by season and sun angle and no shift was applied.
2. **Canopy before the cut.** The 2022 lidar canopy ≥ 5 m. Where the 2022 canopy was < 2 m but the 2016 canopy was ≥ 8 m, the 2016 height was used: a strip already opened before the 29 March flight (0.42 ha inside the harvest unit).
3. **What the cut removed.** Each 15 cm pixel of the July 2022 frame is classed as canopy where (2G − R − B) − 0.5 × (brightness − 110) > 20. This keeps 96% of reference-forest pixels and 22% of walled-interior pixels.
   - **Removed:** pre-cut canopy whose canopy fraction in a 3 m window is < 0.35. Consolidating that (closing, opening, holes filled, parts ≥ 0.15 ha) gives a 2.46 ha harvest unit.
   - **Retained:** the rest of the pre-cut canopy, still standing in July 2022.
   - **Cut by April:** removed cells already open in the April 2022 leaf-off frame (dark-pixel share < 0.10 and evergreen share < 0.06 in a 3 m window). The rest were cut April–July.
4. **Comparison zones,** as in the earlier analysis: walled interior (1.34 ha); wall band (crest ± 4 m, ± 8 m on the east side); unwalled cut beside the wall (0.71 ha); reference forest (9.6 ha).
5. **Cut ground for the RIGIS indices.** Removed cells more than 2 m from any canopy still standing after the cut: 0.77 ha inside the wall, 0.22 ha in the unwalled cut. Only 0.012 ha of the unwalled cut is more than 8 m from standing trees ≥ 8 m, so winter shadow from edges and retained trees cannot be avoided there.
6. **RIGIS indices per frame.** Evergreen share is the share of pixels with 2G − R − B > 20; the brown-leaf index is (R − B)/(R + G + B). Both use sunlit pixels only (brightness ≥ 0.75 × the frame median), because shadowed pixels are dark and bluish and fake a colour difference. Walled minus unwalled differences have 95% intervals from a 10 m block bootstrap (1,000 resamples; 600 for the all-pixel table).
7. **Land cover before the cut (circa 2021 to March 2022, 0.6 m).**
   - Canopy ≥ 5 m takes its leaf type from the share of 15 cm pixels with 2G − R − B > 30, averaged over the April 2019, April 2020 and March 2021 leaf-off frames in a 1.8 m window: < 0.12 deciduous, 0.12–0.30 mixed, ≥ 0.30 evergreen (pine).
   - 0.5–5 m is young woody; < 0.5 m is open (herbaceous, trail, bare).
   - Water is a lidar no-return area ≥ 300 m².
8. **Land cover after the cut (2025–26, 0.6 m).**
   - Canopy still standing outside the harvest unit and wall keeps its before-cut leaf class. Inside the harvest unit or the wall it is "retained legacy trees".
   - Gaps outside the cut keep their before-cut class (young woody or open). No lidar has been flown since 2022, so these are not updated.
   - **Regrowth ground** is every cell the cut removed, plus every open cell inside the harvest unit or the wall. It is split into four groups by a Gaussian mixture (scikit-learn, full covariance, 4 starts, fixed seed) on four standardised layers: NAIP 3 Aug 2025 NDVI, NIR, NIR standard deviation in a 1.8 m window, and leaf-off evergreen share (2G − R − B > 20, mean of the April 2025 and March 2026 frames, 1.8 m window).
   - The groups are named by their centres: the highest evergreen share is pine regeneration; the lowest NIR is regrowth in shade; of the other two, the greener is dense leafy cover and the other is sparse regrowth and slash.

     | Group | NDVI | NIR (DN) | NIR s.d. | Evergreen share |
     |---|---|---|---|---|
     | Dense leafy cover (saplings, shrubs or fern) | 0.246 | 178.6 | 10.3 | 0.057 |
     | Evergreen (pine) regeneration | 0.224 | 149.3 | 13.8 | 0.365 |
     | Sparse regrowth and slash | 0.178 | 145.7 | 17.2 | 0.056 |
     | Regrowth in shade (type not resolved) | 0.318 | 97.8 | 12.6 | 0.049 |

   - The slash wall is the crest ± 2.5 m; water as before.
9. **Saplings or fern: what was tried.** The prescription is about saplings, so the dense leafy group was tested against the site walk.
   - **Anchor check.** In 5 m windows around 17 spots inside the wall where the walk crossed hardwood sapling thicket, cells were 49% dense leafy cover, 29% sparse regrowth and slash, 10% pine regeneration and 10% regrowth in shade. In a fern strip 6–15 m outside the west wall they were 42% dense leafy cover, 20% sparse regrowth and slash, 11% pine regeneration and 22% other classes. Dense leafy cover holds both, so it is named for what the imagery can say.
   - **Leaf-off separation.** Brightness and texture in the leaf-off frames do separate the two anchor sets (3 m windows; separation d′ 1.3–2.2): the thicket is darker and casts more fall shadow, and the fern ground is brighter and flatter. The strongest were relative brightness in December 2024 and November 2025, and texture in April 2025. But the anchors come from only two places, so any difference between those places separates them too.
   - **A split set on the November 2025 frame** (shadow share in a 3 m window ≥ 0.07 and relative brightness < 1.25 for thicket, the reverse for fern) was limited to cells no standing tree ≥ 5 m could shade at that frame's low sun (28° above the horizon, azimuth 160–200°). That limit covers 91% of the walled regrowth ground and all of the unwalled regrowth ground, so the split was dropped. The April 2025 frame, with higher sun, also separated the anchors by texture, but a rule set on two places would not be trustworthy, so it was not applied either.
10. **Successional stages and diversity.** Each 0.6 m cell gets one of five cover stages:
    - open or sparse: open, and sparse regrowth and slash
    - young deciduous: young woody with a deciduous leaf type, and dense leafy cover
    - young evergreen: young woody with a mixed or evergreen leaf type, and pine regeneration
    - mature deciduous: deciduous forest, and retained trees with a deciduous leaf type
    - mature mixed/evergreen: mixed and evergreen forest, and retained trees of those types

    Water, the slash wall and regrowth in shade are left out. Stage diversity is the Shannon index H of the five stage shares in a zone, and evenness J = H / ln 5. It measures the mix of cover stages, not species.
11. **Prescription measures.** Walled interior against the unwalled cut: the share of regrowth ground in each group; the share of the zone in young growth (young deciduous plus young evergreen); and stage diversity before and after the cut. The 95% intervals come from a block bootstrap: 10 m blocks (17 × 17 cells) resampled with replacement within each zone, 2,000 resamples. There are 151 walled and 103 unwalled blocks on regrowth ground, and 161 and 136 over the whole zones.
12. **3D model and viewer.**
    - The display cloud keeps 2.46 million of the 7.35 million returns in the box, chosen so that every 0.6 m cell is drawn: the top return of every cell (the surface seen before the cut), one ground return of every cell picked at random (the surface seen after the cut), and a random 40% of returns within about 25 m of the harvest unit and 14% elsewhere for 3D texture. Cells are assigned from the 1 cm coordinates the viewer uses, so no point lands in a neighbouring cell.
    - Where a cell had no ground return (49,015 cells, 6.5%: 99.6% of the water cells, 12% of the evergreen, 7% of the mixed and 2.5% of the deciduous forest cells), a fill point sits at the cell centre on the lidar ground model. The viewer's "Ground fill" switch turns these off.
    - Each point carries its height above ground and the harvest class and zone of its cell, and looks up land cover and stage before or after the cut from class-code layers on the 0.6 m grid.
    - "After the cut" hides non-ground points in removed cells (129,492 points). With fill points on, every cell is still drawn after the cut. The wall is drawn as a ribbon at a schematic 1 m height after the cut, and as a dashed line before it.
    - Imagery is sampled per point: RIGIS at 0.4 m, NAIP at 0.6 m. Before the cut lists NAIP 2012–2021 and RIGIS April 2018 to August 2021; after the cut lists RIGIS April 2022 to March 2026 and NAIP 2023 and 2025.

13. **Regeneration steps at four dates.** Each 0.6 m cell gets one step, and the same nine-step legend is used for every date: water; mature canopy; gaps (young woody or open); cleared (slash and bare ground); sparse regrowth (herbs, sprouts, seedlings); dense leafy cover (shrubs, saplings or fern); pine regeneration; in shade, not resolved; slash wall.
    - **Before the cut (circa 2021):** from the before-cut successional stages.
    - **Summer 2022:** every cell the cut cleared is "cleared". The July 2022 frame shows little green on ground cleared by April (median green share 0.11 inside the wall); green on ground cut later is mostly fresh slash and crown edges, so it is not counted as regrowth.
    - **2025–26:** the after-cut land cover groups. The sparse group is split by summer green cover g, NAIP NDVI placed between bare slash (g = 0) and the uncut forest median (g = 1): g = 1 + (NDVI − forest median) / forest IQR / 2.5, clipped to 0–1. Slash on the 2023 wall crest sits near −2.5 forest IQRs. Cells with g < 0.35 are "cleared", the rest "sparse regrowth".
    - **2023–24:** the same fitted Gaussian mixture applied to NAIP 12 July 2023 (NDVI, NIR, NIR texture) and the RIGIS March 2024 leaf-off evergreen share. First, each variable's distribution in the uncut reference forest was matched to its 2025–26 distribution (5th to 95th percentiles in 5% steps), so the uncut forest serves as the common reference across sensors and dates. Refitting the model on its original cells reproduces the 2025–26 groups exactly. The sparse group is split by g as above.
    - **Reliability:** shares by zone are the robust result. Cell-by-cell change between the two dates is noisy: 63% of the 2023–24 dense leafy cells are still dense leafy in 2025–26, and some cells move backwards. Two sources feed this: classification error, and misregistration at 0.6 m.
14. **Summer greenness.** Sentinel-2 June–August NDVI by zone, 2017–2026, from the earlier analysis. Recovery is judged against the uncut forest in the same summer: a zone is back to its pre-cut level when its gap to the uncut forest is no larger than its 2018–21 mean gap (0.030 walled, 0.047 unwalled), within 0.005.
15. **Growth profile from the walk photos.** The 28 photos taken inside the wall on 12 December 2026 were read by eye for the regrowth types in view and their heights against the camera's roughly 1.5 m eye level. These are rough reads, about ±50%. Growth rates divide the heights by five growing seasons (2022–2026) for ground cleared by April 2022. Only two photos look across the wall at the unwalled side (west and north), and both show fern ground.
16. **Projection.** The tallest hardwood saplings (2–4 m now, 0.4–0.8 m a year) and white pine (0.3–1.5 m, 0.06–0.3 m a year) are carried four more seasons at the same rates, to 2030. No other step is projected. Summer greenness has saturated, so it cannot show the next change, which is in height.

17. **Inferred growth point clouds.** For each date (summer 2022, 2023–24, December 2026, 2030), every cleared cell in steps 4–8 gets modelled points on the lidar ground model, jittered within the 0.6 m cell. Heights are a cell's own random growth rate, drawn once and kept for every date, times the growing seasons since the cut: summer 2022, 0.3 inside the wall and 0 outside; 2023–24, 2 and 1.5; December 2026, 5 and 4.5; 2030, 9 and 8.5.

    | Step | Drawn as | Height growth | Points per cell |
    |---|---|---|---|
    | Dense leafy, inside | Sapling and shrub layer | 0.2–0.4 m a season; emergent saplings 0.4–0.8 in a clumped 20% of cells | 6, crown-heavy; +3 emergent |
    | Dense leafy, outside | Fern-height cover | 0.3 m a season, capped at 0.3–0.6 m | 3, in the frond layer |
    | Pine regeneration | White pine | 0.1–0.3 m a season from the second season | 4, in a cone |
    | Sparse regrowth | Herbs, sprouts, seedlings | 0.08–0.2 m a season | 2 |
    | Cleared | Slash | none; 0.1–0.6 m | 2 |
    | In shade | Marker | 0–0.3 m | 1 |

    The rates are the walk's growth profile (section 15). Dense leafy cover outside the wall is drawn as fern because that is what the views across the west and north walls show; whether hardwood saplings are in it is unknown. The 2030 layer keeps the 2025–26 steps. In total there are 666,750 points: 103,156 for summer 2022, 179,946 for 2023–24, and 191,824 each for December 2026 and 2030. The viewer packs them like the lidar, and they are also exported as one LAZ per date (point format 7, EPSG:26919 + NAVD88; RGB = step colour; extra bytes height_above_ground and regen_step).

## Results

**The cut.** Shares are of each zone's area.

| | Walled interior | Unwalled cut | Reference |
|---|---|---|---|
| Canopy before the cut | 97% | 95% | 98% |
| Cut by April 2022 | 53% | 11% | 0% |
| Cut April–July 2022 | 18% | 40% | 0% |
| Retained / standing | 26% | 44% | 98% |
| Mean height of canopy removed | 20.8 m | 16.8 m | — |

Canopy space removed (canopy height × area) is about 197,000 m³ inside the wall and 60,000 m³ in the unwalled cut. That is the volume of canopy space, not wood volume.

**Land cover, share of zone.**

| | Walled, before | Unwalled cut, before | Walled, after | Unwalled cut, after |
|---|---|---|---|---|
| Deciduous forest | 48% | 50% | 0% | 15% |
| Mixed forest | 18% | 20% | 0% | 7% |
| Evergreen (pine) forest | 31% | 24% | 0% | 12% |
| Young woody / open | 3% | 5% | 0% | 1% |
| Retained legacy trees | — | — | 26% | 10% |
| Dense leafy cover | — | — | 40% | 17% |
| Pine regeneration | — | — | 8% | 15% |
| Sparse regrowth and slash | — | — | 18% | 16% |
| Regrowth in shade | — | — | 8% | 8% |

**Against the prescription (2025–26, walled minus unwalled, 95% CI).**

| Measure | Walled | Unwalled cut | Difference |
|---|---|---|---|
| Dense leafy cover, share of regrowth ground | 54% | 31% | +23 pts (16 to 31) |
| Pine regeneration, share of regrowth ground | 11% | 27% | −16 pts (−22 to −10) |
| Sparse regrowth and slash, share of regrowth ground | 24% | 28% | −4 pts (−9 to +1) |
| Regrowth in shade, share of regrowth ground | 11% | 14% | −3 pts (−9 to +2) |
| Young growth, share of zone | 52% | 35% | +17 pts (10 to 24) |
| Stage diversity before the cut (H) | 0.83 | 0.90 | −0.07 (−0.12 to −0.01) |
| Stage diversity after the cut (H) | 1.41 | 1.60 | −0.18 (−0.24 to −0.12) |

Stage diversity rose in both zones because the cut broke up a closed canopy. Inside, young deciduous growth covers 43% of the zone, so its mix is less even than outside, where more mature canopy was kept and pine regeneration is a larger share.

**Regeneration steps, share of the ground the cut cleared** (summer 2022 was 100% cleared in both zones; 95% CI of walled minus unwalled from the 10 m block bootstrap):

| Step | Walled 2023–24 | Unwalled 2023–24 | Walled 2025–26 | Unwalled 2025–26 |
|---|---|---|---|---|
| Cleared: slash and bare ground | 32% | 48% (diff −16 pts, −24 to −8) | 4% | 14% (diff −10 pts, −15 to −6) |
| Sparse regrowth | 7% | 5% | 20% | 14% |
| Dense leafy cover | 43% | 8% (diff +36 pts, 30 to 42) | 54% | 31% (diff +23 pts, 16 to 31) |
| Pine regeneration | 11% | 34% (diff −23 pts, −29 to −17) | 11% | 27% (diff −16 pts, −23 to −10) |
| In shade, not resolved | 7% | 6% | 11% | 14% |

**Summer greenness against the uncut forest** (Sentinel-2 NDVI gap): walled 0.431 (2022), 0.081, 0.038, 0.032, 0.015 (2026), against a 2018–21 mean of 0.030, so back by 2025; unwalled 0.339, 0.141, 0.091, 0.068, 0.044, against 0.047, so back in 2026.

**Growth profile inside the wall, 12 December 2026** (eye-level reads): sapling and shrub layer 1–2 m (14 photos); tallest hardwood saplings 2–4 m (10 photos); stump-sprout clumps 2–2.5 m (2); oak saplings holding leaves 1–1.5 m (4); white pine 0.3–1.5 m (10). Fern outside the west and north walls is under 0.5 m. Carried to 2030 at the same rates: tallest hardwood saplings about 4–7 m, white pine about 0.5–2.7 m.

**Evergreen share on cut ground** (sunlit pixels, walled minus unwalled, 95% CI):
- Before the cut: Apr 2019 +0.31 (0.23–0.39), Apr 2020 +0.24 (0.15–0.33), Mar 2021 +0.12 (0.06–0.18).
- First winter after the cut: both zones near zero (Nov 2022 and Mar 2023, ≤ 0.4%).
- Since: Mar 2024 −0.065 (−0.085 to −0.045), Apr 2025 −0.141 (−0.182 to −0.106), Mar 2026 −0.040 (−0.071 to −0.013).
- Fall brown-leaf index: −0.012 (−0.017 to −0.007) in Nov 2022, the first fall after the cut; −0.001 in Dec 2024 and +0.001 in Nov 2025, both indistinguishable from zero.

**Summer greenness** (earlier analysis): Sentinel-2 walled minus unwalled was +0.060 in 2023, +0.053 in 2024, +0.035 in 2025 and +0.029 in 2026. The NAIP difference-in-differences was +0.050 (0.016–0.077).

## Accuracy and limits

- **The regrowth groups are cover, not plant type.** Dense leafy cover can be saplings, shrubs or fern, and the site walk found both under it. No accuracy figure is given because the only ground check is the two anchor areas. The groups come from one NAIP frame (August 2025).
- **No post-cut lidar.** "After the cut" removes canopy, but the model cannot show regrowth height or the wall's height, and gaps outside the cut carry their 2022 class.
- **Harvest classes are image-inferred.** Retained crowns that lean into a gap, or groups under 3 m across, can be mis-split. The harvest unit (2.46 ha) is tighter than the earlier NAIP/Sentinel-2 estimate (3.19 ha), which worked at coarser resolution.
- **Stage diversity is about cover stages.** It cannot see plant or animal species, and an evenness index falls whenever one stage dominates, as dense young growth now does inside the wall.
- **Confounds the imagery cannot separate.** Pre-cut make-up (inside was pine-heavier), cut intensity (inside heavier, which favours fast hardwood sprouts), cut timing (inside earlier) and edge setting (unwalled regrowth ground is narrow strips beside retained pines) all differ between the zones. Any of these could produce part of the differences.
- **The 2023–24 steps lean on the uncut forest as a fixed reference.** If the forest itself looked different in July 2023 than in August 2025 (season, sun angle, a 0.3 m sensor against a 0.6 m one), some of that difference carries into the cut ground. Zone shares are steadier than single cells.
- **The inferred growth point clouds are a model.** They put the step maps and the photo growth rates into 3D. Their heights are not measured, and single cells carry the step maps' noise.
- **The growth profile is a visual read** from photos along one walk route inside the wall. The projection to 2030 assumes today's growth rates hold, and that deer stay out.
- **Evergreen cover is a colour class.** It cannot tell white pine from mountain laurel, evergreen ferns, sedge or moss.

## Worth checking in the field

- Paired 2 × 2 m regeneration plots inside and outside the north and east walls, on matched ground: stems by species and height class, fern cover, and browse on oak, maple and pine. Plots spread over both zones would also give the training data to tell saplings from fern in the imagery.
- Whether the evergreen cover outside the wall is pine seedlings, laurel or fern.
- Wall height and gaps along each side.
