# Spatial-Suitability-Analysis-for-Low-Income-Housing-Sites-in-Merced

A multi-criteria decision analysis (MCDA) project that identifies geographic
parcels suitable for low-income housing development in the City of Merced.
Built in ArcGIS Pro as part of ENGR 180 (Spatial Analysis & Modeling) at
UC Merced, December 2025.

> **TL;DR** — Given 6 input datasets and 5 weighted criteria from a real
> RFP-style brief, the analysis filters ~22 mi² of city + sphere-of-influence
> land down to 2 candidate site polygons through a reproducible geoprocessing
> pipeline.

---

## Problem framing (for a non-GIS audience)

This is a **constraint-satisfaction + weighted-scoring problem** dressed up
in maps. The structure is the same as any multi-criteria optimization:

1. Start with a candidate space (every parcel in the city)
2. Apply hard constraints (must be residentially zoned, must be open land)
3. Apply soft constraints with weights (distance from rail, distance from
   schools, etc.)
4. Compute the feasible region — the intersection of all constraints
5. Return the surviving candidates

The twist is that the constraints are *spatial*. "At least 2 miles from rail
lines" isn't a scalar comparison — it's a geometric buffer-and-subtract over
polygon geometry. That's what GIS tooling is for: it turns spatial predicates
(`within`, `intersects`, `buffered_by`) into composable operations.

---

## The RFP

The City of Merced is seeing rapid population growth and a tight affordable
housing supply. They need to identify specific land parcels that:

- Are within city limits or sphere of influence
- Are zoned residential
- Sit on open (undeveloped) land
- Are reasonably close to schools and parks (livability)
- Are far enough from rail lines (noise, safety)

The deliverable is a polygon or set of polygons that satisfy all of the
above, with documented reasoning for each criterion.

---

## Inputs

| Layer | Type | Source |
|---|---|---|
| Parks | Point/Polygon | City of Merced |
| Schools (elementary, middle, high) | Point | City of Merced |
| Zoning | Polygon | City of Merced |
| Parcel boundaries | Polygon | Merced County |
| Rail lines + road lines | Line | City of Merced |
| General Plan | Polygon | City of Merced |
| City limits + Sphere of Influence | Polygon | City of Merced |

All layers were projected to a common coordinate system (NAD 1983 StatePlane
California III) before analysis to ensure distance calculations are accurate.

---

## Criteria & weights

The criteria below were derived from the RFP and weighted to reflect their
relative importance. Weights sum to 100%.

| Criterion | Weight | Rationale |
|---|---:|---|
| ≥ 0.2 mi from nearest park | 33% | Highest weight — park proximity is a primary livability indicator for affordable housing |
| ≥ 2 mi from rail lines | 25% | Noise + safety; rail corridors cut through much of Merced |
| Within 1.2 mi of elem/middle school, 1.5 mi of high school | 17% | School access for families |
| On open (undeveloped) land | 15% | Avoid displacement / teardown costs |
| Within residential zoning | 10% | Hard constraint, low weight because it's binary |

---

## Pipeline

The workflow is implemented as an ArcGIS Pro ModelBuilder graph. In
pseudocode:

```
# 1. Constrain the candidate space
candidates = parcels ∩ city_limits
candidates = candidates ∩ residential_zoning

# 2. Build exclusion zones from soft constraints
exclude_rail    = buffer(rail_lines, 2_miles)
include_parks   = buffer(parks, 0.2_miles, side='outside')
include_schools = buffer(schools_elem ∪ schools_mid, 1.2_miles)
                ∪ buffer(schools_high, 1.5_miles)

# 3. Filter
sites = candidates
sites = sites − exclude_rail
sites = sites ∩ include_parks
sites = sites ∩ include_schools

# 4. Restrict to open land (custom feature layer)
sites = sites ∩ open_land
```

Each step is a single geoprocessing tool: `Buffer`, `Intersect`,
`Erase`, `Select Layer By Attribute`, `Clip`. The full ModelBuilder
diagram is in `/diagrams/conceptual_model.png`.

---

## Output

Two final candidate polygons, identified by:

- **General Plan IDs:** 500, 318
- **Parcel IDs:** 001, 009, 021
- **Zoning IDs:** 3, 5, 10

The two polygons differ because of a refinement step: the initial output
covered some parcels already developed. I built a custom feature layer to
select only the open-land subset, producing the second (smaller, more
defensible) polygon.

See `/maps/final_site.png` for the rendered output.

---

## Limitations

A few honest notes on what this analysis does *not* do:

- **The 2-mile rail buffer is conservative.** Rail corridors traverse most
  of Merced, so this single constraint eliminates the majority of otherwise
  viable land. A graded weight (e.g., distance-decay function) would be
  more nuanced than a hard threshold.
- **The General Plan data is dated.** Several "planned development" parcels
  in the dataset have actually been built out in the years since the data
  was published. The analysis treats them as undeveloped.
- **No environmental layer.** Flood zones, air quality, and contaminated
  sites should ideally be additional exclusion criteria. The dataset
  provided didn't include these.
- **No cost layer.** Suitable ≠ affordable. A future iteration would join
  parcel valuations and existing land use to filter for economic
  feasibility.

---

## Repository contents

```
.
├── README.md                       # this file
├── infographic/
│   └── final_project_brochure.pdf  # Project Infographic
├── diagram/
│   └── conceptual_model.svg        # ModelBuilder workflow graph
├── maps/
│   ├── input_layers/               # rendered input layer maps
│   ├── intermediate/               # buffer/intersect outputs
│   ├── final_site_zoomedout.pdf    # final map of final site zoomed out
│   └── final_site_zoomedin.pdf     # final map of final site zoomed out      
├── project_files/
    └── merced_housing.zip          # .aprx + geodatabase (requires ArcGIS Pro)

```

---

## Tools

- **ArcGIS Pro 3.x** — core geoprocessing
- **ModelBuilder** — workflow orchestration
- **Python / arcpy** (where scripted) — automation of repeated buffer ops

---

## Author

Djeinabou Bah — BS Computer Science & Engineering, UC Merced (2026)
[Portfolio](https://djeinabou-bah.dev) · [LinkedIn](https://linkedin.com/in/djeinabou-bah) · djeinabou.bodie@gmail.com