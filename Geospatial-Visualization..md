# Overview
**bj_airquality** - Includes city names, easy to render on map.  Need to verify city locations to make sure PowerBI (or whatever system we use) doesn't "guess wrong" such as finding a city name that exits in both Saudi Arabia as well as China.

**bj_grid** - Only has one city name and a three-digit grid index.  No way to determine grid size or location.  Need to check KDD site.

**bj_meterology** - Similar layout to **bj_airquality**. Easy to render on map, but same issues apply.

**ld_airquality* - No city names, has mysterious 3-letter abbreviations instead. Unable to render on a map without further research.

**ld_grid** - Same issues as **bj_grid**

# Future Ideas
As of 4/21/18, it's looking like we'll be able to take the KDD data, render it on a map (keying off of city names) and see how parameters change over time.  One thing we might want to try, is refactoring a dataframe to make it really wide such that you the regular fields for a given city, plus a bunch for the cities nearest neighbor to the west, plus fields for its neighbor to the east, etc.  The best time to do this would probably be after we've done some conventional feature engineering, to reduce the number of feature per city. 

