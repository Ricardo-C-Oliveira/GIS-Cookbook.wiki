**Get information about a raster dataset:**  
**[gdalinfo](http://www.gdal.org/gdalinfo.html)**     
`gdalinfo myRaster.tif`

**Convert between formats:**  
**[gdal_translate](http://www.gdal.org/gdal_translate.html)**     
`gdal_translate -of GTiff input.adf output.tif`

**Create slope from DEM:**  
**[gdaldem slope](http://www.gdal.org/gdaldem.html)**     
`gdaldem slope dem.adf slope.tif`

**Create hillshading from DEM:**  
**[gdal hillshade](http://www.gdal.org/gdaldem.html)**     
`gdaldem hillshade dem.adf hillshade.tif`

**Reproject raster:**  
**[gdalwarp](http://www.gdal.org/gdalwarp.html)**     
`gdalwarp -t_srs 'EPSG:26912' -tr 100 100 -r cubic input.tif output.tif`

**Convert from vector to raster:**  
**[gdal_rasterize](http://www.gdal.org/gdal_rasterize.html)**     
`gdal_rasterize -a attribute -burn 1 -tr 100 100 -a_nodata 0 input.shp output.tif`
