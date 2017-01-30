Run `gdalinfo ne_10m_admin_0_countries_updated_nibbled.tiff` on the command line to extract the extents and raster size of the nations raster in order for the cities raster to align perfectly with it.

**Corner Coordinates**:  
Upper Left  (-180.0000000,  84.0000000) (180d 0' 0.00"W, 84d 0' 0.00"N)  
Lower Left  (-180.0000000, -56.9999436) (180d 0' 0.00"W, 56d59'59.80"S)  
Upper Right ( 179.9998560,  84.0000000) (179d59'59.48"E, 84d 0' 0.00"N)  
Lower Right ( 179.9998560, -56.9999436) (179d59'59.48"E, 56d59'59.80"S)  

and **raster size** is 43200, 16920

Use these values with `gdal_rasterize -ot Int32 -co "COMPRESS=LZW" -a URBID -te -180 -56.9999436 179.999856 84 -ts 43200 16920 sdei-global-uhi-2013.shp sdei-global-uhi-2013.tiff` to create an _Int32_ data type raster burning the values from _URBID_ (the id of the city) from the cities shapefile into the raster cells with extents and raster size of the nations raster. The _-co_ option compresses the raster.

Open the cities shapefile in QGIS and right-click the layer to save it as a CSV file, thus exporting the attribute table.