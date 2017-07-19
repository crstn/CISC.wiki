Export multiple versions of your map as an image (e.g., at different time stamps) to the same folder, such that the filenames reflect the order, e.g.

1. map2010.png
1. map2020.png
1. map2030.png
1. …

In QGIS, `Project > Save as Image…` works best for this purpose. *The TimeManager plugin is even better for that. If you have ImageMagick installed, it can even generate the animated GIFs directly.*

Then cd to that folder in terminal, and run

    convert -delay 50 -loop 1 map*.png map-animated.gif

to turn it into an animated GIF.
