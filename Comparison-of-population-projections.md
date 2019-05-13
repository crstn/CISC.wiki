This page documents the procedure to compare our spatialized population projections for the SSPs with the ones [provided at SEDAC](https://sedac.ciesin.columbia.edu/data/set/popdynamics-pop-projection-ssp-downscaled-1km-2010-2100). The example below illustrates the steps for *one pair* of GeoTIFFs; automation for all of them is done in the script [CompareWithSEDAC.py](https://github.com/crstn/CISC/blob/master/CompareWithSEDAC.py).

#### 1. Download the data from [SEDAC](https://sedac.ciesin.columbia.edu/data/set/popdynamics-pop-projection-ssp-downscaled-1km-2010-2100/data-download) 

Make sure to get the GeoTIFF format for each SSP and unzip.

#### 2. Clean up a bit

The SEDAC data come with pyramids etc. which we don't need. If you want to save some disk space, delete everything except for the actual GeoTIFFs by running the following command inside each of the downloaded SSP folders:

```find . -type f ! -name '*.tif' -delete```

#### 3. Clip to same extent

Running [gdalinfo](https://www.gdal.org/gdalinfo.html) on one of our and the SEDAC layers reveals that while both are in the same projection and in the same resolution (_phew!_), the SEDAC data have a slightly smaller extent. So we'll clip all of our data with [gdalwarp](https://www.gdal.org/gdalwarp.html) like so (parameters explained [here](https://github.com/crstn/CISC/wiki/Downsampling-our-projection-rasters-for-comparison-with-SEDAC-data)):*

```
gdalwarp -te -180.0000000 -55.7750000 
              180.0000000 83.6416667 
         -wo NUM_THREADS=ALL_CPUS 
         -co NUM_THREADS=ALL_CPUS 
         -co COMPRESS=LZW 
         -srcnodata -2147483648 
         popmean-2010.tiff 
         popmean-2010-clipped2SEDAC.tiff
```

A quick ```gdalinfo``` check on the output file confirms that the file now has the same bounding box and pixel resolution as the SEDAC data. 

#### 4. Calculate difference 

This is just *layer A minus layer B*, so it's straightforward using [gdal_calc.py](https://www.gdal.org/gdal_calc.html):*

```
gdal_calc.py -A popmean-2010-clipped2SEDAC.tiff 
             -B ssp1_rural_2090.tif 
             --calc="A-B" 
             --outfile=difference_20.tiff 
             --type="Int32" 
             --co NUM_THREADS=ALL_CPUS 
             --co COMPRESS=LZW
 ```

That's all. If we repeat that for all years, we can make animated GIFs, run stats over time, etc.

<small>* _The parameters should all be on one line when running this on the terminal: I just broke them up into separate lines here to make the whole thing more readable.)_</small>