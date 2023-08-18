# Introduction
These are a series of exercises for new employees to demonstrate things you may have to do when developing gridded components in GEOS. All assume you have built the GEOSgcm fixture and know how to run an experiment. See the GEOSgcm fixture page's wiki for that information. For all these exercise I assume you know how to 

* build the GEOSgcm fixture
* setup an experiment and run it
* make a source code modification and rebuild the model
* rerun your experiment with the new executable you produced

So before proceeding make sure all these are true and you have an experiment setup. I recommend a small one like c12 and that you use the debug build.

# Adding and Retrieving a New Item From the Resource File in a Component
The GEOS model uses the [ESMF Config Class](https://earthsystemmodeling.org/docs/release/latest/ESMF_refdoc/node6.html#SECTION06090000000000000000) as as the primary input format for user input of text data for configuration of runtime parameters to the GEOS5 model. This format consists of plain ASCII files that can be read and ingested into an internal data structure. The class supports reading key/value pairs and tables. The latter is very infrequently used so we will only demonstrate the former.

A simple example might look like this.
```
# clay fraction scaling factor
soil_clay_factor: 1.0
# Scavenging efficiency per bin [km-1]
fscav: 0.2  0.2  0.2  0.2  0.2
# Molecular weight of species [kg mole-1]
molecular_weight: 0.1  0.1  0.1  0.1  0.1
```
The `#` is a comment. Note that unlike a more modern format like YAML, the `:` is part of the key name that you will reference when retrieving it, it not a special character like in this formats.
## Retrieving a From the MAPL Resource File
One way to set and retrieve a value is from the global resource file. In the GEOS model, every component has access to a shared, global resource file that is loaded during a components initialization and can be queried. For most users this is the `AGCM.rc` that you will see in your experiment directory. If you add something here, you can query for it any GEOS component.

So, let's go to your `AGCM.rc` in your experiment. Add new line, it doesn't matter where you do it. Let's at this:
```
animal: cute_kittens
```

Now let's to go a gridded component in the model. How about GEOSgcm_GridComp, so open this file in your model source:
`src/Components/@GEOSgcm_GridComp/GEOS_GcmGridComp.F90`. Let's query for `animal:` key in the code and print the value. To do this we will use a call named `MAPL_GetResource` which it a wrapper for the ESMF_Config class and allow access to the global configuration file.  It takes the MAPL object (basically the type we attach to an ESMF Component to store all the extra stuff we need), a key, and returns a value. The value can be of various Fortran intrinsic types. In this example it is a character string. I

So find the method named `RUN` and we will add code after this call to `MAPL_GetObjectFromGC` as well as declare a new variable.
```
    call MAPL_GetObjectFromGC ( GC, MAPL, RC=STATUS)
    VERIFY_(STATUS)
```

We will add this:
```
# in the declaration section
character(len=128) :: animal
# now find GetObjectFrom GC and add
    call MAPL_GetObjectFromGC ( GC, MAPL, RC=STATUS)
    VERIFY_(STATUS)
    call MAPL_GetResource(MAPL,animal,"animal:",rc=status)
    VERIFY_(status)
    write(*,*)"The animal is: ",trim(animal)
```
Rebuild your code and rerun your experiment, make sure you see the print. The MAPL_GetResource call queries the global resource file, so you could add this call in ANY component in the GEOS model and retrieve `animals:` Note that the key has the `:` in it. If you are used to YAML or JSON this will seem strange.

Now what if you forgot to add `animals:` to the `AGCM.rc` file? Try it and see.

Ok your model should have crashed. What can we do to stop that so if someone didn't add it we can provide a default. We can just modify the code to this:
```
# in the declaration section
character(len=128) :: animal
# now find GetObjectFrom GC and add
    call MAPL_GetObjectFromGC ( GC, MAPL, RC=STATUS)
    VERIFY_(STATUS)
    call MAPL_GetResource(MAPL,animal,"animal:",default="cute puppies",rc=status)
    VERIFY_(status)
    write(*,*)"The animal is: ",trim(animal)
```
Now remove the `animal:` line from your AGMC.rc and see what your print shows.

## Retrieving Directly from a File.
If you need to access information from a different file, you must load that file into and ESMF_Config object and query object using the direct calls to the ESMF_Config class and its methods. See the [ESMF Config documentation](https://earthsystemmodeling.org/docs/release/latest/ESMF_refdoc/node6.html#SECTION06090000000000000000) for the details, they have lots of examples. You will also find lots of examples in the GEOS code base if your grep around.

# Adding a New Export to a Gridded Component and Writing via MAPL History

# Adding a New Import/Export to a Gridded Component

# Coupling between Ocean/Atmosphere