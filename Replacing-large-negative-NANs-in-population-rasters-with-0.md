CD into the directory with the population raster, then run the following on the command line:

    for f in popmean-*.tiff ; do gdal_calc.py -A $f --outfile=$f-no-nan.tiff --calc="A*(A>0)" --co="COMPRESS=LZW"; done

Assuming the population file names start with _popmean_, this will make a copy of every file where all values below 0 are replaced with 0.