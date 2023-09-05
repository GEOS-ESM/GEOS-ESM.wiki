# Introduction
In this tutorial we will go over a practical example of how to connect an import and an export in two components. 
# Adding a connection between two fields in Solar and Irrad components
In this exercise we will add an import field to the solar component and an export to the Irrad component and connect these at the common parent the radiation component. First let us edit the solar gridded component which can be found here in your model checkout: `src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSradiation_GridComp/GEOSsolar_GridComp/GEOS_SolarGridComp.F90`. Find the last `MAPL_AddImport` call and let's add another one. Lets add this code:
```
call MAPL_AddImportSpec(GC, &
  SHORT_NAME = 'sol_import', &
  LONG_NAME = 'NA', &
  UNITS = 'NA' , &
  DIMS = MAPL_DimsHorzVert, &
  VLOCATION = MAPL_VLocationCenter,
  _RC)
```
.
