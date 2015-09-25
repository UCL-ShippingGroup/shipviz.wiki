Note this wiki is under construction.

###ECA areas 
A shapefile containing the [US ECAs](http://www.imo.org/blast/blastDataHelper.asp?data_id=28815&filename=190%2860%29.pdf) and the [EU ECAs](http://www.atobviaconline.com/helpFiles/PortToPort/index.html?seca_and_eca_areas.htm) is needed to perform filtering on vessels that have crossed the boundaries of those areas.

Part of the process has been documented in [issue #17](https://github.com/UCL-ShippingGroup/shipviz/issues/17). The resultant shapefiles have been stored in [this repo](https://github.com/UCL-ShippingGroup/shipviz/tree/master/examples/ECA/areas), together with the a shapefile describing continental land boundaries.

The continents shapefile has been used to filter out the part of the ECAs that is overlapping continental land, including lakes. This shapefile is not a very precise description of the boundaries, so it's likely the process of filtering out the land subarea needs to be repeated when a better description of the continents is found. In order to do that, these are the steps that need to be followed:

1. Open QGIS.
1. Import [the unfiltered ECAs shapefile](https://github.com/UCL-ShippingGroup/shipviz/blob/master/examples/ECA/areas/ECAs.shp): Layer -> Add Layer -> Add Vector Layer. Browse for "ECAs.shp". 
1. Repeat process for [the continents shapefile](https://github.com/UCL-ShippingGroup/shipviz/blob/master/examples/ECA/areas/continents/continent.shp).
1. To __remove the continental area from the ECAs__: Vector -> Geoprocessing Tools -> Difference. Select the continent layer as input and the ECAs layer as difference. Save the results in another shapefile and click OK.

That's it!

These are the 6 ECAs displayed in QGIS:

![ECAs_displayed_at_QGIS](https://raw.githubusercontent.com/UCL-ShippingGroup/shipviz/master/examples/ECA/areas/ECAs_QGIS.png)