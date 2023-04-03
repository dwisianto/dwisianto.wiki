

- https://www.donike.net/spatial-data-infrastructure-dashboard-using-flask-plotly-dash/
- https://github.com/darribas
- https://harryreeve.medium.com/how-to-connect-plotly-dash-to-a-sql-database-e9a7fbdf1673

### Plotly-geo-pandas

- http://geoffboeing.com/2014/09/using-geopandas-windows/
- https://pypi.org/project/plotly-geo/#files


### Multipage plotly dash

- https://github.com/AnnMarieW/dash-multi-page-app-demos

### 

- https://nbviewer.org/github/carnot-technologies/MapVisualizations/tree/master/


### Shapefile to PlotlyDash

1 - Install geopandas (This can be tricky, it’s easier if you use Anaconda, otherwise you have to install some components manually with pip - [python - how to successfully install pyproj and geopandas? - Stack Overflow 112](https://stackoverflow.com/questions/34427788/how-to-successfully-install-pyproj-and-geopandas)). geopandas is helpful to read a shapefile as a pandas DataFrame.

2 - read your shapefile into a Pandas DataFrame:

```
    import geopandas as gpd
    geodf = gpd.read_file('path_to_shp_file')
```

3 - Create a GeoJSON file and read it:
```
    geodf.to_file("path_to_GeoJSON _file", driver = "GeoJSON")
    with open("path_to_GeoJSON _file") as geofile:
    j_file = json.load(geofile)
```

So now you have successfully converted a shapefile into an appropriate format (GeoJSON) for plotly to read.

4 - IMPORTANT - When creating the plot You’ll need to have a feature-id associated with each feature, so you can associate the GeoJSON-formatted geometry with the z attribute ([Mapbox Choropleth Maps | Python | Plotly 871](https://plot.ly/python/mapbox-county-choropleth/)). If you did not have an id in the first place, you can add it, since this j_file is basically a big dict (there’s probably a better way of doing this though):
```
    i=1
    for feature in j_file["features"]:
        feature ['id'] = str(i).zfill(2)
        i += 1
```

5 - Just follow the example instructions ([Mapbox Choropleth Maps | Python | Plotly 871](https://plot.ly/python/mapbox-county-choropleth/)) and add data indexed by the same ‘id’ as the j_file. the locations attribute of the Choroplethmapbox chart should be a list (or a column of a pandas DataFrame) with the same values as the the ‘id’ key values in the j_file. The z attribute should have the values in the same order.

- Here [https://plot.ly/~empet/15238 2.1k](https://plot.ly/~empet/15238) is a step by step conversion of a shapefile to a geojson dict to be used in the definition of a Choroplethmapbox.