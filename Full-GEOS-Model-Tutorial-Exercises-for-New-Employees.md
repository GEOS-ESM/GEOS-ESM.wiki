# Introduction
These are a series of exercises for new employees to demonstrate things you may have to do when developing gridded components in GEOS. All exercises assume you have built the GEOSgcm fixture and know how to run an experiment. See the GEOSgcm fixture page's wiki for that information. For all these exercise I assume you know how to 

* build the [GEOSgcm fixture](https://github.com/GEOS-ESM/GEOSgcm/)
* setup an experiment using `gcm_setup` and run it
* make a source code modification and rebuild the model
* rerun your experiment with the new executable you produced

The first two steps above are covered in the [GEOSgcm wiki](https://github.com/GEOS-ESM/GEOSgcm/wiki). That page is comprehensive on how to set things up for working at NCCS, building GEOSgcm, and then pages on [setting up](https://github.com/GEOS-ESM/GEOSgcm/wiki/Setting-up-an-AMIP-Experiment) and [running](https://github.com/GEOS-ESM/GEOSgcm/wiki/Running-an-AMIP-Experiment) a short GEOSgcm run.

So before proceeding make sure all these are true and you have an experiment setup. I recommend a small one like c12 and that you use the debug build.

Note there is a separate MAPL tutorial that demonstrates similar concepts that but uses synthetic code rather than the full GEOS GCM model. These can be found here:

[MAPL Tutorials](https://github.com/GEOS-ESM/MAPL/wiki/Using-the-MAPL-tutorials)

The following is the recommended order that you should do the code tutorials. I will reiterate again, your should have a small experiment setup for this. Ideally a c12 resolution. To set this up on Discover see these instructions: PUT A LINK HERE WHERE WE SHOW THEM HOW TO MAKE A ONE DAY C12 EXPERIMENT AND GET THE RESTARTS FROM MATTS DIRECTORIES.
Finally you will want to run this experiment in an INTERACTIVE batch job so you can change the input files and re-run the experiment. If you listened and setup a c12 experiment you will only need a single node.
# [Adding and Retrieving a New Item From the RC File](https://github.com/GEOS-ESM/GEOS-ESM/wiki/GEOS-Tutorial:-Add-and-Retrieving-Item-from-RC-file)
# [Adding a New Export to a Gridded Component and Outputting in History](https://github.com/GEOS-ESM/GEOS-ESM/wiki/GEOS%E2%80%90Tutorial:-Adding-a-New-Export-to-a-Gridded-Component-and-Writing-via-MAPL-History)

# [MAPL Connections](https://github.com/GEOS-ESM/GEOS-ESM/wiki/Connecting-an-Import-and-Export-between-who-components)

# Coupling between Ocean/Atmosphere