# Introduction
The system administrators at NCCS do not maintain any sort of NetCDF libraries for the general user base on Discover. As such it is up to you to build, but you are in luck and don't have to. As part of the GMAO "Baselibs" which is a collection of libraries needed by GEOS we build NetCDF as well as all its dependencies. So you an simply use one of our Baselib builds on Discover. This will tell you how to do this in a Makefile.

# Where are Baselibs
The baselib builds on Discover can be found here: `/discover/swdev/gmao_SIteam/Baselibs/` and at this level they are organized by the version. You can see what collection of libraries is any version of baselibs by looking at the [git repo for it.](https://github.com/GEOS-ESM/ESMA-Baselibs)