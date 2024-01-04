# Introduction
The system administrators at NCCS do not maintain any sort of NetCDF libraries for the general user base on Discover. As such it is up to you to build, but you are in luck and don't have to. As part of the GMAO "Baselibs" which is a collection of libraries needed by GEOS we build NetCDF as well as all its dependencies. So you an simply use one of our Baselib builds on Discover. This will tell you how to do this in a Makefile.

# Where are Baselibs
The baselib builds on Discover can be found here: `/discover/swdev/gmao_SIteam/Baselibs/` and at this level they are organized by the version of baselibs. You can see what collection of libraries is any version of baselibs by looking at the [git repo for it.](https://github.com/GEOS-ESM/ESMA-Baselibs) and simply selecting the tag for that version, there should be readme that details the version of each package.

# How are Baselibs organized
If you look in any one of the baselibs in the previous path you will notice that under there is a directory with this name: `x86_64-pc-linux-gnu`, if you pick one and navigate there you might see something like this. I will use the 7.17.0 as an example. If one does an ls here, `/discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu', this is what you will see:
```
gfortran_12.1.0-openmpi_4.1.3-SLES12/     gfortran_12.3.0-openmpi_5.0.0-SLES15/     ifort_2021.6.0-intelmpi_2021.6.0-SLES12/  nagfor_7.1-7141-openmpi_4.1.6-SLES12/
gfortran_12.3.0-openmpi_4.1.6-SLES15/     ifort_2021.6.0-intelmpi_2021.10.0-SLES15/ ifort_2021.6.0-openmpi_4.1.6-SLES15/
```
Those are all the different compiler and mpi combos that have been used to build this version of baselibs. The SLES12 is used if you are running on the older skylake/casecade lake nodes. SLES15 is the new million nodes. So pick the one you want based on the one you pick those are modules you would need to use to build and link your code. So if you chose `gfortran_12.1.0-openmpi_4.1.3-SLES12`, you would need to load the gfortran 12.1.0 and openmpi 4.1.3 modules before building or linking. Once you have decided what baselibs you want and compilers that would need you will need to modify the makefile. If you then look under of of those directories with the compiler/mpi in the name you will see a directory named "Linux", i.e. `/discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu/gfortran_12.1.0-openmpi_4.1.3-SLES12/Linux` for example. Under this is the actually include/lib/bin directories.

# How to modify the Makefile to link to baselibs
Note everything here is just an example, you will need to modify for whatever version of Baselibs you are using, don't just copy and paste!
We need to tell the makefile two things, where the include directory is and where the lib directory is. For simplicity in your makefile you can define a variable that points to the base path of the Baselibs like so:
```
BASEDIR = /discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu/gfortran_12.1.0-openmpi_4.1.3-SLES12/Linux
```
Next somewhere in your makefile is a line that defines the libraries and include directories that need to be used when compiling and linking, the details of this will depend on the makefile. However, the include directory for NetCDF (assuming you defined BASEDIR) is:
```
$(BASEDIR)/include/netcdf
```
So in your makefile you could have something like this:
```
INC = -I$(BASEDIR)/include/netcdf
```
The libraries are more complicated but luckily NetCDF has a command to tell you want needs linked. You can run this executable in baselibs and I will use the same baselibs I have using as an example. Run this executable with this option:
```
/discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu/gfortran_12.1.0-openmpi_4.1.3-SLES12/Linux/bin/nf-config --flibs
```
This will literally tell you what you need to link to in terms of libraries and will spit out something like this:
```
/discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu/gfortran_12.1.0-openmpi_4.1.3-SLES12/Linux/bin/nf-config --flibs
-L/discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu/gfortran_12.1.0-openmpi_4.1.3-SLES12/Linux/lib -lnetcdff -lnetcdf -lm -L/discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu/gfortran_12.1.0-openmpi_4.1.3-SLES12/Linux/lib -L/discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu/gfortran_12.1.0-openmpi_4.1.3-SLES12/Linux/lib -lnetcdf -ljpeg -lmfhdf -ldf -ljpeg -lhdf5_hl -lhdf5 -lm -lbz2 -lxml2 -L/discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu/gfortran_12.1.0-openmpi_4.1.3-SLES12/Linux/lib -lsz -ljpeg -lgpfs -L/discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu/gfortran_12.1.0-openmpi_4.1.3-SLES12/Linux/lib -lcurl -lssl -lcrypto -lssl -lcrypto -lz -lm -pthread -ldl -lm -L/discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu/gfortran_12.1.0-openmpi_4.1.3-SLES12/Linux/lib -lcurl -lssl -lcrypto -lssl -lcrypto -lz -lm -pthread
```
What is spits out is what you literally paste in your Makefile for the link libraries. I.E.
```
LIB = -L/discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu/gfortran_12.1.0-openmpi_4.1.3-SLES12/Linux/lib -lnetcdff -lnetcdf -lm -L/discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu/gfortran_12.1.0-openmpi_4.1.3-SLES12/Linux/lib -L/discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu/gfortran_12.1.0-openmpi_4.1.3-SLES12/Linux/lib -lnetcdf -ljpeg -lmfhdf -ldf -ljpeg -lhdf5_hl -lhdf5 -lm -lbz2 -lxml2 -L/discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu/gfortran_12.1.0-openmpi_4.1.3-SLES12/Linux/lib -lsz -ljpeg -lgpfs -L/discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu/gfortran_12.1.0-openmpi_4.1.3-SLES12/Linux/lib -lcurl -lssl -lcrypto -lssl -lcrypto -lz -lm -pthread -ldl -lm -L/discover/swdev/gmao_SIteam/Baselibs/ESMA-Baselibs-7.17.0/x86_64-pc-linux-gnu/gfortran_12.1.0-openmpi_4.1.3-SLES12/Linux/lib -lcurl -lssl -lcrypto -lssl -lcrypto -lz -lm -pthread
```

Finally note that since our baselibs our build with parallel netcdf you must use the mpi wrapped compiler. Somewhere in your makefile it defines the compiler. You might see something like this if using gfortran:
```
F90 = gfortran
```
or
```
FC = gfortran
```
Or something else.
Either way you must replace gfortran with mpif90. 
If you are using intel in would be replace ifort with mpiifort