As the user has probably seen. The GEOS-ESM organization consists of many individual repositories. Most should have their own README and documentation. Note that the linchpin are the "fixture" these are top level repos that define an overall system as a collection of other repositories.

# Fixtures
The GEOS-ESM organization contains multi repos that are "fixtures". By fixture we mean a repository that contains a components.yaml that can be build independently have cloning it's other dependencies via the standard mepo clone commands. So far GEOS contains the following "fixtures". Note that MAPL is both an infrastructure layer, but it can also be built standalone for development and testing purposes.

 - [GEOSadas](https://github.com/GEOS-ESM/GEOSadas)
 - [GEOSgcm](https://github.com/GEOS-ESM/GEOSgcm)
 - [GEOSldas](https://github.com/GEOS-ESM/GEOSldas)
 - [MAPL](https://github.com/GEOS-ESM/MAPL)
 - [GEOSctm](https://github.com/GEOS-ESM/GEOSctm)
 - [GESOfvdycore](https://github.com/GEOS-ESM/GEOSfvdycore)

# Infrastructure
GEOS-ESM contains several infrastructure layers. The most critical are the following:

 - [MAPL](https://github.com/GEOS-ESM/MAPL)
 - [ESMA-baselibs](https://github.com/GEOS-ESM/ESMA-Baselibs)
 - [ESMA_cmake](https://github.com/GEOS-ESM/ESMA_cmake)
 - [ESMA_env](https://github.com/GEOS-ESM/ESMA_env)
 - [mepo](https://github.com/GEOS-ESM/mepo)
