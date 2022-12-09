This repository contains information on constructing a variable representing the height of the terrain under the coordinates of a flight track of a research aircraft.
 
## Motivation

For NOMADSS, the radar altimeter data collected aboard the C-130 are extremely noisy to the point of being useless, so it was desired to use aircraft altitude and some sort of surface altitude database to calculate radar altitude for the final dataset. The goal was to locate a database with 100m resolution, which is higher than the 1sec resolution of the C130 and GV, and use those values to calculate radar altitude:

> radar altitude (RALT) = aircraft altitude (MSL) - surface elevation

then write RALT back to the netCDF files. While there was an initial goal of calling the database directly from nimbus (the software program used to create the RAF netCDF data files) and eliminate the need for a second processing pass, second-pass processing is currently the standard. 

## Choice of database 

Research into the various online terrain databases is documented in the PDF: https://github.com/NCAR/aircraft_HeightOfTerrain/blob/master/HeightOfTerrainNOMADSS.pdf

The database used is this code is the SRTM database listed at the bottom of Kelly's table. Data was downloaded from files accessible here: http://dds.cr.usgs.gov/srtm/version2_1/SRTM3/Islands/ (for DEEPWAVE & NOMADSS). 

Since then, this data source has been used as it seems to be better: http://www.viewfinderpanoramas.org/dem3.html. Individual DEMs can be accessed at 
http://www.viewfinderpanorama.org/dem3/(followed by file names like SK59.zip)

This database contains a lot of the SRTM values but provides corrections where the synthetic-aperture-radar technique had problems, like on the west shore of New Zealand's South Island where the steep cliffs caused problems from shadowing and high variability within the pixel. On order to use this second source, the code required some small changes in address generation to translate from desired lat-lon to the .zip files because they are named differently from those in the dds repository. 

Al Cooper performed a comparison to the USGS database (which is much higher resolution for the US than the SRTM database) and found the agreement to be good. A histogram to show this comparison is included in the current version of the document that is produced when the program runs. That memo should provide good documentation for this variable. The histogram was constructed by generating 5000 random positions throughout the NOMADSS operating area and then comparing results from this HeightOfTerrain function to that returned from the USGS web interface. 5000 points took about 30 min because of the response time of the USGS website, so that website probably isn't a candidate for our variable, but it provides very good validation. The standard deviation in the difference plotted in the histogram is 3.4 m, better than expected for SRTM values, so we do not expect to be able to do better than that. 

## Regenerating the PDF document for this repository

This repository contains R code with embedded LaTeX documentation and can be turned into a PDF describing the code, it's history and it's use. This PDF has been saved as part of the archive. To regenerate the PDF after changes to the code, the steps are:

* Make sure you don't have a ton of data in the TerrainData subdirectory as the code will run out of space and hang with no error warning.
* At the linux command line, run: 

> Rscript -e "library(knitr); knit('HeightOfTerrain.Rnw')"

This will run the code and generate a  .tex file.

* Run: pdflatex HeightOfTerrain.tex to generate the PDF.

That said, this doesn't currently work. If you replace knit with purl, the code successfully runs without generating the tex file, but if you use knit, the code errors out when you try to run it. Some of the errors that need to be fixed include:

* move the netCDFfile declaration down in the same block where it is used
* change $Project to DEEPWAVE in the Directory line (because knit isn't interpreting $Project
* create a [DEEPWAVErf01Z.nc](http://deepwaverf01z.nc/) file in /scr/raf/Prod_Data/DEEPWAVE

This is left as an exercise to the reader..