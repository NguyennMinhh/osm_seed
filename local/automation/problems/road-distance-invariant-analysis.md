# Road Distance Invariant Analysis

## Goal

Analyze how to keep the measured distance between parallel road lines near:

```text
14.445612052242357 meters
```

The immediate example comes from `local/automation/data/points.csv`, where the measured pair is:

```text
way_id_a = 601447097
node_id_a = 6631818329
point_a = POINT(105.8493046 20.9655139)

way_id_b = 601447098
node_id_b = 12470393440
point_b = POINT(105.8491657 20.9655104)

distance_m = 14.445612052242357
```

The related road result set is `local/automation/data/roads.csv`.

## Data Read

Files currently present in `local/automation/data`:

```text
points.csv
roads.csv
```

`roads.csv` summary:

```text
rows = 97
unique tiles = 18
unique way_ids = 63
highway counts:
  motorway = 79
  motorway_link = 16
  construction = 2
refs:
  CT.01 = 88
  CT.01;QL.1 = 5
  CT.37;CT.01;QL.1 = 4
```

The measured pair from `points.csv` is present in `roads.csv`:

```text
tile = z14 / x13009 / y7215
way_id 601447097 = CT.01;QL.1
way_id 601447098 = CT.01;QL.1
```

## DB Context Checked

The local Docker Compose database is running.

Read-only schema/PostGIS check confirmed:

```text
current_way_nodes exists
current_nodes exists
current_way_tags exists
PostGIS version = 3.6
```

This means the distance analysis can be computed from the real OSM API DB tables, not only from the CSV export.

Relevant source tables:

```text
current_way_tags
current_way_nodes
current_nodes
current_relation_tags
current_relation_members
```

## Main Interpretation

The current `points.csv` proves only one thing:

```text
One selected node on way 601447097 is 14.445612052242357 meters
from one selected node on way 601447098.
```

It does not prove that all parallel road lines are always 14.445612052242357 meters apart.

It also does not prove that every point along those two ways has the same spacing. Roads curve, split, merge, and have uneven OSM node placement.

## Important Clarification

"Keep all road distance at 14.445612052242357" can mean three different things:

1. Validation: report where road pairs deviate from the target distance.
2. Derived geometry: create a generated/analysis geometry that offsets one line from another by the target distance.
3. Source mutation: edit OSM node coordinates so the road centerlines physically become that distance apart.

The safest first step is validation. Source mutation is risky and should not be done automatically without a very specific editing policy.

## Why Exact Equality Is Risky

Do not require exact equality to:

```text
14.445612052242357
```

Reasons:

- Floating-point geometry calculations are not exact.
- OSM coordinates are rounded.
- Nodes are manually edited and not evenly spaced.
- Roads are curved.
- Parallel carriageways may widen or narrow near ramps, bridges, exits, merges, toll areas, and intersections.
- The measured value may represent one local cross-section, not a design rule for the full road.

Use a tolerance instead:

```text
target_distance_m = 14.445612052242357
tolerance_m = 0.5, 1.0, or 2.0 meters
```

Recommended initial tolerance:

```text
1.0 meter
```

## Measurement Methods

### Method 1: Node-to-Node

Compare actual OSM nodes from line A to actual OSM nodes from line B.

Pros:

- Easy to explain.
- Uses real OSM nodes.
- Good for debugging exact stored geometry.

Cons:

- Not necessarily perpendicular.
- Depends on node placement.
- Can miss the true closest distance if the nearest point lies between nodes.

This is what `points.csv` currently represents.

### Method 2: Line-to-Line Closest Point

Use:

```sql
ST_ClosestPoint(line_a, line_b)
ST_ClosestPoint(line_b, line_a)
ST_Distance(line_a, line_b)
```

Pros:

- More geometrically correct than node-to-node.
- Finds true closest points, even between nodes.

Cons:

- For long lines, the closest point may occur at an endpoint or near a ramp, not at the representative parallel section.
- If lines touch, cross, or share nodes, distance may be zero.

### Method 3: Sampled Parallel Cross-Sections

Sample one line every N meters, find the nearest point on the paired line for each sample, and measure all distances.

Example sampling interval:

```text
5 meters or 10 meters
```

Pros:

- Best for asking whether spacing stays consistent along the road.
- Produces min/avg/median/max/p95 deviation.
- Helps detect local widening/narrowing.

Cons:

- More complex.
- Requires a reliable way to pair the correct two carriageways.
- Needs filtering for ramps, bridges, merges, and tile edges.

Recommended method for this problem:

```text
Method 3 for QA,
Method 2 for quick pair inspection,
Method 1 only for node-level debugging.
```

## Edge Cases

### 1. Same Road, Multiple Ways

One carriageway is split into many OSM ways. Measuring only `601447097` vs `601447098` may cover just one local section.

Mitigation:

- Build continuous carriageway groups from relation membership, ref, name, highway type, oneway, and topology.
- Measure per paired segment, not only per raw way.

### 2. Tile Boundary Clipping

`roads.csv` contains tile-clipped geometries. A way can appear in multiple tiles, and clipped edges can create artificial endpoints.

Mitigation:

- Use real DB geometry for measurement.
- Use tile only to select an area of interest.
- Avoid using clipped geometry for final distance QA unless the tile boundary is intentionally part of the question.

### 3. Ramps And Links

`roads.csv` includes `motorway_link`. Link roads are not normal parallel carriageways.

Mitigation:

- For carriageway spacing, usually restrict to:

```sql
highway = 'motorway'
```

- Analyze `motorway_link` separately.

### 4. Mixed Refs

Rows include:

```text
CT.01
CT.01;QL.1
CT.37;CT.01;QL.1
```

This can pull in Ring Road 3 or overlapping route refs, not only the target expressway.

Mitigation:

- Prefer `wikidata=Q10840982` or relation `7461974` when measuring the Phap Van - Cau Gie Expressway.
- Use refs as secondary filters, not the primary identity.

### 5. Direction And Pairing

Parallel carriageways may run in opposite directions. Node sequence can run north-to-south on one way and south-to-north on another.

Mitigation:

- Do not assume sequence numbers line up.
- Pair by spatial proximity and direction/azimuth, not by sequence ID alone.

### 6. Curves

On curves, the inside and outside carriageways naturally have different lengths. A single constant distance may still be valid locally, but not by matching equal sequence percentages.

Mitigation:

- Sample along the centerline and measure near-perpendicular distances.
- Use local tangent/azimuth checks to avoid measuring diagonally across curves.

### 7. Bridges, Tunnels, Layers

Roads may overlap in 2D but be separated vertically.

Mitigation:

- Check tags such as:

```text
bridge
tunnel
layer
```

- Do not treat a 2D zero distance as invalid until layer/topology is checked.

### 8. Junctions, Merges, Diverges

The distance between parallel roads may intentionally change near ramps, toll areas, bridges, and junctions.

Mitigation:

- Exclude areas near `motorway_link`.
- Flag these zones separately rather than failing the whole road.

### 9. Shared Nodes Or Crossing Lines

If two candidate ways share a node or cross, the closest distance is zero.

Mitigation:

- Exclude pairs where `ST_Intersects(line_a, line_b)` unless intersections are expected.
- Exclude same-way, duplicate, or connected segments.

### 10. CRS Choice

Do not measure meters in EPSG:4326 degrees.

Recommended:

```text
EPSG:32648 for Hanoi/northern Vietnam meter calculations
EPSG:3857 only for web tile envelopes
```

Use:

```sql
ST_Transform(geom, 32648)
```

for distance measurement.

## Suggested Validation Strategy

### Step 1: Define The Target Pair Scope

For the current measured example:

```text
way_id_a = 601447097
way_id_b = 601447098
target_distance_m = 14.445612052242357
```

For full road QA:

```text
relation_id = 7461974
wikidata = Q10840982
highway = motorway
```

Avoid using only:

```text
ref = CT.01
```

because it can include other route overlaps.

### Step 2: Use A Tolerance

Start with:

```text
tolerance_m = 1.0
```

Flag:

```text
abs(measured_distance_m - 14.445612052242357) > 1.0
```

### Step 3: Measure Multiple Samples

For each candidate pair:

- Build line A and line B from `current_way_nodes` + `current_nodes`.
- Transform to EPSG:32648.
- Sample line A every 5 or 10 meters.
- For each sampled point, find nearest point on line B.
- Calculate distance and deviation.

Result columns should include:

```text
way_id_a
way_id_b
sample_index
sample_fraction
distance_m
deviation_m
point_a_geojson
point_b_geojson
distance_line_geojson
edge_case_flags
```

### Step 4: Summarize Per Pair

Aggregate:

```text
min_distance_m
avg_distance_m
median_distance_m
max_distance_m
p95_abs_deviation_m
failed_sample_count
sample_count
```

This is more useful than one closest-node distance.

## Safer "Keep Distance" Meaning

Recommended interpretation:

```text
Keep a QA table/report that identifies where distance deviates from
14.445612052242357 meters by more than the configured tolerance.
```

Avoid interpreting the goal as:

```text
Automatically move OSM nodes until every road is exactly 14.445612052242357 meters apart.
```

That would be unsafe because:

- It can damage real-world surveyed geometry.
- It can break topology at junctions.
- It can move bridges, ramps, and intersections incorrectly.
- It can conflict with OSM editing rules and source data.

## Recommended Output Artifacts

Create these later if this problem moves from analysis to implementation:

```text
local/automation/solution/distance_pair_samples.sql
local/automation/solution/distance_pair_summary.sql
local/automation/data/distance_samples.csv
local/automation/data/distance_summary.csv
```

## Open Questions

1. Should the target distance apply only to the two ways `601447097` and `601447098`, or to every parallel carriageway in relation `7461974`?
2. What tolerance is acceptable: 0.5m, 1m, 2m, or another value?
3. Should ramps (`motorway_link`) be excluded from the invariant?
4. Should tile clipping be part of the rule, or should measurement use full DB geometries?
5. Are deviations near interchanges, bridges, toll areas, and merges allowed?

## Initial Recommendation

Do not enforce exact geometry changes yet.

First create a validation query that measures sampled line-to-line distances from the real DB and flags deviations from:

```text
14.445612052242357 +/- 1.0 meters
```

Use the current node pair in `points.csv` as a known reference example, not as proof that the whole road should have that exact spacing everywhere.
