## 💥 The SEDAC data is also available in [1KM resolution](https://sedac.ciesin.columbia.edu/data/set/popdynamics-pop-projection-ssp-downscaled-1km-2010-2100), so the downsampling described below is actually not necessary. 

The procedure for the 1KM resolution data is described in [[Comparison of population projections]]. I'm still leaving this page here for reference.

---

Our projection outputs are 15 times higher resolution than the [popdynamics data available from SEDAC](http://sedac.ciesin.columbia.edu/data/set/popdynamics-pop-projection-ssp-2010-2100/data-download), so in order to be able to compare them 1:1, we will downsample our data to the same extent and resolution as the SEDAC data with a combination of [gdalinfo](https://www.gdal.org/gdalinfo.html), [gdalwarp](https://www.gdal.org/gdalwarp.html), and [gdal_calc.py](https://www.gdal.org/gdal_calc.html). 

Get the resolution and extent for the SEDAC data from one of the files like so:

```
gdalinfo ssp1_2010.tif
``` 

Will give you (only the relevant parts):

```
Size is 2880, 1117
Coordinate System is:
GEOGCS["WGS 84",
    DATUM["WGS_1984",
        SPHEROID["WGS 84",6378137,298.257223563,
            AUTHORITY["EPSG","7030"]],
        AUTHORITY["EPSG","6326"]],
    PRIMEM["Greenwich",0],
    UNIT["degree",0.0174532925199433],
    AUTHORITY["EPSG","4326"]]
Origin = (-180.000000000000000,83.749999999915005)
Pixel Size = (0.125000000000000,-0.125000000000000)
Metadata:
  AREA_OR_POINT=Area
  DataType=Generic
Image Structure Metadata:
  COMPRESSION=LZW
  INTERLEAVE=BAND
Corner Coordinates:
Upper Left  (-180.0000000,  83.7500000) (180d 0' 0.00"W, 83d45' 0.00"N)
Lower Left  (-180.0000000, -55.8750000) (180d 0' 0.00"W, 55d52'30.00"S)
Upper Right ( 180.0000000,  83.7500000) (180d 0' 0.00"E, 83d45' 0.00"N)
Lower Right ( 180.0000000, -55.8750000) (180d 0' 0.00"E, 55d52'30.00"S)
Center      (   0.0000000,  13.9375000) (  0d 0' 0.01"E, 13d56'15.00"N)
...
```

For the downsampling, we will use [gdalwarp](https://www.gdal.org/gdalwarp.html) with the following options:

- ```-te -180.0000000 -55.8750000 180.0000000 83.7500000``` makes sure the output has the same extent as the SEDAC files
- ```-ts 2880 1117``` makes sure the output raster has the same number of rows and columns as the SEDAC files (our extent is slightly larger)
- ```-wo NUM_THREADS=ALL_CPUS -co NUM_THREADS=ALL_CPUS``` tells GDAL to use all CPUs during warping and creation of the output raster
- ```-co COMPRESS=LZW``` compresses the output tif, creating smaller output files
- `-srcnodata -2147483648` corrects the *nodata* value in our rasters, which is unfortunately not set correctly; omitting this will screw up the computation of...
- ```-r average``` will write the average value of all input pixel cells into the output cell. We will then (in a separate step) multiply the whole raster with the number of input cells per output cell to make sure the number in the output raster matches the sum of all cells in the input raster (to make sure we don't "loose" any people). The following small example illustrates that; note that the value in the 4 pixels on the right are the sum of the 4 respective input pixels on the left:

```
2 | 4 | 1 | 2   ------------>   4 | 2   ------------>   16 | 8
4 | 6 | 3 | 2   resample 4x4    5 | 8   multiply with   20 | 32
6 | 4 | 9 | 7   to 2x2 with             number of input
7 | 3 | 8 | 8   -r average              cells (4 in this case)
``` 

Bringing the options together, the command to downsample one of our files is then:

```
gdalwarp -te -180.0000000 -55.8750000 180.0000000 83.7500000 -ts 2880 1117 -wo NUM_THREADS=ALL_CPUS -co NUM_THREADS=ALL_CPUS -co COMPRESS=LZW -r average -srcnodata -2147483648 input.tif downsampled.tif
```

The second step – multiplication with the number of input cells is done in [gdal_calc.py](https://www.gdal.org/gdal_calc.html). Since the resolution of the downsampled raster is 15 times lower in x and y direction, each downsampled cell now contains the average of 225 cells. We multiply each cell with 225 to reproduce the original sum like so: 

```
gdal_calc.py -A downsampled.tif -co NUM_THREADS=ALL_CPUS -co COMPRESS=LZW --outfile=final.tif --calc="A*225"
```

This approach is automated in the `downsample_all.py` script.