This repository contains information on constructing a variable representing the height of the terrain under the coordinates of a flight track of a research aircraft.
 
## Motivation

For NOMADSS, the radar altimeter data collected aboard the C-130 are extremely noisy to the point of being useless, so it was desired to use aircraft altitude and some sort of surface altitude database to calculate radar altitude for the final dataset. The goal was to locate a database with 100m resolution, which is higher than the 1sec resolution of the C130 and GV, and use those values to calculate radar altitude:
> radar altitude (RALT) = aircraft altitude (MSL) - surface elevation
then write RALT back to the netCDF files. While there was an initial goal of calling the database directly from nimbus (the software program used to create the RAF netCDF data files) and eliminate the need for a second processing pass, second-pass processing is currently the standard. 

## Choice of database 

Research into the various online terrain databases is documented here

The database used is this code is the SRTM database listed at the bottom of Kelly's table. Data was downloaded from files accessible here: http://dds.cr.usgs.gov/srtm/version2_1/SRTM3/Islands/ (for DEEPWAVE & NOMADSS). 

Since then, this data source has been used as it seems to be better:
> http://www.viewfinderpanorama.org/dem3/ (followed by file names like SK59.zip)
This database contains a lot of the SRTM values but provides corrections where the synthetic-aperture-radar technique had problems, like on the west shore of New Zealand's South Island where the steep cliffs caused problems from shadowing and high variability within the pixel. On order to use this second source, the code required some small changes in address generation to translate from desired lat-lon to the .zip files because they are named differently from those in the dds repository. 

Al Cooper performed a comparison to the USGS database (which is much higher resolution for the US than the SRTM database) and found the agreement to be good. A histogram to show this comparison is included in the current version of the document that is produced when the program runs. That memo should provide good documentation for this variable. The histogram was constructed by generating 5000 random positions throughout the NOMADSS operating area and then comparing results from this HeightOfTerrain function to that returned from the USGS web interface. 5000 points took about 30 min because of the response time of the USGS website, so that website probably isn't a candidate for our variable, but it provides very good validation. The standard deviation in the difference plotted in the histogram is 3.4 m, better than expected for SRTM values, so we do not expect to be able to do better than that. 



Also includes Al's writeup on what he did: 

https://github.com/WilliamCooper/HeightOfTerrain/blob/master/HeightOfTerrainNOMADSS.pdf 
Processing steps for NOMADSS:

Copy HeightOfTerrainNOMADSS.zip from ~cooperw/RStudio/HeightOfTerrain to your home dir in a subdir called RStudio unzip  Enter the URL http://tikal.eol.ucar.edu/ into your web browser Click on HeightOfTerrainNOMADSS.Rnw in the right panel. The script as it exists runs for only one flight and has to have the flight number edited in for each run. Edit the flight in chunk 1 of HeightOfTerrainNOMADSS.Rnw. In the HeightOfTerrainNOMADSS.Rnw window, in the upper right, click Chunks -> Run all Output netCDF files will be written to /scr/raf_data/NOMADSS and have a Z appended to the filename. 


Notes from Janine on troubleshooting:

Make sure you don't have a ton of data in the TerrainData subdir as the code will run out of space and hang with no error warning.
At the linux command line, run: Rscript -e "library(knitr); knit('HeightOfTerrain.Rnw')". This will run the code and generate a  .tex file.
run: pdflatex HeightOfTerrain.tex to generate the PDF.

That said, it doesn't currently work. It's weird because if you replace knit with purl, it successfully runs the code and doesn't generate the tex file, but if you use knit, the code errors out when you try to run it. I fixed a couple of the errors:

moved the netCDFfile declaration down in the same block where it is used
changed $Project to DEEPWAVE in the Directory line (because knit wasn't interpreting $Project
and temporarily created a [DEEPWAVErf01Z.nc](http://deepwaverf01z.nc/) file in /scr/raf/Prod_Data/DEEPWAVE