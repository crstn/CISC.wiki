# Preparing the nations raster

1. Download the [Natural Earth countries shapefile](http://www.naturalearthdata.com/downloads/10m-cultural-vectors/10m-admin-0-countries/)
2. Replace UN_A3 in some features in `ne_10m_admin_0_countries.shp` attribute table as follows, save as `ne_10m_admin_0_countries_updated.shp`. There will still be some cells with UN_A3 code -99, i.e., they won’t correspond to any country in our CSVs, but these areas are either so small or uninhabited anyway that they don’t have any significance for our analysis.
    - Kosovo: 688 (Kosovo is not an accepted state, part of Serbia)
    - Norway: 578 (Country code is missing in file for some reason)
    - Somaliland: 706 (Internationally recognized as region of Somalia)
    - Taiwan: 158 (158 is the UN code for Taiwan according to [https://en.wikipedia.org/wiki/ISO_3166-1_numeric](https://en.wikipedia.org/wiki/ISO_3166-1_numeric). This number also shows up in the population projection CSVs under Asia as ‘Other non-specified areas’, which makes sense. )

3. Rasterize it using [GDAL](http://www.gdal.org). The following command also clips it to the same extent as our other layers, and makes sure the output raster has the same resolution as the other layers:
``gdal_rasterize -l ne_10m_admin_0_countries_updated -te -180.0000000 -57.0000000 180.0000000 84.0000000 -tr 0.00833333 0.00833333 -a UN_A3 ne_10m_admin_0_countries_updated.shp ne_10m_admin_0_countries_updated.tiff``

4. In order to assign cells to a country that do have population in the population raster, but don't belong to a country, run ``python nibble.py``

5. Run ``SplitByCountry.py`` to split up the large raster file into more manageable chunks with one per country, cut to its bounding box.
 
That's all ¯\\_ _(ツ)_ _/¯