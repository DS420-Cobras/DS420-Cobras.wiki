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
- PoserBI/mapbox provides more variation in backdrop maps
  - Outdoor basemap lets you see which points are in flat vs. mountainous terrain.  
  - Satellite basemap lets you see which points are forest, farm, arid, city environments. 
Could add a "terrain_type" field.

|station_id      |longitude  |latitude   |StationType|SubType|terrain_type|environment|
|----------------|-----------|-----------|-----------|-------|------------|-----------|
|shunyi_meo      |116.6152778|40.12666667|meo        |na     | mountains  |forest     |
|beijing_grid_001|115        |39.1       |grid       |na     | hills      |arid       |
|dongsi_aq       |116.417    |39.929     |aq         |Urban  | flat       |farm       |