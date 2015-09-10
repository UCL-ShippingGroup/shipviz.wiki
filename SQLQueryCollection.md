#### Training files to be imported as datasets

* `cartodb_minihourly.csv` provides data points of a vessel's trajectory, imported colomns are: 
    - `cartodb_id` (row number, created on data import by CartoDB)
    - `the_geom` (lon/lat pairs, created on data import by CartoDB)
    - `eu_trip` (boolean, data point belongs to a trip from/to EU)
    - `identifier` (number, unique vessel identifier)
    - `latitude` (number, vessel lat-location)
    - `longitude` (number, vessel lon-location)
    - `speed` (number, vessel speed)
    - `time` (date, reporting time)
    - `total_co2`(number, emitted co2 within that hour)

* `cartodb_minivessel.csv` provides static data about vessels, imported columns are:
    - `cartodb_id` (row number, created on data import by CartoDB)
    - `the_geom` (here null)
    - `capacity` (number, in cubic metres)
    - `dwt` (number, in tonnes)
    - `identifier` (number, unique vessel identifier, same as in `cartodb_minihourly`)
    - `teu` (number, in twenty-foot equivalent units)
    - `vessel_group` (string, vessel group)
    - `was_eu` (boolean, vessel did at least one EU trip in that year)

* `ecas_no_continent.zip` provides the geometry of ECAs (emission control areas). Note that this version has minor inaccuracies along the coast line. Imported columns are:
    - `cartodb_id` (row number, created on data import by CartoDB)
    - `the_geom` (polygon, created on data import by CartoDB)
    - `eca` (string, name of ECA)

#### Vessel tracks filtered by non-geospatial criteria (from separate table/dataset)
For this query we are using the tables `cartodb_minihourly` and `cartodb_minivessel`. The aim is to filter out all vessel tracks according to some static criterion, here deadweight tonnes.

```
SELECT * FROM 
	(SELECT * FROM cartodb_minihourly) AS mh,
	(SELECT identifier AS id, vessel_group, dwt, teu, capacity, was_eu 
	FROM cartodb_minivessel
    	WHERE dwt <= 1200) AS mv  	
WHERE mh.identifier=mv.id
```

#### Vessel tracks filtered by geospatial criteria (e.g. shapefile)
For this query we are using the table `cartodb_minihourly` and `ecas_no_continent`. 

```
SELECT * FROM 
	(SELECT * FROM cartodb_minihourly) AS mh,
	(SELECT the_geom_webmercator AS gwm FROM ecas_no_continent
     	WHERE eca = 'North_Sea'
     	OR eca = 'Baltic_Sea') AS shp
WHERE ST_WITHIN(mh.the_geom_webmercator, shp.gwm)
```

#### Create buffer around shapefile
For this query we are using the table `ecas_no_continent`.

```
SELECT cartodb_id,
ST_Transform(ST_Buffer(the_geom,1), 3857) as the_geom_webmercator
FROM ecas_no_continent
```

#### Make lines out of points
See [here](https://github.com/UCL-ShippingGroup/shipviz/wiki/CartoDBMakeline)