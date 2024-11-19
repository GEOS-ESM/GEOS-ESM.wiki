# Clone Repo
First clone the branch `feature/remove_ufs_smooth` of this [repository](https://github.com/bena-nasa/GEOS_topography_workflow). This is a "fixture", after cloning this, just run `mepo clone` like you do for GEOS. It should checkout 3 repos, `ESMA_env`, `ESMA_cmake`, and my fork of the NCAR Topo software. In addition there will be a `utilities` directory that has various extra utilities needed to run the workflow.

# Build
Building this is just like building GEOS, it using the same cmake system. Source the `g5_modules`, then make build directory run the cmake command like when you build GEOS and `make install`. Note this should build very quickly, in seconds.

# Input High Resolution Topography
The starting point for this and all the topography I have prepared is a 30s file based on GMTED. There are several fixes to account for the problems with the dataset, notably the "hole" in Lake Superior, the smaller holes around the Caspain Sea, and the Antarctic peninsula was replaced with the GTOPO30 data. The file can be found here: `/discover/nobackup/bmauer/gmted_topo/gmted_fix_superior/gmted_fixed_anartica_superior_caspian.nc4`.

# Create Working Directory
Create a directory where you will run the workflow and copy the `generate_topo.sh` script from the `utilities` directory.

# Modify `generate_topo.sh` and Explanation
`generate_topo.sh` is a bash script I made that runs the workflow to generate the topography. In `generate_topo.sh` modify line 13 to point to the `bin` directory of the installation. All executables that will be run are from here. The script can be broken up into several parts. Lines 17 to 34 run the code that regrids the topography to the intermediate c3000 cube. This is done once. After this is a loop over the resolutions to be regridded starting on line 49. Before than array is created to define what resolutions topography should be created for on line 36. Line 37 defines a variable `cutoff` this just was a cutoff I set because below that the code run later (`cube_to_target.x`), needs an extra argument below a certain resolution to allow for the maximum size of an array to be bigger. Lines 38 to 47 define a map. One of the parameters to `cube_to_target.x` is a smoothing scale which is supposed to  be the average size of a grid cell. I got the numbers listed there by running GEOS at various those resolutions and during the initialization of FV3, it spits out the min/max/mean grid cell widths. Those numbers are the mean.

At line 49 we start the loop. There are 4 programs run in this loop. Line 56 to 60 makes a directory for the particular resolution's output. 

Lines 61 to 74 makes the input and runs `generate_scrip_cube.x`. This program generates a scrip representation of the cubed-sphere grid in a scrip format, which is needed for the next step. In the scrip format each  Note this also makes a set of cubed-sphere coordinates in the "GEOSS" format (where the face is an explicit variable). This is not needed so that file is not used. Here is an example start of the script files for c720:
```
netcdf PE720x4320-CF {
dimensions:
        grid_size = 3110400 ;
        grid_corners = 4 ;
        grid_rank = 1 ;
variables:
        int grid_dims(grid_rank) ;
        int grid_imask(grid_size) ;
                grid_imask:units = "unitless" ;
        double grid_center_lon(grid_size) ;
                grid_center_lon:units = "degrees" ;
        double grid_center_lat(grid_size) ;
                grid_center_lat:units = "degrees" ;
        double grid_corner_lon(grid_size, grid_corners) ;
                grid_corner_lon:units = "degrees" ;
        double grid_corner_lat(grid_size, grid_corners) ;
                grid_corner_lat:units = "degrees" ;
        double grid_area(grid_size) ;
                grid_area:units = "radians^2" ;
```
It just defines the grid centers and corners for each cell as 1D arrays.

Next on lines 75 to 80, the program `cube_to_target.x` is run. This takes that intermediate c3000 files and regrids to the target resolution. This will produce 1 file that has the smoothed topography, the variances, and the ridge data in a scrip format. The output files will have a funky name, for c720 here it is: `PEx4320-CF_gmted_intel_nc3000_Laplace0013_noleak_20241119.nc`. The code likes to append the date the file was created to the file name.

Line 87 runs a python script that takes the output file and generates the `gwd_internal_rst` from it. This is the extra ridge data needed by the NCAR GWD scheme which we treat as a restart file.
Line 88 runs a Fortran program that takes the output file and creates 3 files in Fortran binary format that GEOS expects. One is the topography, the 2nd is the GWD variance, the 3rd is the TURB variance.