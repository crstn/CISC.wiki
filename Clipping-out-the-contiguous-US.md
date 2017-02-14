Run this in the folder with the `pop` and `urban/rural` tiffs:

    for f in *.tiff; do gdalwarp -te -125 25 -66 50 $f u-$f; gdal_translate -co "compress=LZW" u-$f usa-$f; rm u-$f; done

This will: 

1. clip the global raster `$f` to the contiguous US
2. write the output to an intermediate file `u-$f`
3. LZW-compress the intermediate file into the final file `usa-$f`
4. Remove the intermediate file `u-$f`