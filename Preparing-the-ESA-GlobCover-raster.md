1. Download the data from http://due.esrin.esa.int/page_globcover.php
1. In order to clip the data to the bounding box we have on the other layers, and bring it to the same resolution (the GlobCover resolution is higher, so we need to downsample), run: 


    gdal_translate -outsize 43200 16920 -projwin -180.0 84.0 180.0 -57.0 -co "COMPRESS=LZW" GLOBCOVER_L4_200901_200912_V2.3.tif GLOBCOVER_L4_200901_200912_V2.3_clipped_resampled.tif

1. Run `python CalculateSuburbanAreas.py` to merge the GlobCover and GRUMP datasets