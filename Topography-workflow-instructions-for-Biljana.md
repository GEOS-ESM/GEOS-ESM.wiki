# Clone Repo
First clone the branch `feature/remove_ufs_smooth` of this [repository](https://github.com/bena-nasa/GEOS_topography_workflow). This is a "fixture", after cloning this, just run `mepo clone` like you do for GEOS. It should checkout 3 repos, `ESMA_env`, `ESMA_cmake`, and my fork of the NCAR Topo software. In addition there will be a `utilities` directory that has various extra utilities needed to run the workflow.

# Build
Building this is just like building GEOS, it using the same cmake system. Source the `g5_modules`, then make build directory run the cmake command like when you build GEOS and `make install`. Note this should build very quickly, in seconds.

# Input High Resolution Topography
The starting point for this and all the topography I have prepared is a 30s file based on GMTED. There are several fixes to account for the problems with the dataset, notably the "hole" in Lake Superior, the smaller holes around the Caspain Sea, and the Antarctic peninsula was replaced with the GTOPO30 data. The file can be found here: `/discover/nobackup/bmauer/gmted_topo/gmted_fix_superior/gmted_fixed_anartica_superior_caspian.nc4`.

# Create Working Directory
Create a directory where you will run the workflow and copy the `generate_topo.sh` script from the `utilities` directory.

# Modify `generate_topo.sh`