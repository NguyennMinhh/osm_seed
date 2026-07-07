# Option 3: Sampled Cross-Section QA/QC Plan

## Short Version

Use SQL/PostGIS to measure many small cross-sections between one fixed road line and one moving road line. Only keep samples that look like true parallel carriageway spacing. If a section is mostly in the 13 to 15 meter range, propose moving the selected moving-line nodes so the spacing becomes:

```text
14.445612052242357 meters
```

Then apply approved node moves through the local OSM API, not by direct SQL updates.

## Current Inputs

Selected road data:

```text
local/automation/data/roads.csv
```

Known reference distance:

```text
local/automation/data/points.csv
```

Reference pair from `points.csv`:

```text
fixed/moving candidate A:
  way_id = 601447097
  node_id = 6631818329
  lon/lat = 105.8493046, 20.9655139

fixed/moving candidate B:
  way_id = 601447098
  node_id = 12470393440
  lon/lat = 105.8491657, 20.9655104

distance_m = 14.445612052242357
```

The CSV result includes main roads, ramps, links, and nearby route sections. The correction workflow should not blindly edit every row.

## Decision To Confirm

Before implementation, confirm which line is fixed and which line moves.

Recommended first test:

```text
fixed line:  way_id 601447097
moving line: way_id 601447098
```

This is only a recommendation because `points.csv` currently proves the pair distance, not the intended ownership of the correction.

## Why This Is Better Than Node-To-Node

Node-to-node distance can be misleading.

Example problem:

```text
A1 on line A may not be directly across from B1 on line B.
```

So Option 3 should not pair nodes by sequence number. Instead:

1. Pick a point on the fixed line.
2. Find the nearest point on the moving line.
3. Check that the connection is close to perpendicular to the road direction.
4. Check that both road directions are locally parallel.
5. Measure that accepted cross-section.

That makes the measured distance closer to "road width between parallel centerlines" instead of "random diagonal distance between two nodes".

## Proposed Geometry Method

Use projected meter geometry for analysis:

```text
EPSG:4326  = stored OSM lon/lat coordinates
EPSG:32648 = local meter-based analysis around Hanoi/Vietnam
```

For each fixed/moving line pair:

1. Build full way geometries from real DB tables:

```text
current_way_nodes
current_nodes
current_way_tags
```

2. Transform both lines to EPSG:32648.

3. Sample the fixed line every 5 meters.

4. For each sample point:

```text
fixed_sample_point = point on fixed line
moving_nearest_point = ST_ClosestPoint(moving_line, fixed_sample_point)
distance_m = ST_Distance(fixed_sample_point, moving_nearest_point)
```

5. Compute the local tangent of each line around the sample point.

6. Accept the sample only when it passes all safety checks.

## Safety Checks

Each sampled cross-section should pass these checks before it can be used for correction.

### Distance Range

Only consider sections already close to the intended spacing:

```text
13 <= distance_m <= 15
```

Anything outside this range should be reported, not corrected automatically.

### Perpendicular Check

The connector from the fixed sample point to the moving nearest point should be almost perpendicular to the fixed road direction.

Suggested threshold:

```text
80 to 100 degrees
```

This avoids counting diagonal distances along the road.

### Parallel Direction Check

The fixed and moving line directions near the sample should be almost parallel.

Suggested threshold:

```text
local direction difference <= 15 degrees
```

Allow either same direction or opposite direction, because one-way carriageways can run in opposite OSM node order.

### Endpoint Check

Reject samples where the closest point lands too close to the start or end of the moving line.

Suggested threshold:

```text
at least 5 meters from moving-line endpoints
```

This avoids false measurements caused by way splits or tile clipping.

### Road-Type Check

For the first correction pass, include only:

```text
highway = motorway
name/ref belongs to selected CT.01 route
```

Exclude:

```text
motorway_link
trunk
trunk_link
construction
ramps
junction/merge/split areas
bridge/tunnel/layer conflicts
```

### Topology Check

Do not move nodes that are shared by unrelated ways or relation structures.

Skip:

```text
shared junction nodes
nodes used by motorway_link/trunk_link
nodes near ramps
nodes at way endpoints
nodes inside excluded bridge/tunnel/layer zones
```

## Correction Method

For accepted sections only:

1. Keep the fixed line unchanged.
2. Move nodes from the moving line.
3. For each candidate moving node:
   - find the corresponding perpendicular cross-section from the fixed line
   - compute current distance
   - compute the vector from fixed point to moving point
   - scale that vector to exactly `14.445612052242357`
   - create a proposed new lon/lat for the moving node

The movement should be small.

Suggested max move guard:

```text
max_node_move_m <= 2.0
```

If a node needs more movement, report it instead of editing it.

## Exactness Warning

Use the target as the design value:

```text
14.445612052242357
```

But do not expect every post-edit measurement to equal that value forever at infinite precision.

Practical post-edit QA threshold:

```text
abs(distance_m - 14.445612052242357) <= 0.10 meters
```

We can tighten or loosen this after seeing the first proposal.

## API Vs SQL

Use SQL/PostGIS for:

```text
detection
measurement
sampling
proposal generation
QA reports
before/after verification
```

Use the local OSM API for:

```text
approved node coordinate updates
changeset history
version checks
conflict checks
OSM-compatible mutation
```

Do not directly update `current_nodes` with SQL for source edits. It would bypass OSM API versioning and history.

## Proposed Implementation Phases

### Phase 1: Measurement SQL

Create a read-only SQL query that:

```text
reads selected ways from roads.csv or a temporary values list
builds line geometries from the DB
samples fixed line every 5 meters
finds closest points on moving line
calculates distance and angle checks
outputs accepted/rejected samples
```

Output:

```text
local/automation/data/distance_samples.csv
```

### Phase 2: Proposal SQL

Create another read-only SQL query that:

```text
chooses moving-line nodes inside accepted sections
computes proposed moved coordinates
flags unsafe nodes
does not update the DB
```

Output:

```text
local/automation/data/node_move_proposals.csv
local/automation/data/node_move_proposals.geojson
```

### Phase 3: Manual Review

Review:

```text
before distance
after predicted distance
node movement in meters
excluded samples
rejected nodes
nearby ramps/links
bridge/tunnel/layer flags
```

No API upload should happen before this review.

### Phase 4: API Changeset Preview

Generate an OSM API payload preview:

```text
osmChange modify node elements
changeset comment
source metadata
old/new lon/lat
node version checks
```

Output:

```text
local/automation/data/osmchange-preview.xml
```

### Phase 5: Apply Through Local API

Only after approval:

```text
create local API changeset
upload osmChange
close changeset
re-run Phase 1 measurement
compare before vs after
```

## Main Edge Cases

### Curves

On curves, nearest-point distance may still be valid, but node movement must follow local perpendicular direction, not a global left/right offset.

### Different Node Density

One line may have many nodes while the other has few. Sampling solves measurement, but node moves may still be sparse. If shape quality is poor, we may need to insert nodes later. For the first pass, avoid insertion.

### Split Ways

The same carriageway can be split into many OSM ways. Do not treat each row as a full road. Group or chain ways when needed.

### Ramps And Links

Ramps are intentionally not parallel to the main road. They should be excluded from correction and only used as context for exclusion zones.

### Shared Nodes

Moving shared nodes can distort ramps, bridges, or connected roads. Shared nodes should be skipped unless explicitly approved.

### Tile Edges

`roads.csv` contains tile-clipped geometries. Use the real DB geometry for edits, not the clipped CSV geometry.

### Direction Reversal

Two parallel carriageways may have opposite OSM node order. Direction comparison must handle 0 degrees and 180 degrees as parallel.

### Existing 13-15 Meter Rule

The rule should be:

```text
if most safe samples in a contiguous section are within 13 to 15 meters,
then normalize that section toward 14.445612052242357 meters.
```

Do not normalize isolated samples. Work by contiguous sections.

## Recommended Defaults For First Prototype

```text
target_distance_m = 14.445612052242357
candidate_distance_min_m = 13.0
candidate_distance_max_m = 15.0
sample_interval_m = 5.0
perpendicular_angle_min_deg = 80
perpendicular_angle_max_deg = 100
parallel_angle_tolerance_deg = 15
endpoint_buffer_m = 5.0
max_node_move_m = 2.0
post_edit_tolerance_m = 0.10
```

## Review Questions

1. Which way should be fixed for the first real correction: `601447097` or `601447098`?
2. Is a 5 meter sample interval acceptable, or do you prefer 10 meters for a smaller report?
3. Should bridge/viaduct sections be fully excluded, or only excluded when the paired line has a different `layer` or bridge/tunnel state?
4. Is `0.10m` close enough after correction, or do you want a stricter/larger tolerance?

## Recommendation

Proceed with Option 3 as:

```text
SQL/PostGIS proposal engine + local OSM API apply step
```

Do not make the API edit until the proposal CSV/GeoJSON has been reviewed.
