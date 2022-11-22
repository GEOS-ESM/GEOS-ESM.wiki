# Introduction
The GEOS-IT native grid is a c180 equidistant gnomonic cubed-sphere grid
which is essentially 6 identical faces that wrap a sphere, with 180x180 grid cells
per face. The grid used in GEOS is constructed as follows. A cube is inscribed
in a sphere and let us imagine in Cartesian space the z-axis goes through the
center of two faces of cube. Since the cubed can be arbitrarily rotated around
the z-axis we know the longitudes of cube corners are separated by 90&deg;. Likewise
by simple geometry we know the corners of the cube are at a latitude given by
$\alpha = \pm sin^{-1}(\frac{1}{\sqrt{3}})$ . Using this information we can see that the west edge on one 3
face cube parallel to the z-axis will be defined by a line of constant longitude defined by $(\theta_0$ , $-\alpha)$, $(\theta_0$ , $-\alpha)$ and the east edge will the same shifted by 90&deg; . The choice of $\theta_0$ is arbitrary. The interior points of the east and west edges are then constructed by computing a constant spacing in latitude for the appropriate resolution. The north and south edges of the face are computed by mirroring the east and west edges across a plane defined by the center of the sphere and the two diagonal corners of the face. This can be done for all 4 equatorial faces of the cube which defines the 6 faces. The grid on each face is defined by great circles that connect opposite edges of each face and is where the gnomonic part or the name comes from. The edges of each face are equally spaced along the sphere, hence the equidistant part of the name. Each face is identical in terms of the cell sizes for a given index on the face and results in a much more uniform grid cell size that a traditional Lat-Lon grid for example. 

Note that the literature maybe confusing as they also define an equidistant cubed sphere grid as that obtained by defining an evenly spaced rectilinear grid on each face of the inscribed cube and project those points to the sphere. This is not the grid used by GEOS as it results in a less even size of the cells than the procedure described here.

The orientation of the faces used in GEOS can be seen in Figure included in this page. Note that faces 3 and 6 are both centered over the poles and the other 4 faces wrap around the globe with the equator bisecting the center of those faces. The N-S lines on the equatorial faces are all constant longitude. The left or west edge of face 1 is a line of constant longitude of -55&deg; and each of edges of the equatorial faces is spaced by 90&deg;. The u-v arrows denote how each face is locally indexed; in other
1
words the u direction denotes increasing values of Xdim and the v direction denotes increasing values of Ydim. Also note that this implies the indexing on each face does not line up depending on the face. In other words grid cell (1,1) on face 1 is not adjacent to grid cell (180,1) on face 5. Rather it is adjacent to grid cell (180,180) on face 5 for example.

The cubed-sphere coordinates are not given by a simple formula but the coordinates but are included in the cubed-sphere files produced by GEOS for the user. Below is an ncdump of the dimensions and variables in a GEOS cubed- sphere file to demonstrate the file format used by cubed-sphere output. Each variable is index with 3 indices in the horizontal (as opposed to 2 in a lat-lon grid file); the face number (nf) and the x (Xdim), y (Ydim) index on the face. The lons and lats are the centers of each cell and the corner_lons and corner_lats are the edges of each cell. Notice that the number of edges on each face is one larger than the number of centers in each direction. Each edge is represented twice by virtue of inclusion in each of the faces it borders.

# Example NCDUMP of a Cubed-Sphere Output File
```
dimensions:
   XCdim = 181 ;
   Xdim = 180 ;
   YCdim = 181 ;
   Ydim = 180 ;
   lev = 73 ;
   ncontact = 4 ;
   nf = 6 ;
   orientationStrLen = 5 ;
   time = UNLIMITED ; // (1 currently)
variables:
   double Xdim(Xdim) ;
      Xdim:long_name = "Fake Longitude for GrADS Compatibility" ;
      Xdim:units = "degrees_east" ;
   double Ydim(Ydim) ;
      Ydim:long_name = "Fake Latitude for GrADS Compatibility" ;
      Ydim:units = "degrees_north" ;
   int nf(nf) ;
      nf:axis = "e" ;
      nf:grads_dim = "e" ;
      nf:long_name = "cubed-sphere face" ;
   int ncontact(ncontact) ;
      ncontact:long_name = "number of contact points" ;
   int contacts(nf, ncontact) ;
      contacts:long_name = "adjacent face starting from left side going clockwise" ;
   int anchor(nf, ncontact, ncontact) ;
      anchor:long_name = "anchor point" ;
   double lons(nf, Ydim, Xdim) ;
      lons:long_name = "longitude" ;
      lons:units = "degrees_east" ;
   double lats(nf, Ydim, Xdim) ;
      lats:long_name = "latitude" ;
      lats:units = "degrees_north" ;
   double corner_lons(nf, YCdim, XCdim) ;
      corner_lons:long_name = "longitude" ;
      corner_lons:units = "degrees_east" ;
   double corner_lats(nf, YCdim, XCdim) ;
      corner_lats:long_name = "latitude" ;
      corner_lats:units = "degrees_north" ;
   double lev(lev) ;
      lev:coordinate = "eta" ;
      lev:long_name = "vertical level" ;
      lev:positive = "down" ;
      lev:standard_name = "model_layers" ;
      lev:units = "layer" ;
   int time(time) ;
      time:begin_date = 20180101 ;
      time:begin_time = 13000 ;
      time:long_name = "time" ;
      time:time_increment = 30000 ;
      time:units = "minutes since 2018-01-01 01:30:00" ;
   float KH(time, lev, nf, Ydim, Xdim) ;
      KH:_FillValue = 1.e+15f ;
      KH:add_offset = 0.f ;
      KH:coordinates = "lons lats" ;
      KH:fmissing_value = 1.e+15f ;
      KH:grid_mapping = "cubed_sphere" ;
      KH:long_name = "total_scalar_diffusivity" ;
      KH:missing_value = 1.e+15f ;
      KH:scale_factor = 1.f ;
      KH:standard_name = "total_scalar_diffusivity" ;
```

# Orientation of the faces in the Cubed-Sphere used by GEOS

![Screen Shot 2022-11-22 at 10 53 17 AM](https://user-images.githubusercontent.com/36893871/203360275-2f907f99-d597-45bf-a45d-a83d91411c06.png)
