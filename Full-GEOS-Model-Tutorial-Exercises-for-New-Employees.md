# Introduction
These are a series of exercises for new employees. All assume you have built the GEOSgcm fixture and know how to run an experiment. See the GEOSgcm fixture page's wiki for that information. For all these exercise I assume you know how to 

* build the GEOSgcm fixture
* setup an experiment and run it
* make a source code modification and rebuild the model
* rerun your experiment with the new executable you produced

So before proceeding make sure all these are true and you have an experiment setup.

# Adding and Retrieving a New Item From the Resource File in a Component
The GEOS model uses the [ESMF Config Class](https://earthsystemmodeling.org/docs/release/latest/ESMF_refdoc/node6.html#SECTION06090000000000000000) as as the primary input format for user input to the GEOS5 model. This format consists of plain ASCII files that can be read and ingested into an internal data structure. The class supports reading key/value pairs and tables. The latter is very infrequently used so we will only demonstrate the former.

A simple example might look like this.
```
# clay fraction scaling factor
soil_clay_factor: 1.0
# Scavenging efficiency per bin [km-1]
fscav: 0.2  0.2  0.2  0.2  0.2
# Molecular weight of species [kg mole-1]
molecular_weight: 0.1  0.1  0.1  0.1  0.1
```
The `#` is a comment. Note that unlike a more modern format like YAML, the `:` is part of the key name that you will reference when retrieving it.
## Retrieving a From the MAPL Resource File
One way to set and retrieve a value is from the global resource file. In the GEOS model, every component has access to a shared, global resource file that is loaded during a components initialization and can be queried. For most users this is the `AGCM.rc` that you will see in your experiment directory. If you add something here, you can query for it any GEOS component.

So, let's go to your `AGCM.rc` in your experiment. Add new line, it doesn't matter where you do it. Let's at this:
```
test_key: cute_kittens
```

Now let's to go a gridded component in the model. How about GEOSgcm_GridComp, so open this file in your model source:
`src/Components/@GEOSgcm_GridComp/GEOS_GcmGridComp.F90`

## Retrieving Directly from a File.


# Adding a New Export to a Gridded Component and Writing via MAPL History

# Adding a New Import/Export to a Gridded Component

# Coupling between Ocean/Atmosphere