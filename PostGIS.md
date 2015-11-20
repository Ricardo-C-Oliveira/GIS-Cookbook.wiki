### These are some queries that I've developed and that may be useful to someone else.

**Nearest Neighbor Problem:**  
We have two datasets, one with bus stops and another with fire stations in Denver. How to find which fire stations is the closest to a given bus stop? The queries below find which fire station is the closest to all other bus stops and draw a line between those for visualization purposes.

```sql
drop table if exists bus_dfd_dist;
drop table if exists bus_dfd_dist_lines;

create table bus_dfd_dist as
select stopname, busstop.geom as geom,
(select station_nu from firestations order by busstop.geom <#> firestations.geom limit 1) as fire_station, 
ST_Distance(busstop.geom, (select geom from firestations order by busstop.geom <#> firestations.geom limit 1)) as dist
from busstop, neighborhoods 
where ST_Within(busstop.geom, neighborhoods.geom) 
order by dist;

select AddGeometryColumn('bus_dfd_dist', 'fire_geom', 3502, 'POINT', 2);

update bus_dfd_dist as b
set fire_geom = f.geom
from firestations as f
where b.fire_station = f.station_nu;

create table bus_dfd_dist_lines as
select ST_MakeLine(geom,fire_geom), fire_station
from bus_dfd_dist
group by geom, fire_geom, fire_station;
```
The final result looks like this:
![bus_dfd_dist](https://cloud.githubusercontent.com/assets/12177731/11307759/623f4d14-8f77-11e5-9de9-75703bed1323.png)