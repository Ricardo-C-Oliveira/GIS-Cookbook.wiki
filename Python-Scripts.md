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

**Closest Pair of Points Problem:**  
```python
from osgeo import ogr
import itertools
from shapely.geometry import Point
from operator import itemgetter

# Input
pts = "./pts.shp"

# Driver
driver = ogr.GetDriverByName('ESRI Shapefile')

# Open shp
ptsDS = ogr.Open(pts)
ptsLyr = ptsDS.GetLayer()

# based on http://sciience.tumblr.com/post/101026151217/quick-python-script-for-making-voronoi-polygons
# get the coordinates for each point in the layer and put it into a dictionary
ptDict = {}
for pt in ptsLyr:
    ptID = pt.GetField('id')
    ptGeom = pt.GetGeometryRef()
    ptX = float(str(ptGeom).split(' ')[1].strip('('))
    ptY = float(str(ptGeom).split(' ')[2].strip(')'))
    ptDict[ptID] = [ptX,ptY]  # Id is the key and coordinates are the values

ptComb = map(dict, itertools.combinations(ptDict.iteritems(), 2))  # Create combinations, create pairs between all points

distDict = {}
for i in ptComb:
    dist = Point(i.values()[0]).distance(Point(i.values()[1]))  # Calculate the distance for all pairs
    keys =  i.keys()
    distDict[repr(i.keys())] = dist  # Put the distance for each id on a dictionary

# from https://artemrudenko.wordpress.com/2013/04/12/python-finding-a-key-of-dictionary-element-with-the-highestmin-value/
minDist = min(distDict.iteritems(), key=itemgetter(1))  # Return the smallest distance value with the id's points of that pair
print minDist
```