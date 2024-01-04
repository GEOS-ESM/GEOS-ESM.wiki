# Introduction
The system administrators at NCCS do not maintain any sort of NetCDF libraries for the general user base on Discover. As such it is up to you to build, but you are in luck and don't have to. As part of the GMAO "Baselibs" which is a collection of libraries needed by GEOS we build NetCDF as well as all its dependencies. So you an simply use one of our Baselib builds on Discover. This will tell you how to do this in a Makefile.

# Where are Baselibs
The baselib builds on Discover can be found here: `/discover/swdev/gmao_SIteam/Baselibs/` and at this level they are organized by the version. You can see what collection of libraries is any version of baselibs by looking at the [git repo for it.](https://github.com/GEOS-ESM/ESMA-Baselibs)

# How are Baselibs organized
If you look in any one of the baselibs in the previous path you will notice that under there is a directory with this name: `x86_64-pc-linux-gnu', if you pick one and navigate there you might see something like this. I will use the 7.17.0 as an example. If do an ls here, `/discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu', this is what you will see:
```
gfortran_12.1.0-openmpi_4.1.3-SLES12/     gfortran_12.3.0-openmpi_5.0.0-SLES15/     ifort_2021.6.0-intelmpi_2021.6.0-SLES12/  nagfor_7.1-7141-openmpi_4.1.6-SLES12/
gfortran_12.3.0-openmpi_4.1.6-SLES15/     ifort_2021.6.0-intelmpi_2021.10.0-SLES15/ ifort_2021.6.0-openmpi_4.1.6-SLES15/
```