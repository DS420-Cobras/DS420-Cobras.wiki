Notes
- Created a "master point table" of grid, meo, and aq points for Beijing

|station_id      |longitude  |latitude   |StationType|SubType|
|----------------|-----------|-----------|-----------|-------|
|shunyi_meo      |116.6152778|40.12666667|meo        |na     |
|beijing_grid_001|115        |39.1       |grid       |na     |
|dongsi_aq       |116.417    |39.929     |aq         |Urban  |

- Point-Type Summary

|City    |type|Count|
|--------|----|-----|
|Beijing |meo |18   |
|Beijing |grid|651  |
|Beijing |aq  |35   |

- Can visualize all points together, colored based on station type (grid vs. meo vs. dq)
- PowerBI/esri lets us see each point type with a distinct color
- PoserBI/mapbox provides more variate in backdrop maps
  - Can see which points are in flat vs. mountainous terriain.  Could add a "terrain_type" field.

|station_id      |longitude  |latitude   |StationType|SubType|terrain_type|
|----------------|-----------|-----------|-----------|-------|------------|
|shunyi_meo      |116.6152778|40.12666667|meo        |na     | mountains  |
|beijing_grid_001|115        |39.1       |grid       |na     | hills      |
|dongsi_aq       |116.417    |39.929     |aq         |Urban  | flat       |