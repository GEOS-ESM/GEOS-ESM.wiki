# Prerequisites:

User can already 
- [Build the GEOS model](https://github.com/GEOS-ESM/GEOSgcm/wiki)
- [Make an experiment (instructions are for c48, but recommend even smaller, like c12)](https://github.com/GEOS-ESM/GEOSgcm/wiki/Setting-up-an-AMIP-Experiment)
- [Run experiment for a day and ONLY a day](https://github.com/GEOS-ESM/GEOSgcm/wiki/Running-an-AMIP-Experiment)
- Make a code change, rebuild
- Run said experiment again with the updated code

# Class schedule and links to hands on exercises
## Presentation 1: MAPL and ESMF Overview
- What is the GEOS model
- Basic ESMF overview (very broad)
- MAPL, what is it, why do we need it, what does it provide (very broadly)
## Presentation 2: The GEOS Model
- GEOS component hierarchy and what components are on what grids
- Special MAPL components and their input files (Cap/History/ExtData)
## Presentation 3: Modifying a Component
- How set and retrieve parameters from a resource file
- How to add and use fields in a component

User exercises:

Exercise 0
[MAPL Tutorials 1 to 3](https://github.com/GEOS-ESM/MAPL/blob/main/tutorial/README.md)

Exercise 1
[How to set and retrieve from the resource file](https://github.com/GEOS-ESM/GEOS-ESM/wiki/GEOS-Tutorial:-Add-and-Retrieving-Item-from-RC-file)

Exercise 2
[How to add a field to the export state and output in History](https://github.com/GEOS-ESM/GEOS-ESM/wiki/GEOS%E2%80%90Tutorial:-Adding-a-New-Export-to-a-Gridded-Component-and-Writing-via-MAPL-History)

### Presentation 4: Information Flow Between Components
- MAPL Connectivities
- MAPL import/export propagation and TerminateImport

User Exercises:

Exercise 4
[Remaining MAPL Tutorials 4 and 5](https://github.com/GEOS-ESM/MAPL/blob/main/tutorial/README.md)

Exercise 5
[Connecting an import and export](https://github.com/GEOS-ESM/GEOS-ESM/wiki/Connecting-an-Import-and-Export-between-who-components)


### Presentation 5: Special Coupling
- Coupling components on different grids (atoms/ocean) and (atmos/surface), or how do the GEOSgcm_GridComp and the GEOSSurface_GridComp work

### Any other topics for other presentations people want?
- Callbacks
- Checkpoint/restart subulties
- ESMF regridding
- ACG
- ???
