Once we have the population grids, it is fairly easy to turn them into colored animated GIFs using [gdaldem](https://www.gdal.org/gdaldem.html#gdaldem_color_relief) and [ImageMagick](https://www.imagemagick.org/script/index.php).

Change into the folder with the population grid series that you want to animated (e.g. `GRUMP/SSP1`), then create the color information like so:

```
touch color.txt
echo "nv 43 131 186
0 171 221 164
25000 255 255 191
50000 253 174 97
100000 215 25 28" >> color.txt
```

(See [this post](https://gis.stackexchange.com/questions/130199/changing-color-of-raster-images-based-on-their-data-values-gdal) and the [gdaldem documentation](https://www.gdal.org/gdaldem.html#gdaldem_color_relief) for a more detailed explanation of the colors)

Next we'll use this color info to "paint" all population grids in the folder:

```
for f in pop-2*.tiff; do gdaldem color-relief $f color.txt color-$f; done
```

Then we'll use ImageMagick to label each image with the year it represents:

```
for f in color-pop-*.tiff; do convert $f -font Helvetica-Neue -pointsize 48 -gravity southwest -annotate +20+20 $f label-$f; done
```

Finally, we turn those colored images into an [animated GIF](https://johannesluderschmidt.de/creating-animated-gifs-from-the-command-line-in-mac-os-x-using-convert/2732/):

```
convert -delay 35 -loop 0 label*.tiff animated.gif
```

Clean up: 

```
rm color-pop-*
rm label*
rm color.txt
```

---

The whole script in one go:

```
touch color.txt
echo "nv 43 131 186
0 171 221 164
25000 255 255 191
50000 253 174 97
100000 215 25 28" >> color.txt
for f in pop-2*.tiff; do gdaldem color-relief $f color.txt color-$f; done
for f in color-pop-*.tiff; do convert $f -font Helvetica-Neue -pointsize 48 -gravity southwest -annotate +20+20 $f label-$f; done
convert -delay 35 -loop 0 label*.tiff animated.gif
rm color-pop-*
rm label*
rm color.txt
```