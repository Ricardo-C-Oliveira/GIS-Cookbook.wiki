##Welcome to the GIS-Cookbook!  
by: Ricardo Oliveira

> This is my cookbook. There are many others like it, but this one is mine. My cookbook is my best friend.

* _Full Metal GIS_

Here I put all my, although not that extensive, knowledge about GIS tricks and tips. Feel free to use it!

###Installing Stuff

The process to install GIS software in different computers depends heavily on the OS in question. Here are a few guides of how to install the main open-source GIS software in **Linux**, **Mac**, and **Windows**

####Mac
**QGIS**: QGIS can be installed on a mac through the [KyngChaos](http://www.kyngchaos.com/software/qgis) compilations. Keep in mind that [GDAL](http://www.kyngchaos.com/software/frameworks#gdal_complete) and some other [Python Libraries ](http://www.kyngchaos.com/software/python) are required.

**GDAL/OGR**: GDAL/OGR can be installed through [KyngChaos](http://www.kyngchaos.com/software/frameworks#gdal_complete) compilations as well.

**PostgreSQL/PostGIS**: The easiest way to get a PostgreSQL server running on a Mac is through [PostgresAPP](http://postgresapp.com/) application, just download and run it! To get PostGIS just run `brew install postgis` on the terminal. When it comes to PorgreSQL's GUIs I had a bad experience with [PgAdmin3](http://www.pgadmin.org/download/macosx.php) but you may have a better experience though. Personally, I use [Postico](https://eggerapps.at/postico/).

**Geoserver**: To get Geoserver on a Mac is easy and hard at the same time, it is easy to [download](http://docs.geoserver.org/latest/en/user/installation/osx_installer.html) Geoserver but it is difficult to find the Java 7 dmg. Hopefully this [link](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html) will simplify things a little bit.

####Linux(Ubuntu)
**QGIS**: On ubuntu it is easy to get both stable and unstable version of QGIS, all you have to do is to edit the `/etc/apt/sources.list` with the proper source from [here](https://www.qgis.org/en/site/forusers/alldownloads.html#debian-ubuntu).

**GDAL/OGR**: The first and easiest way to get GDAL on your Ubuntu box is to use `sudo apt-get install gdal-bin`. However, this may not be helpful if you are hoping to use GDAL/OGR for Python development, in this case you may have to build GDAL from source and specify the use of Python bindings. This [blog](https://milkator.wordpress.com/2014/05/06/set-up-gdal-on-ubuntu-14-04/) has a pretty good guide for how to build GDAL from source.

**PostgreSQL/PostGIS**: Everything you need to know to run a PortgreSQL server on Ubuntu is nicely described [here](https://help.ubuntu.com/community/PostgreSQL). Make sure to set the password for the `postgres` user, other wise you may have trouble at the beginning.

####Windows
**QGIS and GDAL/OGR**: For windows things are really easy, all you have to do is to install the official [QGIS](https://www.qgis.org/en/site/forusers/download.html) distribution, once you install QGIS GDAL/OGR and also Grass should be installed as well!

**PostgreSQL/PostGIS**: [EnterpriseDB](http://www.enterprisedb.com/downloads/postgres-postgresql-downloads) offers a complete package to install PostgreSQL, at the end you can also install PostGIS with the use of Stackbuilder that is included in the first installation. 

**Geoserver**: [Geoserver](http://docs.geoserver.org/2.7.0/user/installation/win_installer.html) installation on Windows is as easy as run a .exe program, just make sure to have Java 7 on your machine!