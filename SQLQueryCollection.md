### Vessel tracks filtered by non-geospatial criteria (from separate table/dataset)
For this query we are using the tables `cartodb_minihourly` and `cartodb_minivessel`. The former provides data points of a vessel's trajectory and the latter static data about that vessel (with same identifier). The aim is to filter out all vessel tracks according to some static criterion, here deadweight tonnes.

```
SELECT * FROM 
	(SELECT * FROM cartodb_minihourly) as mh,
	(SELECT identifier as id, vessel_group, dwt, teu, capacity, was_eu 
	FROM cartodb_minivessel
    	WHERE dwt <= 1200) as mv  	
WHERE mh.identifier=mv.id
```
