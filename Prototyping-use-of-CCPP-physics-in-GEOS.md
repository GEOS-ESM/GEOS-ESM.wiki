The ultimate goal here is to be able to use GFDL physics within GEOS without too many unsustainable customizations.  Lots of problems have already been identified with that, so short term goal is to aim initially to just try to bring in GFDL equivalent of moist.

Major steps for this are:

1. Learn how to assemble a driver for GFDL moist via CCPP
2. Create new GFDLmoist_GridComp that wraps the CCPP moist.
   * Imports exports "same" as GEOS moist
   * Initially use copy to/from GEOS ESMF Fields to CCPP arrays
   * Later explore use of pointer sharing
3. Debug, debug, debug


With that experience we will then return to the larger challenge of using GFDL physics.

In theory, once we understand the issues, it should be possible to use a code generator to create a MAPL component that calls a given CCPP driver.     It would need to read xml and produce Fortran, but in theory it is straightforward (I think).


