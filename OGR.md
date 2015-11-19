**Get vector information:**  
**[ogrinfo](http://www.gdal.org/ogrinfo.html)**     
`ogrinfo -so myData.shp -sql "select * from myData"`  

**Convert between formats:**  
**[ogr2ogr](http://www.gdal.org/ogr2ogr.html)**     
`ogr2ogr -f "GeoJSON" input.shp output.json` 

