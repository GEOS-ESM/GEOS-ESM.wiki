# Introduction
This page will guide you in adding a new export to a gridded component and outputting that variable via History.
# Using Direct Calls in Your Component
The first way to add a new Export field in your component is with the `MAPL_AddExportSpec` call. This is a call performed in the SetServices of a component. It tells the component to add a field of specific name, type, and dimensions to the Export state of the component using the component's grid to provide spatial decomposition of the data. Once added the field will be available for use in run method of the component and the direct Fortran pointer on each process. 

Let's try adding a new export of the "Solar" component. From your model checkout lets edit the GEOS_SolarGridComp.F90 which can be found here `src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSradiation_GridComp/GEOSsolar_GridComp/GEOS_SolarGridComp.F90`.

Find the last occurrence of `MAPL_AddExportSpec` and add the following lines of code after the last occurrence.
```
    call MAPL_AddExportSpec(GC,                                              &
        SHORT_NAME = 'new_solar_2D',                                               &
        LONG_NAME  = 'cute_kittens',                                   &
        UNITS      = 'Pa',                                                   &
        DIMS       = MAPL_DimsHorzOnly,                                      &
        VLOCATION  = MAPL_VLocationNone,                               __RC__)
    call MAPL_AddExportSpec(GC,                                              &
        SHORT_NAME = 'new_solar_3D',                                               &
        LONG_NAME  = 'cute_puppies',                                   &
        UNITS      = 'Pa',                                                   &
        DIMS       = MAPL_DimsHorzVert,                                      &
        VLOCATION  = MAPL_VLocationCenter,                               __RC__)
```
This tells the solar component to add a 2 new fields to the export state of the component with names `new_solar_2D` and `new_solar_3D`. The `long_name` and `units` are simply metadata that are only used when these fields are written to a file. The `DIMS` and `VLOCATION` however describe the horizontal and vertical structure of the field. The example above adds a 2D and 3D fields by passing predefined MAPL constants to the `DIMS` and `VLOCATION` arguments.

Now go to the `RUN` method of the component. In the variable declaration sections add this line:
```
real, pointer :: new_solar_2d(:,:), new_solar_3d(:,:,:)
```
Then let's add some code to retrieve the pointers to these fields and put something in them. Do this RIGHT AFTER THE VARIABLE DECLARATION SECTION like so:
```
call MAPL_GetPointer(export,new_solar_2d,'new_solar_2D',_RC)
call MAPL_GetPointer(export,new_solar_3d,'new_solar_3D',_RC)
if (associated(new_solar_2d)) new_solar_2d = 17.0
if (associated(new_solar_2d)) new_solar_3d = 17.0
```
Let's unpack the above. `MAPL_GetPointer` is a helper function to retrieve an ESMF_Field from an ESMF_State, then retrieve the underlying Fortran pointer to the data. Notice how the two pointers were declared with different dimensions corresponding to how the fields are created. `new_solar_2d` is a 2D pointer because we said the field was created with `DIMS=MAPL_DimsHorzOnly`. So the field is horizontal. Since this component is on the atmospheric grid, it is a 2D field. Likewise the 3D declared with `DIMS=MAPL_DimsHorzVert` is a 3D field. The `if (associated())` check is necessary for export fields since they are only allocated if another component needs the data.

Rebuild your GEOSgcm.x executable.

# Adding the Export to a History Collection
Now that you have added a new export you can write it out via History. For now let's make a new collection for these two fields. In your experiment edit your `HISTORY.rc`. Note I am assuming you setup an experiment with gcm_setup. Look for these lines in the `HISTORY.rc` file:
```
  geosgcm_prog.template:         '%y4%m2%d2_%h2%n2z.nc4' ,
  geosgcm_prog.archive:          '%c/Y%y4' ,
  geosgcm_prog.format:           'CFIO' ,
  geosgcm_prog.deflate:           1 ,
```
and lets add this above them.
```
  geosgcm_newsol.template:         '%y4%m2%d2_%h2%n2z.nc4' ,
  geosgcm_newsol.archive:          '%c/Y%y4' ,
  geosgcm_newsol.format:           'CFIO' ,
  geosgcm_newsol.frequency:        010000
  geosgcm_newsol.fields:           'new_solar_2D' , 'SOLAR' , 'solar_2d'
                                 'new_solar_3D' , 'SOLAR'
                        ::
```
This tell the MAPL History component to add a new collection with 2 fields, `new_solar_2D` and `new_solar_3D` but in the case of `new_solar_2D`, the extra column tells it to rename it `solar_2d` in the file.
and finally near the top you should see lines that look like this:
```
COLLECTIONS: 'geosgcm_prog'
#             'prog.eta'
             'geosgcm_surf'
             'geosgcm_ocn'
             'geosgcm_moist'
             'geosgcm_turb'
             'geosgcm_gwd'
             'geosgcm_tend'
```
This is the list of collections or group fields that will be written to distant file streams. Add your new collection like so, where you put it is irrelevant. I'll put it at the top:
```
COLLECTIONS: 'geosgcm_newsol'
             'geosgcm_prog'
#             'prog.eta'
             'geosgcm_surf'
             'geosgcm_ocn'
             'geosgcm_moist'
             'geosgcm_turb'
             'geosgcm_gwd'
             'geosgcm_tend'
```
Now run your experiment with the new executable and `HISTORY.rc` file. You should see a new file being created every hour with the string geosgcm_newsol in it. Use your favorite utility to look at the file and confirm that you have 2 variables in the file, one named
`solar_2d` and another named `new_solar_3d`. You should see that the `long_name` and `units` matched what was in your `MAPL_AddExportSpec` and that values of both are 17.0 in the file.

# Using the MAPL Automatic Code Generator to Add Fields to a Component
