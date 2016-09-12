# Preparing the nations raster

1. Download the [Natural Earth countries shapefile](http://www.naturalearthdata.com/downloads/10m-cultural-vectors/10m-admin-0-countries/)
2. Rasterize it using [GDAL](http://www.gdal.org). The following command also clips it to the same extent as our other layers, and makes sure the output raster has the same resolution as the other layers:
``gdal_rasterize -l ne_10m_admin_0_countries -te -180.0000000 84.0000000 180.0000000 -57.0000000 -tr 0.00833333 0.00833333 -a UN_A3 ne_10m_admin_0_countries.shp ne_10m_admin_0_countries.tiff``

3. In order to assign cells to a country that do have population in the population raster, but don't belong to a country, run ``python nibble.py``

That's all ¯\\_ _(ツ)_ _/¯