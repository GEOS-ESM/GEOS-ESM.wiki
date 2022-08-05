# Introduction
The GEOS-ESM repository contains multiple "fixtures". These are repositories that can be built standalone since they contain a components.yaml file that contains all the dependencies needed by that "fixture" within our cmake based build system.

Other than the initial clone, each fixture is essentially identical to build as will be detailed here so if you can build any. Note that some fixtures contain a build script to automate this such has the GEOSgcm and GEOSadas. **We highly recommend that you not use such scripts unless you plan to NEVER modify the code.** It really does not save any time or typing once you understand the procedure and make a few aliases in your .bashrc or or .tcshrc depending on which shell you use. If something goes wrong you will actually be able to understand and troubleshoot instead of just being a black box. And using these automated scripts is highly inefficient for development if you will be building more than once. 

# Building a Fixture