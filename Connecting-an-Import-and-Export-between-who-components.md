# Introduction
In this tutorial we will go over a practical example of how to connect an import and an export in two components. 
# Adding a connection between two fields in Solar and Irrad components
In this exercise we will add an export field to the solar component and an import to the Irrad component and connect these at the common parent the radiation component. First let us edit the solar gridded component which can be found here in your model checkout: `src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSradiation_GridComp/GEOSsolar_GridComp/GEOS_SolarGridComp.F90`. Find the last `MAPL_AddExport` call and let's add another one. Lets add this code:
```
call MAPL_AddExportSpec(GC, &
  SHORT_NAME = 'sol_export', &
  LONG_NAME = 'NA', &
  UNITS = 'NA' , &
  DIMS = MAPL_DimsHorzVert, &
  VLOCATION = MAPL_VLocationCenter,
  _RC)
```

Of course since it is an export, the component that is exporting needs to fill it with data, so lets go to the run method, grab the pointer to the field and set the field to something, for now it is enough to set it to a constant. So find the `RUN` method of the component and add a new variable declaration for the pointer to the field.
```
real, pointer :: iradd_export_ptr(:,:,:)
```
Can you explain why I declared a 3D pointer there. If not, you didn't pay enough attention in the last exercise. Let's use `MAPL_GetPointer` to get the pointer to field and set it to a constant. In the executable section (you can just put this right after the variable declarations) add this:
```
call MAPL_GetPointer(export,irrad_export_ptr,'irrad_export',_RC)
irrad_export_pointer = 17.0
```
Now add an export in the solar component, so edit this file `src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSradiation_GridComp/GEOSirrad_GridComp/GEOS_IrradGridComp.F90`. Look around for all the `MAPL_AddIMport` calls in the `SetService` and lets add a new one:
```
call MAPL_AddexportSpec(GC, &
  SHORT_NAME = 'irrad_export', &
  LONG_NAME = 'NA', &
  UNITS = 'NA' , &
  DIMS = MAPL_DimsHorzVert, &
  VLOCATION = MAPL_VLocationCenter,
  _RC)
```

Of course since it is an export, the component that is exporting needs to fill it with data, so lets go to the run method, grab the pointer to the field and set the field to something, for now it is enough to set it to a constant. So find the `RUN` method of the component and add a new variable declaration for the pointer to the field.
```
real, pointer :: iradd_export_ptr(:,:,:)
```
Can you explain why I declared a 3D pointer there. If not, you didn't pay enough attention in the last exercise. Let's use `MAPL_GetPointer` to get the pointer to field and set it to a constant. In the executable section (you can just put this right after the variable declarations) add this:
```
call MAPL_GetPointer(export,irrad_export_ptr,'irrad_export',_RC)
irrad_export_pointer = 17.0
```

Finally we need to add `MAPL_AddConnectivity` in their parent component which is here: `src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSradiation_GridComp/GEOS_RadiationGridComp.F90`. In the `SetServices` section let's add this code. Note this needs to be after all the `MAPL_AddChild` and `MAPL_AddExportSpec` calls but before the call to `MAPL_GenericSetServices`. Add this code:
```
call MAPL_AddConnectivity(GC, SHORT_NAME = ['irrad_export, 'sol_import  '], DST_ID = SOL , SRC_ID = IRR , _RC)
```
And that its, now add a `MAPL_GetPointer` in the run method of the solar component and ensure that the 
