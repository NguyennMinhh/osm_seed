# OSM Road Adjustment Discussion Summary

## Context

The project is running an `osm-seed` stack using `apidb_export.osm.pbf`:

- OpenStreetMap Rails web/API on `http://localhost`
- OSM API PostgreSQL DB exposed on `localhost:5433`
- PBF imported into the OSM API database
- Admin user configured for local editing

Several local setup issues were found and fixed:

- DB port was changed from host `5432` to `5433`.
- `changesets_id_seq`, `current_nodes_id_seq`, `current_ways_id_seq`, and `current_relations_id_seq` were reset after import so new edits do not collide with imported IDs.
- Web config was adjusted for memcache, OAuth IDs, and CGImap disablement so login, map API, and web editing can work.

The OpenStreetMap website source was cloned at the exact commit used by the container:

```text
references/openstreetmap-website
commit: a244e419719ded592fb87e7ffd360f6e462a0d67
```

## How OSM API Stores Road Geometry

OSM does not store roads as GIS `LineString` objects.

The core model is:

- `node`: a point with `lat`, `lon`, `id`, `version`, and tags.
- `way`: an ordered list of node references plus tags.
- `relation`: a higher-level grouping of nodes, ways, or relations.

A road `way` looks like this:

```xml
<way id="456" version="7" changeset="123">
  <nd ref="101"/>
  <nd ref="102"/>
  <nd ref="103"/>
  <tag k="highway" v="residential"/>
</way>
```

The road shape is derived from the coordinates of nodes `101`, `102`, and `103`.

## Important API Patterns

### Load OSM Data by BBox

```http
GET /api/0.6/map?bbox=minlon,minlat,maxlon,maxlat
Authorization: Bearer <token>
Accept: application/xml
```

Response contains nodes, ways, and relations needed for the requested bbox.

### Create a Changeset

```http
PUT /api/0.6/changeset/create
Authorization: Bearer <token>
Content-Type: application/xml
```

```xml
<osm>
  <changeset>
    <tag k="created_by" v="qgis-osm-road-sync"/>
    <tag k="comment" v="adjust road geometry"/>
  </changeset>
</osm>
```

The response is the changeset ID.

### Move an Existing Node

```xml
<osmChange version="0.6" generator="qgis-osm-road-sync">
  <modify>
    <node id="101" version="3" changeset="123" lat="20.1001234" lon="105.8005678"/>
  </modify>
</osmChange>
```

The server checks the node version, writes history, updates the current node, and returns the new version.

### Insert One or More Nodes Into a Way

New nodes use negative temporary IDs on the client side.

```xml
<osmChange version="0.6" generator="qgis-osm-road-sync">
  <create>
    <node id="-1" changeset="123" lat="20.1001000" lon="105.8001000"/>
    <node id="-2" changeset="123" lat="20.1002000" lon="105.8002000"/>
  </create>

  <modify>
    <way id="456" version="7" changeset="123">
      <nd ref="101"/>
      <nd ref="-1"/>
      <nd ref="-2"/>
      <nd ref="102"/>
      <nd ref="103"/>
      <tag k="highway" v="residential"/>
    </way>
  </modify>
</osmChange>
```

The server maps temporary IDs to real IDs in the `diffResult`.

### Close the Changeset

```http
PUT /api/0.6/changeset/123/close
Authorization: Bearer <token>
```

## Key Design Decision

Do not write road edits directly into the OSM API database.

All road edits should go through the OSM API using changesets and `osmChange`. Direct SQL writes would bypass versioning, history, changeset attribution, validation, and consistency checks.

## QGIS and PostGIS Workflow

The best workflow is not a full OSM editor inside QGIS. The scope should be smaller:

```text
OSM API DB = source of truth for roads
PostGIS = working/analysis database for custom map building
QGIS = visual editing and review environment
Sync tool/plugin = converts approved road edits into OSM API changesets
```

Recommended separation:

- Road network: synced from OSM and edited back through OSM API.
- Business polygons: stored only in PostGIS.
- Polygon data does not need to be pushed into OSM.

## Road Editing Scope

The useful MVP road-editing operations are:

1. Move existing OSM nodes.
2. Insert new nodes into existing OSM ways.
3. Upload approved changes as `osmChange`.

Avoid full relation editing in the MVP.

Minimum local model required:

```text
way_id
way_version
ordered_node_refs
node_id
node_version
lat
lon
is_new
dirty_action
```

The plugin/tool should not let users freely edit a LineString and then guess OSM topology afterward. It should force OSM-aware operations:

- Move OSM node.
- Insert OSM node on a selected way segment.
- Rebuild way geometry from ordered node references.

## Automatic Adjustment Risk

Fully automatic road adjustment is not safe if based only on the OSM network.

The largest risks are:

- parallel roads
- multi-level roads
- bridge/tunnel/layer differences
- split-merge road segments
- roads with shared nodes
- slip roads and link roads
- complex intersections
- stale or offset imagery
- noisy GPS traces

If fully automated edits are run repeatedly, the road network can drift farther from reality.

## Recommended Adjustment Strategy

Use automation to generate proposals, not to upload blindly.

Suggested queues:

```text
Safe proposals
  Simple roads, single candidate, low ambiguity.

Assisted review
  Some ambiguity, tool suggests candidate but human confirms.

Hard cases
  Parallel roads, multi-level roads, split-merge corridors.
  No automatic upload.
```

Suggested thresholds:

```text
GPS runtime snap: 30m
Ignore small road mismatch: < 5m
Auto-detect proposal: >= 8m
Normal proposal range: 8-20m
Manual review: > 5m or ambiguous
Hard block automatic move: > 20m
Critical issue: > 30m
```

These are starting values and should be tuned with real GPS data and operational review.

## GPS Probe Data

Raw user GPS is a valuable evidence source, especially because it includes:

- raw latitude/longitude
- timestamp
- currently snapped `osm_id`

It should be used to:

1. Detect geometry offsets.
2. Detect snap instability.
3. Detect missing roads or wrong topology.
4. Prioritize road issues by real user impact.

GPS should be aggregated by trip/session and by snapped `osm_id`; individual points should not be treated as ground truth.

Useful metrics:

```text
point_count
trip_count
unique_user_count
median_offset_to_osm_way
heading_difference
offset_consistency
date_range
candidate_ambiguity
```

If GPS points are consistently offset from a single unambiguous road, the system can create a road-adjustment proposal.

If multiple parallel candidate roads exist within the snap radius, GPS should flag ambiguity instead of driving automatic adjustment.

## Other Evidence Sources

### Satellite Imagery

Useful for visual road geometry verification.

Risks:

- imagery may be stale
- georeferencing may be offset
- roads may be blocked by trees/clouds/buildings

### Mapillary / Street View

Useful for ground-level verification:

- road existence
- one-way signs
- access restrictions
- lane/turn restrictions
- road names

Risks:

- uneven coverage
- stale imagery
- harder to automate reliably

### Google Routing API

Useful as a reference signal for routing/topology issues:

- compare OSM route vs Google route
- detect missing connections
- detect wrong one-way or turn restrictions
- prioritize review areas

Do not copy Google geometry into OSM or use Google polyline directly for OSM edits.

## Proposed Operational Workflow

```text
1. Ingest OSM road network.
2. Build internal road base / routing graph.
3. Ingest raw GPS traces.
4. Optionally compare against Google route outputs.
5. Use satellite/Mapillary as supporting evidence.
6. Detect road mismatch, snap instability, and topology issues.
7. Generate road adjustment proposals.
8. Classify proposals by risk and confidence.
9. Review ambiguous or high-impact cases.
10. Upload approved road edits through OSM API changesets.
11. Refresh OSM data and rebuild the road base.
12. Monitor routing and snap quality after publication.
```

## Main Conclusion

QGIS integration is feasible, but it should be an OSM-aware road adjustment tool, not a general OSM editor.

The safest and most useful MVP is:

- load OSM road data by bbox
- show nodes and ways in QGIS
- allow moving nodes
- allow inserting nodes into ways
- generate `osmChange`
- upload approved changes through OSM API
- use GPS, Google routing, satellite, and Mapillary as evidence for proposal generation and review

Automatic edits should be limited to low-risk cases. Complex road corridors should be flagged for review rather than edited automatically.
