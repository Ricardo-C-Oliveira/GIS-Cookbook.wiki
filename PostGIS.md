### These are some queries that I've developed and that may be useful to someone else.

**Nearest Neighbor Problem:**  
We have two datasets, one with bus stops and another with fire stations in Denver. How to find which fire stations is the closest to a given bus stop? The queries below find which fire station is the closest to all other bus stops and draw a line between those for visualization purposes.

```sql
create table closest_fire_bus as
select closest.bus_stop,
		closest.fire_station,
		ST_MakeLine(closest.busgeom, closest.firegeom),
		closest.dist
from (
select stopname as bus_stop, busstop.geom as busgeom,
(select station_nu from firestations order by busstop.geom <#> firestations.geom limit 1) as fire_station, 
(select geom from firestations order by busstop.geom <#> firestations.geom limit 1) as firegeom,
ST_Distance(busstop.geom, (select geom from firestations order by busstop.geom <#> firestations.geom limit 1)) as dist
from busstop, neighborhoods 
where ST_Within(busstop.geom, neighborhoods.geom) 
) as closest
order by dist;
```
The final result looks like this:
![bus_dfd_dist](https://cloud.githubusercontent.com/assets/12177731/11307759/623f4d14-8f77-11e5-9de9-75703bed1323.png)

**Closest Pair of Points Problem:**   
Given 10 points at random in space how can we find which pair has the smallest distance?

Duplicate the point table:   
```sql
select * into pts_2 from pts
```
Query that will compare the distances between all pairs:
```sql
select pts.id, pts_2.id, ST_Distance(pts.geom, pts_2.geom) as dist from pts, pts_2 order by dist
```
