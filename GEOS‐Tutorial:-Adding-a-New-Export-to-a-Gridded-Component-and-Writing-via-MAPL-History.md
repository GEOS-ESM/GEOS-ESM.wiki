# Introduction
This page will guide you in adding a new export to a gridded component and outputting that variable via History.
# Using Direct Calls in Your Component
The first way to add a new Export field in your component is with the `MAPL_AddExportSpec` call. This is a call performed in the SetServices of a component. It tells the component to add a field of specific name, type, and dimensions to the Export state of the component using the component's grid to provide spatial decomposition of the data. Once added the field will be available for use in run method of the component and the direct Fortran pointer on each process. 

Let's try adding a new export of the "Solar" component. From your model checkout lets edit the GEOS_SolarGridComp.F90 which can be found here `src/Components/@GEOSgcm_GridComp/GEOSagcm_GridComp/GEOSphysics_GridComp/@GEOSradiation_GridComp/GEOSsolar_GridComp/GEOS_SolarGridComp.F90`.
# Using the Automatic Code Generator (ACG)

# Adding the Export to a History Collection