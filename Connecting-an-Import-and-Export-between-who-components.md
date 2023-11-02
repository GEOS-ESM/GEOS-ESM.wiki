# Introduction
In this tutorial we will go over a practical example of how to connect an import and an export in two components. 
# Adding a connection between two fields in Solar and Irrad components when the import/export have different names
In this exercise we will add an export field to the solar component and an import to the Irrad component and connect these at the common parent the radiation component. First let us edit the solar gridded component which can be found here in your model checkout: `src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSradiation_GridComp/GEOSsolar_GridComp/GEOS_SolarGridComp.F90`. Find the last `MAPL_AddExport` call and let's add another one. Lets add this code:
```
call MAPL_AddExportSpec(GC, &
  SHORT_NAME = 'solar_export', &
  LONG_NAME = 'NA', &
  UNITS = 'NA' , &
  DIMS = MAPL_DimsHorzVert, &
  VLOCATION = MAPL_VLocationCenter, &
  _RC)
```

Of course since it is an export, the component that is exporting needs to fill it with data, so lets go to the run method, grab the pointer to the field and set the field to something, for now it is enough to set it to a constant. So find the `RUN` method of the component and add a new variable declaration for the pointer to the field.
```
real, pointer :: solar_export_ptr(:,:,:)
```
Can you explain why I declared a 3D pointer there. If not, you didn't pay enough attention in the last exercise. Let's use `MAPL_GetPointer` to get the pointer to field and set it to a constant. In the executable section (you can just put this right after the variable declarations) add this:
```
call MAPL_GetPointer(export,solar_export_ptr,'solar_export',_RC)
solar_export_ptr = 17.0
```


Now add an import in the irrad component, so edit this file `src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSradiation_GridComp/GEOSirrad_GridComp/GEOS_IrradGridComp.F90`. Look around for all the `MAPL_AddImport` calls in the `SetService` and lets add a new one:
```
call MAPL_AddImportSpec(GC, &
  SHORT_NAME = 'irrad_import', &
  LONG_NAME = 'NA', &
  UNITS = 'NA' , &
  DIMS = MAPL_DimsHorzVert, &
  VLOCATION = MAPL_VLocationCenter, &
  _RC)
```

Finally we need to add `MAPL_AddConnectivity` in their parent component which is here: `src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSradiation_GridComp/GEOS_RadiationGridComp.F90`. In the `SetServices` section let's add this code. Note this needs to be after all the `MAPL_AddChild` and `MAPL_AddExportSpec` calls but before the call to `MAPL_GenericSetServices`. Add this code:
```
call MAPL_AddConnectivity(GC, SRC_NAME = ['solar_export'], DST_NAME = ['irrad_import'], DST_ID = IRR , SRC_ID = SOL , _RC)
```

And that its, now add a `MAPL_GetPointer` in the run method of the irrad component and ensure that the irrad_import field is set to the same constant the export we added was set to in solar.
# Adding a connection between two fields in Solar and Irrad components when the import/export have the same names
Now try adding and an import and export in Irrad and Solar again, but this time give them the **SAME** SHORT_NAME, lets say the name of both is "my_little_pony".
Now you can connect them using this overload of `MAPL_AddConnectivity` by making this call in the radiation component:
```
call MAPL_AddConnectivity(GC, SHORT_NAME = ['my_little_pony'], DST_ID = IRR , SRC_ID = SOL , _RC)
```
This says connect and import/export pair when both have SAME NAME. See how it is different than the previous example. 
# Adding a connection between a parent's child on one side and parent's grandchild on the other side
To be filled in.