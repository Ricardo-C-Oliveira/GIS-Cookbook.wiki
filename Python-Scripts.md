**Get area from each feature in a layer and print it in a text file:**   
```python
import sys, os
from osgeo import ogr
import numpy

#import the current time at the begining of the script to get the running time at the end
from datetime import datetime
startTime = datetime.now()

#set-up working directory
os.chdir('./data/')
#get the correct driver to open a shp
driver = ogr.GetDriverByName('ESRI Shapefile')
#get the path the desired file plus file name
shape = "glacveg.shp"
#use the drive and path to open the file, option 1 for read/write and 0 for reado-only
dataSource = driver.Open(shape, 0)
#get layer out of data
layer = dataSource.GetLayer()

#create new txt file to hold output
output = open("output.txt", "w")

#create an empty list to hold all areas
listArea = list()

#getting areas with IDs
#iterete over all the features
for i in layer:
    geom = i.GetGeometryRef()  #get the geoemtry type
    area = geom.GetArea()  #calculate area of that geometry type
    listArea.append(area)  #append each area value into the list
    id = i.GetField('objectid')  #get the ID from a specific field
    output.write('ID = ' + str(id) + ' Area = ' + str(area) + "\n")
output.write('\n#############################################################################\n')
output.write('Total number of features: ' + str(len(listArea)))  #get the lenght of the list, which is ths total number of features
output.write('\n')
output.write('Average area in the layer is: ' + str(sum(listArea)/len(listArea)))  #calculat the mean and write into the output
output.write('\n')
output.write('Standard Deviation is: ' + str(numpy.std(listArea)))  #calculate the standard deviation and write to the output
output.write('\n#############################################################################\n')
output.write('\n')
output.write('This script took:' + str(datetime.now() - startTime) + ' to run.')

output.close()
```