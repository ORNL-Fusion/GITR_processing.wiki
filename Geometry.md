To use a particular 2-D geometry in GITR, it must be processed into a `.cfg` file. This involves having the points in the correct order, superimposing the divertor geometry over the device geometry, increasing the fineness, defining the inside of the device, converting the points to line segments, and defining the materials of the device and divertor. Most of this work can be done inside `make_geom_<file_name>.py`. 
***
![Make Geometry Python Guide](https://user-images.githubusercontent.com/111808752/202799285-601afcbe-4482-45bf-86e0-77370b7e846f.jpg)

The points provided should be assumed to not be in order. Plot them using a language (MATLAB, Python, etc.) and order them chronologically.

***
![Make Geometry Python Guide (1)](https://user-images.githubusercontent.com/111808752/202799697-da41f861-fe67-4422-9a4e-2af18ae79905.jpg)

The geometry for the target may be contained separately in b2fgmtry or a similar file. This must be superimposed over the device geometry and stitched together using `make_geom_<file_name>.py`.
***
![Make Geometry Python Guide (2)](https://user-images.githubusercontent.com/111808752/202800213-d7d864b9-673e-4857-9bed-9cb836846ea9.jpg)

Depending on the fineness of the geometry, the number of points may have to be increased in the divertor area to achieve better statistics in erosion results. 
***
![Make Geometry Python Guide (3)](https://user-images.githubusercontent.com/111808752/202800509-d1a74f15-7961-4a1c-ba09-74709e3d0a8a.jpg)

Using a function in `make_geom_<file_name>.py`, the inward direction of each line segment must be defined. This will most likely have to be set manually.
***
![Make Geometry Python Guide (4)](https://user-images.githubusercontent.com/111808752/202800825-797ff39c-4ab2-4b17-8dc1-ffe65870d3e5.jpg)

The points are connected as line segments to create a whole geometry.
***
![Make Geometry Python Guide (5)](https://user-images.githubusercontent.com/111808752/202801235-b54dc71b-4612-4257-b948-16d385a48e17.jpg)

Define the material of the target area. These line segments will be the only interactive surfaces recognized by the simulation. They will be capable of reflection and sputtering. The remainder of the wall will not be interactive, and particles that strike those line segments will simply be absorbed and re-sampled. 
***
Once the geometry is complete, convert it into a `.cfg` file using `make_geom_<file_name>.py`. 