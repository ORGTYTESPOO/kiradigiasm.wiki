# Most common use cases (or user stories)  
|User story|used for|Data has to be updated|How many assets involved|
| ---- | ----  | ----  | ---- |
|Square metres of areas|reporting|once a night|2000 - 60 000 assets|
|Updating equipment|operative|instantly | max. 500 assets/day|
|Inserting equipment|operative|instantly | max. 10 assets/day| 
|Deleting equipment|operative|instantly | max. 10 assets/day| 
|Calculating length of streets and pavements grouped by the surface material|reporting|once a night|2000-60 000 assets|
|Playground Equipment lists grouped by location, address, model | reporting | once a night | max. 50 assets|
|Equipment lists grouped by location, address, model | reporting | once a night | ca. 10 000 - 30 000 assets|
|Inserting surface layers|operative|instantly|?|
|Inserting collected data mass of traffic signs | DW | once | ? |

  
## 1. Example of a performace test in PostgreSQL - Reporting areas
### 1.1 Separate area tables for streets and green areas

1.   `EXPLAIN ANALYZE`
1.   `SELECT SUM(ST_Area(geom)) AS area, `
1.   `maintenanceclasstext`
1.   `FROM street`
1.   `GROUP BY maintenanceclasstext`
1.   `UNION `
1.   `SELECT SUM(ST_Area(geom)) AS area, `
1.   `maintenanceclasstext`
1.   `FROM green`
1.   `GROUP BY maintenanceclasstext`
1.   `;`

* `HashAggregate  (cost=20264.24..20264.45 rows=21 width=546) (actual time=1092.138..1092.143 rows=23 loops=1)`
* `  Group Key: (sum(st_area(street.geom))), street.maintenanceclasstext`
* `  ->  Append  (cost=4642.20..20264.13 rows=21 width=546) (actual time=69.287..1092.118 rows=23 loops=1)`
* `        ->  HashAggregate  (cost=4642.20..4642.27 rows=7 width=862) (actual time=69.286..69.287 rows=8 loops=1)`
* `              Group Key: street.maintenanceclasstext`
*               `->  Seq Scan on street  (cost=0.00..4429.54 rows=28354 width=862) (actual time=0.006..9.192 rows=28354 loops=1)`
*         `->  HashAggregate  (cost=15621.52..15621.66 rows=14 width=388) (actual time=1022.816..1022.820 rows=15 loops=1)`
*               `Group Key: green.maintenanceclasstext`
*               `->  Seq Scan on green  (cost=0.00..14279.01 rows=179001 width=388) (actual time=0.026..649.096 rows=179001 loops=1)`
* `Planning time: 0.081 ms`
* `Execution time: 1092.224 ms`

### 1.2 Joined area tables

1. `EXPLAIN ANALYZE`
1. `SELECT SUM(ST_Area(geom)) AS area, `
1. `maintenanceclasstext`
1. `FROM assetarea`
1. `GROUP BY maintenanceclasstext`
1. `;`

* ` HashAggregate  (cost=17852.80..17853.00 rows=20 width=463) (actual time=439.457..439.464 rows=21 loops=1)`
* `   Group Key: maintenanceclasstext`
* `   ->  Seq Scan on assetarea  (cost=0.00..16483.60 rows=182560 width=463) (actual time=0.025..78.140 rows=182560 loops=1)`
* ` Planning time: 0.045 ms`
* ` Execution time: 439.510 ms`