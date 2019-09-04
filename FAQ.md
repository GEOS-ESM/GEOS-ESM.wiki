This page will accumulate frequently asked questions about GEOS.

## When I do `module load GEOSenv`, I get an error
```script
ModuleCmd_Load.c(208):ERROR:105: Unable to locate a modulefile for 'GEOSenv'
```

Check that you have added the following line in your `.cshrc/.tcshrc/.bashrc` file:
```script
module use -a /discover/swdev/gmao_SIteam/modulefiles-SLES11
```

## What tests must I perform before issuing a pull request for the GCM?   
A: Follow this [process].(https://github.com/GEOS-ESM/GEOSgcm_GridComp/wiki/Zero-diff-changes)

## Have a question not answered here? 
  Open an [issue](https://github.com/GEOS-ESM/GEOS-ESM/issues) in this repository, or contact [GEOS support](mailto:geos5-support@lists.nasa.gov).

