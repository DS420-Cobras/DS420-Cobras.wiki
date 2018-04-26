# Overview
**Position Data** You can get latitude/longitude data from the [KDD Cup Data site](https://biendata.com/competition/kdd_2018/data/). With a little digging you can find exact locations for all air quality, meteo, and grid points for both London and Beijing.  Don't need to depend on city names - just join the tables.

**Tools** 
- **PowerBI** can easliy render animated maps, but it will take a $5/month subscriptoin to read all of our records.
- **Tableau** doesn't render animated maps with the public version, only static maps.  Might be able to get free access to their heavier 'Desktop' version for free.
- **Python/Pandas** Should be able to do the table joins and animated renders with the right data sets, but haven't looked into this yet.

**Strategy**
The main idea is to look for spatial "neighbor" relationships, such as "northern neighbor", "southeastern" neighbor, etc. The number of individual stations is small enough, that we can probably designate this by hand. The hope is that we can take a station, it's neighbors, wind speed, wind direction, and uses those to help predict some of the air quality parameters.  Basically, "Wind is blowing toward the southwest, at 3 km/hr.  Station A is to the southwest of Station B. So A's particulate count should be similar to B's in the near future"

In order to do this, we probably need a wide table that looks somtehing like this.

|main station|northern neighbor|S neighbor|E neighbor|W neighbor|NE neighbor|and so on|
|------------|-----------------|----------|----------|----------|-----------|---------|
|station id, weather/air fields|station id, weather/air fields|station id, weather/air fields|station id, weather/air fields|station id, weather/air fields|station id, weather/air fields|

---------< Stuff below this line is old and obsolete >-------

**bj_airquality** - Includes city names, easy to render on map.  Need to verify city locations to make sure PowerBI (or whatever system we use) doesn't "guess wrong" such as finding a city name that exits in both Saudi Arabia as well as China.

**bj_grid** - Only has one city name and a three-digit grid index.  No way to determine grid size or location.  Need to check KDD site.

**bj_meterology** - Similar layout to **bj_airquality**. Easy to render on map, but same issues apply.

**ld_airquality* - No city names, has mysterious 3-letter abbreviations instead. Unable to render on a map without further research.

**ld_grid** - Same issues as **bj_grid**

# Future Ideas
As of 4/21/18, it's looking like we'll be able to take the KDD data, render it on a map (keying off of city names) and see how parameters change over time.  One thing we might want to try, is refactoring a dataframe to make it really wide such that you the regular fields for a given city, plus a bunch for the cities nearest neighbor to the west, plus fields for its neighbor to the east, etc.  The best time to do this would probably be after we've done some conventional feature engineering, to reduce the number of feature per city. 

